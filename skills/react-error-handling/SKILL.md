---
name: react-error-handling
description: |
  REST 백엔드와 TanStack Query/Router를 사용하는 React SPA의 오류 처리 - kind 판별자(enum이 아닌 string literal union)를 가진 DataError 클래스, HTTP 클라이언트에서 HTTP 상태 코드, 네트워크 실패, 타임아웃, Zod 파싱 실패를 DataError로 매핑하기, AbortError 그대로 통과시키기, API 오류 코드, useErrorMessage로 오류를 번역된 메시지로 바꾸기, 재시도가 있는 라우트 오류 컴포넌트, 없는 리소스에 대한 notFound(), 화면 상태의 mutation 오류, Result 타입 대신 Zod를 사용한 검증, 도메인 로직을 위한 타입이 지정된 실패 union, 그리고 오류 보고를 다룬다. 오류를 정의하거나 처리하거나, HTTP 상태 코드를 매핑하거나, 오류 메시지를 보여주거나, 오류 페이지나 재시도를 추가하거나, 404/409/401/429 케이스를 처리하거나, 검증을 작성하거나, throw할지 반환할지 결정할 때마다 이 스킬을 사용하라. "에러 처리", "DataError", "에러 종류", "catch", "throw", "try/catch", "에러 메시지", "에러 표시해 줘", "재시도", "에러 바운더리", "errorComponent", "notFound", "404", "409", "429", "충돌", "속도 제한", "상태 코드", "API 에러 코드", "problem details", "검증 에러", "safeParse", "Result 타입", "에러 리포팅" 같은 문구에 트리거된다.
---

# React 오류 처리

## 원칙

- **데이터 레이어는 오류를 반환하지 않고 throw한다.** TanStack Query는 쿼리나 mutation을 실패로 표시하려면 throw된 오류가 필요하므로, `Result` 타입을 쓰면 모든 쿼리 함수에서 이를 풀어야 한다.
- **데이터 레이어를 벗어나는 오류 타입은 하나뿐이다: `DataError`.** HTTP 클라이언트는 모든 실패를 `kind`를 가진 `DataError`로 변환한다. 컴포넌트는 HTTP 상태 코드, `fetch` 예외, Zod issue를 절대 들여다보지 않는다.
- **예상된 실패와 버그.** `DataError`는 UI가 처리하는 예상된 실패다. 그 밖의 모든 것(매퍼의 `TypeError`, 우리 자신의 데이터에 대한 `JSON.parse` 실패)은 버그다. 버그는 가장 가까운 error boundary로 가서 보고된다.
- **사용자는 번역된 메시지를 보며, `error.message`는 절대 보지 않는다.**
- **검증은 커스텀 `Result`가 아니라 Zod로 한다.** `safeParse`는 이미 성공/실패 union을 반환하고, React Hook Form은 Zod 스키마를 직접 사용한다.
- **모든 오류 상태에는 디자인이 필요하다.** 디자인이 오류(rate limit, 오프라인, not found)가 어떻게 보이는지 보여주지 않는다면, 지어내기 전에 물어보라.

---

## DataError (`core/api`)

```ts
// src/core/api/DataError.ts
export type DataErrorKind =
  | 'network'
  | 'timeout'
  | 'badRequest'
  | 'unauthorized'
  | 'forbidden'
  | 'notFound'
  | 'conflict'
  | 'payloadTooLarge'
  | 'tooManyRequests'
  | 'server'
  | 'serialization'
  | 'unknown'

type DataErrorOptions = {
  status?: number
  code?: string
  retryAfterSeconds?: number
  cause?: unknown
}

export class DataError extends Error {
  readonly kind: DataErrorKind
  readonly status: number | undefined
  /** Stable error code from the API body, if the API sends one. */
  readonly code: string | undefined
  /** Seconds from the `Retry-After` header of a 429 or 503, if present. */
  readonly retryAfterSeconds: number | undefined

  constructor(kind: DataErrorKind, options: DataErrorOptions = {}) {
    super(options.code ? `${kind} (${options.code})` : kind, { cause: options.cause })
    this.name = 'DataError'
    this.kind = kind
    this.status = options.status
    this.code = options.code
    this.retryAfterSeconds = options.retryAfterSeconds
  }
}

export function isDataError(error: unknown): error is DataError {
  return error instanceof DataError
}
```

- `kind`는 `enum`이 아니라 string literal union이다. `default` 분기가 없는 `switch`는 exhaustiveness 검사를 받는다.
- 생성자 parameter properties(`constructor(readonly kind ...)`)는 쓰지 않는다. 이는 erasable syntax가 아니어서 `erasableSyntaxOnly`에서 실패한다.
- 원래 오류를 항상 `cause`로 전달하라. 이는 콘솔과 오류 보고에 나타난다.

### 응답 매핑

```ts
// src/core/api/dataErrorFromResponse.ts
// Problem details (RFC 9457) with a `code` extension property.
const errorBodySchema = z.object({ code: z.string().optional() })

export async function dataErrorFromResponse(response: Response): Promise<DataError> {
  const body = errorBodySchema.safeParse(await response.json().catch(() => null))
  return new DataError(kindForStatus(response.status), {
    status: response.status,
    code: body.success ? body.data.code : undefined,
    retryAfterSeconds: parseRetryAfter(response.headers.get('Retry-After')),
  })
}

function kindForStatus(status: number): DataErrorKind {
  switch (status) {
    case 400:
    case 422:
      return 'badRequest'
    case 401:
      return 'unauthorized'
    case 403:
      return 'forbidden'
    case 404:
      return 'notFound'
    case 408:
      return 'timeout'
    case 409:
      return 'conflict'
    case 413:
      return 'payloadTooLarge'
    case 429:
      return 'tooManyRequests'
  }
  return status >= 500 ? 'server' : 'unknown'
}
```

본문 스키마는 API가 실제로 사용하는 오류 형식에 맞게 조정하라. 의도적으로 가능한 한 작게 유지하라: HTTP 클라이언트에는 코드만 필요하고, 잘못된 형식의 오류 본문이 상태 코드를 가려서는 절대 안 된다.

- 해당 작업에 대해 API가 문서화한 코드만 매핑하라(OpenAPI spec이 코드를 나열한다면 그 spec에 있는 것). 코드를 절대 지어내지 마라.
- `parseRetryAfter`는 헤더의 두 가지 형식(초와 HTTP 날짜)을 모두 받아들이고, 그 외에는 `undefined`를 반환한다.

### HTTP 클라이언트가 변환하는 것

| 실패 | 변환 결과 |
|---|---|
| `fetch`가 reject됨 (오프라인, DNS, CORS) | `network` |
| `AbortSignal.timeout(...)`이 발생함 (`TimeoutError`) | `timeout` |
| 2xx가 아닌 응답 | 상태 코드에 해당하는 kind, `status`와 `code` 포함 |
| 응답 본문이 JSON이 아니거나 Zod 스키마 검증에 실패함 | `serialization` |
| `AbortError` (쿼리 취소됨) | **변환하지 않음**, 그대로 다시 throw |

TanStack Query는 signal을 통해 쿼리를 취소하고 자신의 abort를 보게 되기를 기대하므로, `AbortError`가 `network` 오류가 되어서는 절대 안 된다.

---

## 오류를 메시지로 바꾸기

```ts
// src/core/i18n/useErrorMessage.ts
export function useErrorMessage() {
  const { t } = useTranslation('common')

  return (error: unknown, messagesByCode: Partial<Record<string, string>> = {}): string => {
    if (!isDataError(error)) return t('errors.unknown')
    const byCode = error.code === undefined ? undefined : messagesByCode[error.code]
    if (byCode) return byCode
    switch (error.kind) {
      case 'network':
        return t('errors.network')
      case 'timeout':
        return t('errors.timeout')
      case 'notFound':
        return t('errors.notFound')
      case 'forbidden':
        return t('errors.forbidden')
      case 'conflict':
        return t('errors.conflict')
      case 'tooManyRequests':
        return t('errors.tooManyRequests')
      case 'payloadTooLarge':
        return t('errors.payloadTooLarge')
      case 'server':
        return t('errors.server')
      case 'badRequest':
      case 'unauthorized':
      case 'serialization':
      case 'unknown':
        return t('errors.unknown')
    }
  }
}
```

알려진 API 오류 코드에 대한 기능별 메시지는 기능에서 전달한다:

```tsx
const errorMessage = useErrorMessage()
const { t } = useTranslation('notes')

errorMessage(state.saveError, { NOTE_TITLE_TAKEN: t('errors.titleTaken') })
```

- 이 hook은 `unknown`을 받으므로 catch된 어떤 값과도 동작한다.
- `DataError`를 TanStack Query의 전역 `defaultError` 타입으로 등록하지 마라. 그러면 모든 쿼리 오류가 `DataError`라고 주장하게 되지만, 매퍼의 버그는 일반 `TypeError`를 throw한다. 상태 타입은 `Error | null`을 사용하고, 코드는 `kind`가 필요할 때 `isDataError`로 타입을 좁힌다.
- 로직에서 특정 케이스에 반응하려면(단순히 텍스트를 보여주는 것이 아니라), 먼저 좁혀라: `isDataError(error) && error.kind === 'conflict'`.
- 메시지 텍스트는 디자인의 카피에서 가져온다. 화면에서 발생할 수 있는 kind에 대한 카피가 없다면 물어보라.

---

## 오류를 처리하는 곳

| 오류 출처 | 처리 주체 |
|---|---|
| 페이지의 주요 데이터에 대한 라우트 loader / `useSuspenseQuery` | 라우트의 `errorComponent` (재시도가 있는 전체 페이지 오류) |
| 상세 페이지에서 없는 리소스 | loader에서 `throw notFound()`, `notFoundComponent`가 렌더링 |
| 보조 데이터에 대한 `useQuery` | 해당 섹션 안에 인라인으로, 재시도 버튼과 함께 |
| Mutation | 화면 상태의 mutation `error`, 액션 옆이나 토스트로 표시 |
| 이미 화면에 있는 데이터의 백그라운드 refetch | `QueryCache` `onError`에서 띄우는 전역 토스트(**react-server-state** 참고) |
| refresh 실패 후의 `unauthorized` | 오류로 표시하지 않는다. 세션이 종료되고 사용자는 로그인으로 이동한다(**react-security** 참고) |
| 렌더링 중의 버그 | 가장 가까운 라우트 `errorComponent`, 그리고 오류 보고 |

### 라우트 오류 컴포넌트

```tsx
// src/app/PageError.tsx
export function PageError({ error }: ErrorComponentProps) {
  const router = useRouter()
  const { t } = useTranslation()
  const errorMessage = useErrorMessage()
  const queryErrorResetBoundary = useQueryErrorResetBoundary()

  useEffect(() => {
    queryErrorResetBoundary.reset()
  }, [queryErrorResetBoundary])

  return (
    <main>
      <h1>{t('errors.title')}</h1>
      <p>{errorMessage(error)}</p>
      <Button onClick={() => router.invalidate()}>{t('errors.retry')}</Button>
    </main>
  )
}
```

query error boundary를 리셋하면 "retry" 후 라우트가 다시 로드될 때 `useSuspenseQuery`가 다시 fetch할 수 있다.

### loader에서의 not found

```ts
loader: ({ context, params }) =>
  context.queryClient.ensureQueryData(noteQueryOptions(params.noteId)).catch(notFoundOn404),
```

```ts
// src/app/notFoundOn404.ts
export function notFoundOn404(error: unknown): never {
  if (isDataError(error) && error.kind === 'notFound') throw notFound()
  throw error
}
```

---

## 검증과 도메인 실패

- **입력 검증**은 Zod 스키마로 한다: 일반 값에는 `safeParse`, 폼에는 `zodResolver`(**react-presentation-mvi** 참고).
- **타입이 지정된 실패가 있는 도메인 로직**은 해당 케이스를 위해 작성한 discriminated union을 반환한다. 범용 `Result` 타입은 없다:

```ts
export type MoveNoteResult =
  | { ok: true; notes: Note[] }
  | { ok: false; reason: 'sameFolder' | 'folderFull' }
```

- 결과마다 실패는 하나뿐이다. 호출자는 `reason`에 대해 `switch`한다.

---

## 보고

- 예상치 못한 오류(`DataError`가 아닌 모든 것, 그리고 kind가 `serialization`과 `server`인 `DataError`)는 두 곳에서 보고하라: 라우트 오류 컴포넌트와 `QueryCache`/`MutationCache`의 `onError`. 보고만을 위해 `try/catch` 블록을 추가하지 마라.
- 프로젝트에 오류 보고 서비스가 생기기 전까지, 이 지점들은 개발 환경에서만 콘솔에 로그를 남긴다. 묻지 않고 보고 SDK를 추가하지 마라.
- 토큰, 요청 본문, 개인 데이터를 오류 보고나 `console` 출력에 절대 넣지 마라.

---

## 안티패턴

| 안티패턴 | 대신 |
|---|---|
| `catch (e) {}` 또는 로그만 남기려고 catch하기 | 이를 처리하는 boundary까지 전파되게 둔다 |
| `error.message` 보여주기 | `useErrorMessage()(error)` |
| 컴포넌트가 `error.status === 404`를 검사하기 | HTTP 클라이언트가 `kind`를 설정하고, 컴포넌트는 `kind`를 검사한다 |
| `throw 'something went wrong'` 또는 일반 객체 throw하기 | `Error` 하위 클래스를 throw한다 |
| `AbortError`를 `network`로 변환하기 | 다시 throw한다 |
| 모든 것에 범용 `Result<T, E>` 타입 쓰기 | 데이터 레이어에서는 throw된 `DataError`, 검증에는 Zod, 도메인 로직에는 작은 union |
| `enum DataErrorKind` | string literal union |
| `mutation.error`를 reducer 상태로 복사하기 | mutation에서 읽는다 |

---

## 체크리스트: 새로운 실패 케이스 처리하기

- [ ] HTTP 클라이언트가 이에 맞는 `kind`(그리고 API가 보낸다면 `code`)를 만든다
- [ ] 해당 kind 또는 기능의 오류 코드에 대해 디자인에서 가져온 번역된 메시지가 있다
- [ ] 올바른 수준에서 처리된다: 라우트 오류 컴포넌트, 인라인 섹션, mutation 상태, 또는 토스트
- [ ] 상세 페이지에서 없는 리소스는 오류 페이지가 아니라 not-found를 렌더링한다
- [ ] MSW가 해당 상태 코드를 반환하는 테스트가 이 실패를 다룬다(**react-integration-testing** 참고)
