---
name: react-security
description: |
  자체 API를 대상으로 토큰 기반 인증을 사용하는 React SPA의 클라이언트 측 보안 - 메모리에만 보관하는 access token, core/auth의 세션 상태, 하나의 공유된 진행 중 refresh와 401 시 단 한 번의 재시도를 갖춘 fetchWithAuth 래퍼, JavaScript가 절대 보지 못하는 httpOnly SameSite=Strict 쿠키에 담긴 회전(rotating) refresh token, 시작 시 refresh 엔드포인트를 통한 세션 복원, 세션 종료(토큰, Query 캐시, 사용자 범위 스토리지를 지우고 다른 탭에 알림), 탭 간 refresh 조율, UX 용도일 뿐인 라우트 가드, 안전한 로그인 후 리다이렉트, XSS 규칙(dangerouslySetInnerHTML, 사용자가 제공한 URL, target=_blank), 공개 VITE_ 변수, CSP 호환성, 로깅, 패스워드 매니저 친화적 폼, 의존성 위생을 다룬다. 로그인, 로그아웃, 회원가입, 토큰, 세션, 인증 헤더, 401 처리, 보호된 라우트, 로그인 후 리다이렉트, 사용자가 제공한 HTML이나 URL 렌더링, 환경 변수, 브라우저 스토리지, 서드파티 스크립트, 보안 헤더를 건드릴 때마다 이 스킬을 사용하라. "보안", "인증", "쿠키", "httpOnly", "SameSite", "CSRF", "로그인", "로그아웃", "사인인", "세션", "액세스 토큰", "리프레시 토큰", "Authorization 헤더", "401", "보호된 라우트", "로그인 후 리다이렉트", "localStorage", "sessionStorage", "XSS", "dangerouslySetInnerHTML", "새니타이즈", "DOMPurify", "javascript: URL", "target=_blank", "CSP", "콘텐츠 보안 정책", "시크릿", "API 키", "VITE_", "비밀번호 필드", "자동 완성" 같은 문구에서 트리거하라.
---

# React 보안 (클라이언트 측)

## 원칙

- **백엔드가 보안 경계다.** 라우트 가드, 숨겨진 버튼, 비활성화된 필드는 UX다. 모든 인가 결정은 API가 강제한다. "UI가 그것을 제공하지 않는다"를 보호 수단으로 취급하지 마라.
- **XSS가 SPA의 주된 위협이다.** 페이지에서 실행되는 모든 스크립트는 사용자가 할 수 있는 모든 일을 할 수 있으며, JavaScript가 접근할 수 있는 것은 무엇이든 읽을 수 있다. 토큰을 JavaScript가 읽을 수 있는 스토리지에 두지 말고, 신뢰할 수 없는 콘텐츠가 스크립트가 되지 않게 하라.
- **access token은 메모리에만 둔다.** `localStorage`, `sessionStorage`, IndexedDB, JavaScript가 읽을 수 있는 쿠키에는 절대 두지 마라.
- **refresh token은 절대 JavaScript에 도달하지 않는다.** 백엔드가 이를 httpOnly 쿠키로 설정하고, 브라우저가 refresh 및 logout 요청과 함께 보낸다.
- **인증 코드는 보안에 결정적이다.** `core/auth`와 HTTP 클라이언트의 인증 처리에 대한 변경은 별도의 커밋과 PR로 분리하고 집중된 리뷰를 받는다.
- **추측한 계약을 기준으로 인증을 구현하지 마라.** 엔드포인트 경로, 응답 형태, 쿠키 동작은 API 명세에서 가져온다. 백엔드가 아직 아래 흐름을 지원하지 않는다면(예를 들어 refresh token을 본문으로 반환한다면) 멈추고 문제를 제기하라. refresh token을 브라우저 스토리지에 저장하는 방식으로 절대 후퇴하지 마라.

---

## 각 요소의 위치

| 요소 | 위치 |
|---|---|
| 세션 상태, access token, `ensureSession`, `endSession` | `src/core/auth/session.ts` |
| `fetchWithAuth` (인증 헤더, refresh, 재시도) | `src/core/auth/fetchWithAuth.ts`, HTTP 클라이언트가 사용 |
| 인증 호출: 로그인, 회원가입, refresh, 로그아웃 | `src/core/auth/authApi.ts` |
| 세션 종료에 대한 반응(캐시 지우기, 리다이렉트) | `src/app` |
| 라우트 가드 | `src/app/routes/_authenticated.tsx` 같은 경로 없는 레이아웃 라우트 (**react-routing** 참고) |
| 로그인 및 회원가입 화면 | 기능(feature), 예를 들어 `src/features/auth/` |

`core/auth`는 자신을 사용하는 HTTP 클라이언트를 import해서는 안 된다. 자체 호출은 API 설정의 `apiBaseUrl`과 함께 `fetch`를 직접 사용하므로, 실패하는 refresh가 또 다른 refresh를 일으킬 수 없다.

---

## 토큰과 Refresh 쿠키

| | Access token | Refresh token |
|---|---|---|
| 형태 | 수명이 짧은 JWT | 불투명한 랜덤 문자열, refresh할 때마다 회전 |
| 전달 경로 | 로그인과 refresh의 JSON 본문 | `Set-Cookie` 헤더: `HttpOnly`, `Secure`, `SameSite=Strict`, 경로는 인증 엔드포인트로 제한 |
| 보관 위치 | `core/auth`의 모듈 변수 | 브라우저의 쿠키 저장소. JavaScript는 읽을 수 없다 |
| 전송 방식 | `Authorization: Bearer <token>` | 쿠키로, refresh와 logout 시 자동으로 |

- 앱과 API가 하나의 origin에 있으면(**react-routing** 참고), `fetch`는 기본값인 `credentials: 'same-origin'`으로 쿠키를 보낸다. `credentials: 'include'`를 설정하지 말고, CORS 처리도 추가하지 마라.
- same-origin API에서 `SameSite=Strict`는 다른 사이트가 브라우저로 하여금 쿠키를 보내게 할 수 없다는 뜻이며, 이것이 refresh 및 logout 엔드포인트의 CSRF를 막는다. CSRF를 다시 검토하지 않고 이 엔드포인트들을 다른 origin으로 옮기지 마라.
- JavaScript에서 refresh 쿠키를 읽거나, 설정하거나, 삭제하려고 하지 마라. 로그아웃이 백엔드에서 쿠키를 지운다.

---

## 세션 상태

```ts
// src/core/auth/session.ts
export type SessionStatus = 'unknown' | 'authenticated' | 'anonymous'

let accessToken: string | null = null
let status: SessionStatus = 'unknown'
const listeners = new Set<() => void>()

export function getAccessToken(): string | null {
  return accessToken
}

export function startSession(token: string) {
  accessToken = token
  setStatus('authenticated')
}

export function endSession() {
  accessToken = null
  setStatus('anonymous')
}

export function useSessionStatus(): SessionStatus {
  return useSyncExternalStore(subscribe, () => status)
}

// subscribe, setStatus and onSessionEnded notify listeners
```

- 토큰은 모듈 변수이며, React 상태도 context도 아니다. HTTP 클라이언트는 React 없이 토큰을 읽는다.
- 새로고침하면 토큰이 사라진다. 이것은 의도된 것이다. 세션은 시작 시 복원된다(아래 참고).
- `core/auth` 바깥의 어떤 것도 토큰을 읽거나 저장하지 않는다.

### 시작 시 복원

`ensureSession()`은 페이지 로드당 한 번 세션을 복원하고 사용자가 로그인했는지를 반환한다. 라우트 가드가 이를 await하므로, 보호된 페이지는 답이 나오기 전에 절대 렌더링되지 않는다:

```ts
let restoring: Promise<boolean> | null = null

export function ensureSession(): Promise<boolean> {
  if (status !== 'unknown') return Promise.resolve(status === 'authenticated')
  restoring ??= restoreSession().then((token) => {
    if (token) startSession(token)
    else endSession()
    return token !== null
  })
  return restoring
}
```

`authApi.ts`의 `restoreSession()`은 refresh 엔드포인트를 호출한다. 브라우저에 아직 유효한 refresh 쿠키가 있으면 응답에 새 access token이 담기고 세션이 계속된다. 그렇지 않으면(쿠키 없음, 만료, 폐기) 백엔드는 `401`로 응답하고 사용자는 익명이 된다. 이것은 `refreshAccessToken()`과 같은 호출이다. 호출하는 쪽만 다르다.

---

## fetchWithAuth

```ts
// src/core/auth/fetchWithAuth.ts
let refreshing: Promise<boolean> | null = null

export async function fetchWithAuth(url: string, init: RequestInit): Promise<Response> {
  const token = getAccessToken()
  const response = await fetch(url, withAuthHeader(init, token))
  if (response.status !== 401 || token === null) return response

  const refreshed = await refreshOnce()
  if (!refreshed) {
    endSession()
    return response
  }
  return fetch(url, withAuthHeader(init, getAccessToken()))
}

function refreshOnce(): Promise<boolean> {
  refreshing ??= refreshAccessToken()
    .then((token) => {
      if (token) startSession(token)
      return token !== null
    })
    .finally(() => {
      refreshing = null
    })
  return refreshing
}
```

- **하나의 공유된 진행 중 refresh.** 동시에 `401`로 실패한 요청 열 개는 한 번의 refresh를 일으키고, 열 개 모두 그것을 기다린다.
- **한 번만 재시도.** refresh가 성공한 뒤에도 다시 `401`로 실패하는 요청은 그대로 반환된다. 루프는 없다.
- **토큰 없는 요청**(로그인, 공개 엔드포인트)은 절대 refresh를 일으키지 않는다.
- 재시도되는 요청은 다시 보낼 수 있어야 한다. 본문은 문자열이나 `FormData`이며, 스트림은 절대 아니다.
- refresh가 실패하면 세션이 종료된다. 원래의 `401`은 `DataError('unauthorized')`가 되며, UI는 이를 오류로 표시하지 않는다(**react-error-handling** 참고).

### 여러 탭

각 탭은 자체 메모리 내 토큰과 자체 refresh를 가진다.

- 백엔드가 사용할 때마다 refresh token을 회전시키면, 모든 탭이 하나의 쿠키를 공유한다. 두 탭이 같은 순간에 refresh하면 같은 이전 토큰을 보내게 되고, 두 번째 탭은 실패한다. Web Locks API로 탭 간 refresh를 직렬화하라: `navigator.locks.request('auth-refresh', refreshAccessToken)`. 그러면 두 번째 탭은 이미 회전된 쿠키를 보낸다.
- 한 탭에서의 로그아웃은 모든 탭의 세션을 종료한다. `BroadcastChannel`로 이를 브로드캐스트하고, 메시지가 도착하면 `endSession()`을 호출하라.

---

## 세션 종료

로그아웃 시, refresh 실패 시, 다른 탭에서 온 로그아웃 브로드캐스트 시:

1. `endSession()`이 토큰을 지우고 상태를 `anonymous`로 설정한다.
2. `src/app`이 이를 수신(`onSessionEnded`)하여 `queryClient.clear()`를 호출하므로, 다음 사용자가 캐시된 데이터를 보지 못한다(**react-server-state** 참고).
3. 브라우저 스토리지의 사용자 범위 데이터(임시 저장본)가 제거된다.
4. 앱은 현재 위치를 `redirect`로 하여 로그인 페이지로 이동한다.
5. 명시적 로그아웃 시에는 백엔드에 알려서(`authApi.logout()`) refresh token을 폐기하고 쿠키를 지울 수 있게 한다.
6. 명시적 로그아웃 없이 종료된 세션(refresh 실패)은 디자인이 보여주는 형태로 세션이 만료되었음을 사용자에게 알린다.

---

## 로그인 후 리다이렉트

`redirect` 검색 파라미터는 사용자가 제어한다. 앱 내부의 경로일 때만 따라가라:

```ts
export function safeRedirectPath(value: unknown): string {
  if (typeof value !== 'string') return '/'
  if (!value.startsWith('/') || value.startsWith('//') || value.startsWith('/\\')) return '/'
  return value
}
```

그렇지 않으면 `//evil.example`이나 `https://evil.example` 같은 값이 방금 로그인한 사용자를 다른 사이트로 보내게 된다(open redirect).

---

## XSS

- **React는 텍스트를 이스케이프한다.** `{note.title}`은 무엇을 담고 있든 안전하다.
- **API나 사용자에게서 온 콘텐츠로 `dangerouslySetInnerHTML`을 쓰지 마라.** 리치 HTML을 반드시 보여줘야 한다면, `core/ui`의 컴포넌트 하나가 DOMPurify로 이를 정화(sanitize)하며, 그 컴포넌트가 `dangerouslySetInnerHTML`을 사용하는 유일한 곳이다. 마크업이 있는 번역은 `Trans` 컴포넌트를 사용한다.
- **데이터에서 온 URL은 검사한다.** 사용자 콘텐츠로 만든 `href`나 `src`는 `https:`, `http:`, `mailto:`만 허용한다. `href`의 `javascript:` URL은 클릭 시 스크립트를 실행한다. 그 외에는 `undefined`를 반환하는 `core`의 `safeUrl(value)` 헬퍼를 사용하라. React가 이를 막아줄 것이라고 의존하지 마라.
- **`target="_blank"`**에는 `rel="noopener noreferrer"`를 붙인다.
- **`eval`, `new Function`, 문자열을 넘긴 `setTimeout`을 쓰지 마라.**
- **리뷰 없이 서드파티 스크립트**(분석, 채팅 위젯, 태그 매니저)를 넣지 마라. 이들은 앱과 같은 권한으로 실행된다.

---

## 설정과 시크릿

- 모든 `VITE_` 변수는 번들에 컴파일되어 누구나 읽을 수 있다. **프론트엔드에 시크릿을 두지 마라.** 클라이언트에 반드시 있어야 하는 API 키는 설계상 공개된 것이다(제공자 측에서 도메인이나 범위로 제한된다).
- 비밀로 유지해야 하는 값은 백엔드의 엔드포인트 뒤에 둔다.
- Vite 설정만 필요로 하는 빌드 타임 값(프록시 대상)에는 `VITE_` 접두사를 붙이지 않는다.

---

## 브라우저 스토리지

| 데이터 | `localStorage`/`sessionStorage`에 허용되는가? |
|---|---|
| 모든 종류의 토큰 | 아니오 |
| 개인 데이터, API 응답 | 아니오 |
| UI 환경설정(접힌 사이드바) | 예 |
| 사용자가 유지되길 기대하는 임시 저장본 | 예, 로그아웃 시 제거 |

---

## 호스팅 헤더

보안 헤더는 앱 코드가 아니라 호스팅 설정이 지정한다. 앱이 이 헤더들과 호환되도록 유지하라:

- `script-src 'self'`를 가진 **Content Security Policy**: 앱에 인라인 스크립트와 `eval`이 없어야 한다.
- 클릭재킹 방지를 위한 `frame-ancestors 'none'`(또는 `X-Frame-Options: DENY`).
- `Referrer-Policy: strict-origin-when-cross-origin`.
- HSTS와 함께 HTTPS만 사용.

---

## 폼과 패스워드

- 로그인 및 회원가입 폼은 올바른 `autocomplete` 값(`username`, `email`, `current-password`, `new-password`)을 사용하여, 패스워드 매니저가 작동하고 강력한 패스워드를 제안할 수 있게 한다.
- 패스워드 필드는 `type="password"`다. 패스워드를 URL이나 검색 파라미터에 절대 넣지 마라.
- 패스워드 필드에 붙여넣기를 막지 마라.
- 로그인 오류는 백엔드의 세부 정보가 무엇이든 계정이 존재하는지 여부를 드러내지 않는다("email or password is wrong").
- 로그인 및 회원가입의 rate limiting(`429`)은 디자인에 정해진 메시지로 표시하며, `Retry-After`가 있으면 그것을 사용한다(**react-error-handling** 참고).

---

## 로깅과 오류

- 토큰, `Authorization` 헤더, 패스워드, 인증 호출의 요청 본문을 절대 로그로 남기지 마라. 개발 환경에서도 마찬가지다.
- 오류 리포트는 헤더와 본문을 제거한다(**react-error-handling** 참고).

---

## 의존성

- `package-lock.json`을 커밋하라. CI에서는 `npm ci`로 설치하라.
- 정기적으로 `npm audit`을 실행하라. 새 패키지를 추가하기 전에 유지보수 및 다운로드 이력을 확인하라(**react-project-structure** 참고).
- 의존성은 적을수록 좋다. 모든 패키지는 페이지에 대한 전체 접근 권한으로 실행된다.

---

## 테스트

- MSW를 대상으로 한 `fetchWithAuth`(**react-integration-testing** 참고):
  - 동시에 `401`을 받은 여러 요청은 정확히 한 번의 refresh 호출을 일으킨다
  - refresh 후에도 여전히 `401`을 받는 요청은 다시 재시도되지 않는다
  - 실패한 refresh는 세션을 종료한다
  - 토큰 없는 요청은 절대 refresh를 일으키지 않는다
- MSW를 대상으로 한 `restoreSession`: refresh 엔드포인트의 `200`은 세션을 시작하고, `401`은 오류 없이 사용자를 익명으로 만든다.
- 라우트 가드: 보호된 URL을 여는 익명 사용자는 로그인 페이지에 도달하고, 로그인 후 그 URL로 돌려보내진다.
- 로그아웃은 Query 캐시를 지운다. 테스트는 사용자 A로 로그인하고, 로그아웃한 다음, 사용자 B로 로그인하여 A의 데이터를 보지 않는지 확인한다.
- `safeRedirectPath`와 `safeUrl`은 생각할 수 있는 모든 악의적 형태로 단위 테스트를 받는다(**react-unit-testing** 참고).

---

## 체크리스트: 인증 변경 또는 신뢰할 수 없는 콘텐츠 렌더링

- [ ] access token은 메모리에만, refresh token은 httpOnly 쿠키에만 있고, 브라우저 스토리지나 로그에는 절대 없다
- [ ] 401 처리는 하나의 공유 refresh와 한 번의 재시도를 갖춘 `fetchWithAuth`를 거친다
- [ ] 세션 종료는 토큰, Query 캐시, 사용자 범위 스토리지를 지우고 다른 탭에 알린다
- [ ] 보호된 페이지는 가드 아래에 있다. 백엔드는 자체적으로 접근을 강제한다
- [ ] 로그인 후 리다이렉트는 `safeRedirectPath`를 거친다
- [ ] 정화 컴포넌트 밖에는 `dangerouslySetInnerHTML`이 없고, 데이터에서 온 URL은 `safeUrl`을 거친다
- [ ] `VITE_` 변수에 시크릿이 없다
- [ ] 인증 변경은 위에 나열된 테스트와 함께 별도의 커밋으로 분리되어 있다
