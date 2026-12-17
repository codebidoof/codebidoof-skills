---
name: react-data-layer
description: |
  OpenAPI spec으로 기술된 REST API와 통신하는 React SPA를 위한 데이터 레이어 - core/api의 작은 fetch 기반 HTTP 클라이언트, 검증된 환경 설정에서 가져오는 same-origin API 기본 경로, 커밋된 OpenAPI spec 사본에서 생성된 Zod 스키마와 DTO 타입, 일반 async 함수로 이루어진 기능(feature) API 모듈, DTO에서 도메인 타입으로의 매퍼, 요청 본문, 경로 및 쿼리 인코딩, 파일 업로드, AbortSignal 지원, 그리고 각 요소가 어디에 위치하는지를 다룬다. 엔드포인트를 호출하거나, API 함수를 추가하거나, API 계약을 동기화 또는 재생성하거나, 생성된 DTO 스키마를 사용하거나, API 데이터를 도메인 타입으로 매핑하거나, 도메인 타입을 정의하거나, API 기본 경로나 기타 환경 변수를 설정하거나, HTTP 클라이언트를 건드릴 때마다 이 스킬을 사용하라. "API 호출해 줘", "엔드포인트 추가해 줘", "API 함수", "fetch", "HTTP 클라이언트", "요청", "응답", "DTO", "Zod 스키마", "OpenAPI", "스펙", "스펙 동기화해 줘", "API 재생성해 줘", "생성된", "응답 파싱해 줘", "매퍼", "도메인 타입", "기본 URL", "환경 변수", "import.meta.env", "VITE_", "쿼리 파라미터", "파일 업로드해 줘", "FormData", "AbortSignal" 같은 문구에 트리거된다.
---

# React 데이터 레이어

## 원칙

- **일반 함수를 쓰고, repository 레이어는 두지 않는다.** 기능의 `api/` 폴더는 `getNote(noteId)` 같은 async 함수를 export한다. Query options는 이 함수들을 직접 호출한다(**react-server-state** 참고). 테스트는 구현을 교체하는 대신 MSW로 네트워크를 페이크(fake)로 대체한다(**react-integration-testing** 참고).
- **OpenAPI spec이 계약이다.** DTO 스키마와 타입은 spec에서 생성되며, 절대 손으로 작성하지 않는다. 계약 변경은 spec의 diff와 매퍼의 컴파일 오류로 드러난다.
- **모든 응답은 검증된다.** TypeScript 타입은 런타임에 존재하지 않는다. Zod 스키마로 파싱되지 않은 응답은 `unknown`이며, HTTP 클라이언트 외부의 어떤 코드도 이를 다른 것으로 취급해서는 안 된다.
- **DTO는 데이터 레이어에 머문다.** API 함수는 `types.ts`의 도메인 타입을 반환한다. 생성된 코드는 `api/` 폴더와 `core/api`에서만 import한다. API JSON 형태의 변경은 UI 전체가 아니라 하나의 매퍼에서 흡수된다.
- **실패는 `DataError`로 throw된다.** HTTP 클라이언트는 모든 실패를 `DataError`로 변환한다. 데이터 레이어 밖으로는 그 외의 어떤 것도 throw되지 않는다(**react-error-handling** 참고).
- **axios가 아니라 `fetch`를 쓴다.** HTTP 클라이언트는 `core/api`에 있는 수십 줄짜리 코드다.

---

## 레이아웃

```
api/
  openapi.json        # committed copy of the backend's spec
src/core/api/
  generated/          # generated Zod schemas and DTO types. Never edited
  config.ts           # validated environment config (API base path)
  httpClient.ts       # requestJson / requestVoid, auth header, error conversion
  DataError.ts        # see react-error-handling
  queryClient.ts      # see react-server-state
src/features/notes/
  types.ts            # Note, NoteFilter (domain types)
  api/
    noteMapper.ts     # DTO -> domain, domain -> request body
    notesApi.ts       # getNotes, getNote, createNote, ...
    notesQueries.ts   # query keys, queryOptions, mutation hooks (react-server-state)
```

---

## API 계약

백엔드는 OpenAPI spec을 공개하며, 이상적으로는 코드에서 생성하여 스냅샷으로 커밋한다. 프론트엔드는 자체 저장소에 그 사본을 보관하고 이로부터 코드를 생성한다.

| 단계 | 일반적인 스크립트 | 결과 |
|---|---|---|
| 백엔드의 spec을 이 저장소로 복사한다 | `api:sync` 스크립트 | `api/openapi.json`이 변경된다 |
| 사본에서 스키마와 타입을 생성한다 | `api:generate` 스크립트 | `src/core/api/generated/`가 변경된다 |
| 생성된 코드가 spec과 일치하는지 확인한다 | 커밋 게이트나 CI의 `api:check` 스크립트 | 누군가 생성된 코드를 수정했거나 재생성을 잊었을 때 실패한다 |
| 더 이상 컴파일되지 않는 부분을 고친다 | 타입 체커 | 매퍼와 API 함수가 새 계약을 따른다 |

- spec 사본과 생성된 폴더는 커밋된다. spec 변경과 재생성된 코드는 하나의 커밋에 들어간다.
- **생성된 파일을 절대 수정하지 마라.** ESLint와 Prettier 대상에서 제외하라. 잘못된 스키마는 백엔드에서 고치고, 동기화한 뒤 재생성한다.
- **엔드포인트, 필드, enum 값, 오류 코드를 절대 지어내지 마라.** 화면에 필요한 것이 spec에 없다면, 백엔드가 아직 그것을 제공하지 않는 것이다. 멈추고 무엇이 빠졌는지 말하라.
- SDK 없이 Zod 스키마와 TS 타입을 생성하는 제너레이터를 사용하라(예: TypeScript와 Zod 플러그인만 사용하는 `@hey-api/openapi-ts`). 설치할 때마다 출력이 바뀌지 않도록 버전을 정확히 고정하라.
- 모든 컴포넌트 스키마 `X`가 Zod 스키마 `xSchema`와 타입 `X`가 되도록 설정하라: `NoteDto` → `noteDtoSchema` + `NoteDto`, `CreateNoteRequest` → `createNoteRequestSchema` + `CreateNoteRequest`.
- 생성된 객체 스키마는 알 수 없는 키를 제거한다(`z.strictObject`가 아니라 `z.object`). 그래서 응답에 새 필드가 생겨도 앱이 깨지지 않는다.
- 백엔드의 nullability가 계약이다: required 속성은 required이고, nullable 속성은 `.nullable()`이다. 생성된 스키마는 이를 정확히 반영한다.
- UUID는 `format: uuid`인 문자열이다. Instant는 `format: date-time`인 문자열이다. 둘 다 DTO에서는 문자열로 남고 매퍼에서 도메인 값으로 변환된다.
- `int64` 값은 `Number.MAX_SAFE_INTEGER` 미만으로 유지될 때만 `number`로 전달된다. 이보다 커질 수 있는 ID는 spec에서 문자열이어야 한다.

---

## 환경 설정

Vite는 `VITE_` 접두사가 붙은 변수를 `import.meta.env`를 통해 노출한다. 이 변수들은 번들에 컴파일되므로 모든 사용자가 읽을 수 있다. 절대 비밀 값을 넣지 마라(**react-security** 참고).

앱과 API가 하나의 origin을 공유할 때(**react-routing** 참고), API 기본 경로는 `/api` 같은 경로다. 테스트는 MSW 핸들러가 정확히 매칭되도록 절대 경로의 가짜 origin을 사용한다.

```ts
// src/vite-env.d.ts
/// <reference types="vite/client" />

// Module augmentation only works with an interface.
// eslint-disable-next-line @typescript-eslint/consistent-type-definitions
interface ImportMetaEnv {
  readonly VITE_API_BASE_URL: string
}
```

```ts
// src/core/api/config.ts
const configSchema = z.object({
  VITE_API_BASE_URL: z.union([z.string().regex(/^\/[^/]/), z.url()]),
})

const env = configSchema.parse(import.meta.env)

export const apiBaseUrl = env.VITE_API_BASE_URL.replace(/\/$/, '')
```

| 파일 | `VITE_API_BASE_URL` |
|---|---|
| `.env` (커밋됨) | `/api` |
| `.env.test` (커밋됨) | `http://api.test/api` |

- 시작 시점에 파싱하면, 변수가 없을 때 요청이 `undefined/notes`로 가는 대신 명확한 오류와 함께 즉시 실패한다.
- 경로는 하나의 `/`로 시작해야 한다. `//host`는 다른 사이트를 가리키는 프로토콜 상대 URL이 된다.
- 로컬 오버라이드는 `.env.local`(git-ignored)에 둔다.
- Vite 설정에만 필요한 빌드 타임 설정(dev 프록시 대상 등)은 `VITE_` 접두사가 없는 이름을 사용하여 번들에 절대 포함되지 않게 한다.

---

## HTTP 클라이언트 (`core/api`)

```ts
// src/core/api/httpClient.ts
type QueryParams = Record<string, string | number | boolean | null | undefined>

type RequestOptions = {
  query?: QueryParams
  body?: unknown
  signal?: AbortSignal
}

export function apiUrl(path: string, query?: QueryParams): string {
  // The base is a same-origin path in the app and an absolute URL in tests.
  const url = new URL(apiBaseUrl + path, window.location.origin)
  for (const [key, value] of Object.entries(query ?? {})) {
    if (value != null) url.searchParams.set(key, String(value))
  }
  return url.toString()
}

export async function requestJson<T>(
  method: string,
  path: string,
  schema: z.ZodType<T>,
  options: RequestOptions = {},
): Promise<T> {
  const response = await send(method, path, options)
  const json: unknown = await response.json().catch((cause: unknown) => {
    throw new DataError('serialization', { cause })
  })
  const result = schema.safeParse(json)
  if (!result.success) {
    throw new DataError('serialization', { cause: result.error })
  }
  return result.data
}

export async function requestVoid(
  method: string,
  path: string,
  options: RequestOptions = {},
): Promise<void> {
  await send(method, path, options)
}

async function send(method: string, path: string, options: RequestOptions): Promise<Response> {
  const isFormData = options.body instanceof FormData
  let response: Response
  try {
    response = await fetchWithAuth(apiUrl(path, options.query), {
      method,
      signal: options.signal,
      headers: isFormData || options.body === undefined ? {} : { 'Content-Type': 'application/json' },
      body: isFormData ? options.body : options.body === undefined ? undefined : JSON.stringify(options.body),
    })
  } catch (cause) {
    if (isAbortError(cause)) throw cause
    throw new DataError(isTimeoutError(cause) ? 'timeout' : 'network', { cause })
  }
  if (!response.ok) throw await dataErrorFromResponse(response)
  return response
}
```

- `fetchWithAuth`는 액세스 토큰을 추가하고, `401`을 한 번의 refresh와 한 번의 재시도로 처리한다. 세부 사항은 백엔드에 따라 다르다(**react-security** 참고).
- `dataErrorFromResponse`는 상태 코드(그리고 API가 본문에 오류 코드를 보낸다면 그 코드)를 `DataError`로 매핑한다(**react-error-handling** 참고).
- 중단된 요청은 원래의 `AbortError`를 다시 throw한다. TanStack Query는 쿼리가 취소되면 요청을 중단하고 그 오류를 스스로 처리한다.
- `FormData`의 경우 `Content-Type`을 설정하지 마라. 브라우저가 multipart boundary와 함께 설정한다.
- 앱의 그 외 어떤 코드도 백엔드 API를 위해 `fetch`를 호출하지 않는다.

---

## 생성된 스키마 사용하기

```ts
// src/core/api/generated/ (generated from api/openapi.json)
export const noteDtoSchema = z.object({
  id: z.uuid(),
  title: z.string(),
  body: z.string(),
  color: z.string(),
  updatedAt: z.iso.datetime({ offset: true }),
  archivedAt: z.iso.datetime({ offset: true }).nullable(),
})
export type NoteDto = z.infer<typeof noteDtoSchema>

export type CreateNoteRequest = {
  title: string
  body: string
}
```

- **응답 스키마**는 `requestJson`에 전달된다. 목록 엔드포인트는 API 함수에서 `z.array(noteDtoSchema)`를 사용한다.
- **요청 본문**은 생성된 요청 타입을 사용한다. 이는 타입이 지정된 값으로부터 우리 코드가 직접 만들기 때문에 런타임에 검증하지 않는다.
- **응답의 enum은 알 수 없는 값에도 살아남아야 한다.** 백엔드가 값을 추가했다고 해서 그 필드를 읽는 모든 화면이 깨져서는 안 된다. 프로젝트마다 한 가지 방식을 골라 모든 곳에서 사용하라:
  - 생성 전에 응답 enum을 `string`으로 완화하고(메모리상의 spec에 대한 작은 전처리 단계), 매퍼가 알려진 값을 도메인 union으로 매핑하고 알 수 없는 값의 대체값을 고르게 한다. 요청에서만 쓰이는 enum은 엄격하게 유지한다.
  - 또는 생성된 코드에서는 엄격하게 유지하고, 사용하는 곳에서 스키마를 확장한다: `noteDtoSchema.extend({ color: noteColorDtoSchema.catch('BLUE') })`, 그리고 이유를 설명하는 짧은 주석을 단다.
- **생성된 스키마를 수정하려고 기능 안으로 절대 복사하지 마라.** 사용하는 곳에서 확장하거나, spec을 고쳐라.

---

## 도메인 타입과 매퍼

```ts
// src/features/notes/types.ts
export type NoteColor = 'red' | 'green' | 'blue' | 'unknown'

export type Note = {
  id: string
  title: string
  body: string
  color: NoteColor
  updatedAt: Date
  archivedAt: Date | null
}

export type NoteFilter = 'all' | 'archived'
```

```ts
// src/features/notes/api/noteMapper.ts
export function toNote(dto: NoteDto): Note {
  return {
    id: dto.id,
    title: dto.title,
    body: dto.body,
    color: toNoteColor(dto.color),
    updatedAt: new Date(dto.updatedAt),
    archivedAt: dto.archivedAt === null ? null : new Date(dto.archivedAt),
  }
}

function toNoteColor(value: string): NoteColor {
  switch (value) {
    case 'RED':
      return 'red'
    case 'GREEN':
      return 'green'
    case 'BLUE':
      return 'blue'
  }
  return 'unknown'
}

export function toCreateNoteRequest(values: NoteFormValues): CreateNoteRequest {
  return { title: values.title.trim(), body: values.body }
}
```

- 도메인 타입은 UI가 원하는 형태를 사용한다: ISO 문자열 대신 `Date`, 여러 개의 optional 필드 대신 discriminated union, API가 다른 이름을 쓰더라도 개념마다 하나의 이름.
- 매퍼는 `to<Target>` 형식으로 이름 붙인 일반 export 함수다. 순수 함수이며 단위 테스트한다(**react-unit-testing** 참고).
- 도메인 타입은 `api/`에서 절대 import하지 않는다.
- 지금은 형태가 동일하더라도 매퍼를 유지하라. 매퍼는 향후 API 변경을 흡수하는 곳이다.

---

## API 함수

```ts
// src/features/notes/api/notesApi.ts
export async function getNotes(filter: NoteFilter, signal?: AbortSignal): Promise<Note[]> {
  const dtos = await requestJson('GET', '/notes', z.array(noteDtoSchema), {
    query: { archived: filter === 'archived' },
    signal,
  })
  return dtos.map(toNote)
}

export async function getNote(noteId: string, signal?: AbortSignal): Promise<Note> {
  const dto = await requestJson('GET', `/notes/${encodeURIComponent(noteId)}`, noteDtoSchema, { signal })
  return toNote(dto)
}

export async function createNote(values: NoteFormValues): Promise<Note> {
  const dto = await requestJson('POST', '/notes', noteDtoSchema, {
    body: toCreateNoteRequest(values),
  })
  return toNote(dto)
}

export async function deleteNote(noteId: string): Promise<void> {
  await requestVoid('DELETE', `/notes/${encodeURIComponent(noteId)}`)
}
```

- 엔드포인트마다 함수 하나를 두고, 하는 일에 따라 이름을 붙인다: `getX`, `getXs`, `createX`, `updateX`, `deleteX`, 또는 도메인 동사(`archiveNote`).
- **경로에 보간되는 모든 값은 `encodeURIComponent`를 거친다.** `/`나 `?`가 포함된 ID가 호출되는 엔드포인트를 바꿔서는 안 된다.
- 쿼리 파라미터는 문자열로 조립하지 않고 반드시 `query`를 통해 전달한다.
- 읽기 함수는 optional `AbortSignal`을 받아 그대로 전달한다. 쿼리 함수는 TanStack Query가 제공하는 signal을 전달한다.
- API 함수는 도메인 타입이나 폼 값을 받고 반환하며, DTO는 절대 받거나 반환하지 않는다.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 응답 스키마 (생성됨) | `<model>DtoSchema` | `noteDtoSchema` |
| 응답 타입 (생성됨) | `<Model>Dto` | `NoteDto` |
| 요청 본문 타입 (생성됨) | `<Verb><Model>Request` | `CreateNoteRequest` |
| 매퍼 | `to<Target>` | `toNote`, `toCreateNoteRequest` |
| API 모듈 | `<feature>Api.ts` | `notesApi.ts` |
| API 함수 | 동사 + 모델 | `getNote`, `createNote`, `archiveNote` |
| 도메인 타입 | 접미사 없는 일반 이름 | `Note`, `NoteFilter` |

---

## 체크리스트: 엔드포인트 추가하기

- [ ] 엔드포인트가 백엔드의 spec에 존재한다. 없다면 멈추고 무엇이 빠졌는지 말한다
- [ ] spec을 동기화하고 코드를 재생성했으며, spec과 생성된 코드를 함께 커밋했다
- [ ] 기능의 `types.ts`에 도메인 타입이 있다(또는 기존 타입을 재사용한다)
- [ ] 생성된 DTO 타입으로부터 변환하는 매퍼가 `api/<model>Mapper.ts`에 있으며, null 값, 알 수 없는 enum 값, 기타 엣지 케이스에 대한 단위 테스트가 있다
- [ ] `requestJson`/`requestVoid`를 사용하고, 경로 파라미터를 인코딩하고, signal을 전달하는 API 함수가 `api/<feature>Api.ts`에 있다
- [ ] Query options 또는 mutation이 `api/<feature>Queries.ts`에 있다(**react-server-state** 참고)
- [ ] 기능의 테스트에 해당 엔드포인트의 MSW 핸들러가 있다(**react-integration-testing** 참고)
