---
name: react-integration-testing
description: |
  React SPA를 위한 컴포넌트, 통합, end-to-end 테스트 - jsdom을 사용하는 Vitest, role과 label로 조회하는 React Testing Library 쿼리, user-event, renderWithProviders 헬퍼(새 QueryClient, i18n, memory router), props만 사용하는 Screen 테스트, 실제 API 함수와 HTTP 클라이언트를 MSW 핸들러에 대해 실행하는 Root 및 라우트 테스트, 요청과 오류 상태 단언, 느린 응답과 순서가 뒤바뀐 응답, 그리고 로컬에서 실행 중인 백엔드에 대해 실행되며 머지 게이트가 아닌 e2e/의 Playwright E2E 테스트를 다룬다. 컴포넌트를 렌더링하거나, MSW를 사용하거나, 페이지나 라우트를 테스트하거나, 폼 제출을 테스트하거나, HTTP 클라이언트나 API 함수를 테스트하거나, Playwright 테스트를 작성하는 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "컴포넌트 테스트", "통합 테스트", "화면 테스트해 줘", "페이지 테스트해 줘", "폼 테스트해 줘", "Testing Library", "render", "screen.getByRole", "findByRole", "userEvent", "MSW", "API 모킹해 줘", "http.get", "HttpResponse", "setupServer", "renderWithProviders", "renderAppAt", "E2E", "엔드투엔드", "Playwright", "e2e 테스트" 같은 문구에 트리거된다.
---

# React 통합 테스트와 E2E 테스트

## 테스트 유형

| 유형 | 실제로 실행되는 것 | 페이크로 대체되는 것 | 위치 |
|---|---|---|---|
| **Screen 테스트** | Screen + 그 자식 컴포넌트 + i18n | 그 외 전부: state와 `onAction`은 props다 | Screen 옆, `NoteListScreen.test.tsx` |
| **Feature 테스트** | Root + view-model hook + 쿼리 + API 함수 + HTTP 클라이언트 + 매퍼 | 네트워크 (MSW) | Root 옆 또는 기능의 `components/` 안 |
| **라우트 테스트** | 특정 URL에서의 라우터 전체, loader, guard, not-found, 그리고 기능 하나 | 네트워크 (MSW) | `src/app/*.test.tsx` |
| **API 테스트** | HTTP 클라이언트 또는 API 함수 | 네트워크 (MSW) | 모듈 옆 |
| **E2E** | 브라우저에서 빌드된 앱과 로컬에서 실행 중인 백엔드 | 없음 | `e2e/` |

MSW는 네트워크만 대체한다. HTTP 클라이언트, Zod 스키마, 매퍼, TanStack Query는 모두 실제로 실행된다. 페이크(fake) repository도 없고, 프로젝트 모듈에 대한 `vi.mock`도 없다.

**react-unit-testing**의 적대적 방법론이 여기에도 적용된다: 테스트를 작성하기 전에 화면이 어떻게 깨질 수 있는지 열거하라. 컴포넌트 수준의 일반적인 파괴 벡터(break vector): 비어 있음, 항목 하나와 여러 개; 매우 긴 텍스트; 화면이 받을 수 있는 모든 오류 kind; 중복 제출; 느린 응답; 키보드만 사용.

---

## 테스트 이름 — 반드시 한국어로

**모든 `it(...)` / `test(...)` 설명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 동작을 설명하는 문장으로 써라: `it('삭제하기 전에 확인을 요청한다')`.
- `it.each`의 이름 템플릿과 Playwright E2E의 `test(...)` 제목도 똑같이 한국어로 쓴다.
- `describe`에는 테스트 대상의 식별자(`describe('NoteListScreen')`)를 그대로 쓴다. 상황을 묶는 `describe`라면 한국어로 쓴다.
- 코드 식별자와 고유 명칭(`JSON`, `502`)은 번역하지 말고 원문 그대로 넣어라.

---

## 설정

```ts
// src/testSetup.ts
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => {
  cleanup()
  server.resetHandlers()
})
afterAll(() => server.close())
```

```ts
// src/core/testing/mswServer.ts
export const server = setupServer()
```

- **`onUnhandledRequest: 'error'`**는 아무도 선언하지 않은 요청을 보내는 테스트를 실패시킨다. 예상치 못한 요청은 버그이거나 누락된 핸들러다.
- 서버는 **기본 핸들러 없이** 시작한다. 각 테스트는 자신이 사용하는 엔드포인트를 `server.use(...)`로 정확히 선언한다.
- `.env.test`는 API 기본 URL을 고정된 가짜 origin(`http://api.test/...`)으로 설정한다. 핸들러는 HTTP 클라이언트의 `apiUrl(...)`로 URL을 만들므로 정확히 일치한다.

### 렌더 헬퍼

```tsx
// src/core/testing/renderWithProviders.tsx
type Options = {
  queryClient?: QueryClient
}

/** Renders [ui] inside a memory router with a fresh QueryClient and test i18n. */
export async function renderWithProviders(ui: ReactNode, { queryClient = createTestQueryClient() }: Options = {}) {
  const rootRoute = createRootRoute({ component: () => <>{ui}</> })
  const router = createRouter({ routeTree: rootRoute, history: createMemoryHistory() })
  await router.load()
  const user = userEvent.setup()
  const result = render(
    <I18nextProvider i18n={createTestI18n()}>
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    </I18nextProvider>,
  )
  return { user, queryClient, router, ...result }
}
```

- `<Link>`를 렌더링하는 컴포넌트에는 라우터가 필요하다. 헬퍼는 컴포넌트를 라우트 하나짜리 memory router로 감싸고 렌더링 전에 로드하므로, 첫 쿼리를 동기적으로 할 수 있다.
- `userEvent.setup()`은 렌더링 전에 생성되어 반환되므로, 각 테스트는 하나의 `user` 인스턴스를 사용한다.
- 전체 라우트에는 실제 라우트 트리를 사용하는 `renderAppAt(path)`를 사용하라(**react-routing** 참고).

---

## Screen 테스트

Screen은 state와 `onAction`을 props로 받는다. MSW도, QueryClient 데이터도 없다.

```tsx
describe('NoteListScreen', () => {
  it('삭제하기 전에 확인을 요청한다', async () => {
    const onAction = vi.fn()
    const { user } = await renderWithProviders(
      <NoteListScreen state={aNoteListState({ notes: [aNote({ id: 'n1', title: 'Groceries' })] })} onAction={onAction} />,
    )

    await user.click(screen.getByRole('button', { name: 'Delete Groceries' }))

    expect(onAction).toHaveBeenCalledWith({ type: 'deleteClick', noteId: 'n1' })
  })

  it('노트가 없으면 빈 상태를 표시한다', async () => {
    await renderWithProviders(<NoteListScreen state={aNoteListState({ notes: [] })} onAction={vi.fn()} />)

    expect(screen.getByRole('heading', { name: 'No notes yet' })).toBeInTheDocument()
  })
})
```

- Screen이 렌더링할 수 있는 모든 구별되는 상태를 다뤄라: 비어 있음, 로드됨, 긴 콘텐츠, 각 오류, 대기 중인 mutation, 열린 다이얼로그. 이 테스트들이 Screen의 preview를 대신한다.
- 보낸 action을 그 payload와 함께 단언하라. 그것이 Screen의 출력이다.

---

## Feature 테스트 (Root + MSW)

```tsx
describe('NoteListRoot', () => {
  it('삭제를 확인하면 노트를 제거한다', async () => {
    let notes = [aNoteDto({ id: 'n1', title: 'Groceries' }), aNoteDto({ id: 'n2', title: 'Ideas' })]
    server.use(
      http.get(apiUrl('/notes'), () => HttpResponse.json(notes)),
      http.delete(apiUrl('/notes/n1'), () => {
        notes = notes.filter((note) => note.id !== 'n1')
        return new HttpResponse(null, { status: 204 })
      }),
    )
    const { user } = await renderWithProviders(
      <NoteListRoot filter="all" query="" onSearchChange={vi.fn()} />,
    )

    await user.click(await screen.findByRole('button', { name: 'Delete Groceries' }))
    await user.click(screen.getByRole('button', { name: 'Delete' }))

    await waitForElementToBeRemoved(() => screen.queryByText('Groceries'))
    expect(screen.getByText('Ideas')).toBeInTheDocument()
  })

  it('다른 곳에서 노트가 변경되었으면 충돌 메시지를 표시한다', async () => {
    server.use(
      http.get(apiUrl('/notes'), () => HttpResponse.json([aNoteDto({ id: 'n1', title: 'Groceries' })])),
      http.delete(apiUrl('/notes/n1'), () => HttpResponse.json({ code: 'NOTE_CHANGED' }, { status: 409 })),
    )
    // ...
    expect(await screen.findByRole('alert')).toHaveTextContent('This note was changed by someone else.')
  })
})
```

- 핸들러는 도메인 객체가 아니라 DTO fixture(`aNoteDto`)로 만든 **DTO 형태의 JSON**을 반환한다. 그러면 실제 스키마와 매퍼가 실행되고, 현실적인 데이터를 거부하는 스키마는 테스트를 실패시킨다.
- 핸들러는 spec에 나열된 상태 코드와 오류 코드를 포함해 OpenAPI spec을 따른다. 엔드포인트가 아직 배포되지 않았더라도 핸들러를 위해 형태나 코드를 절대 지어내지 마라.
- mutation이 다음 `GET`의 반환값을 바꿔야 할 때는 핸들러 상태를 테스트 안에 둔다(`let notes`). 그렇게 invalidation을 테스트한다.
- 여러 테스트 파일이 같은 엔드포인트를 필요로 하게 되면, 기능은 핸들러 팩토리를 자신의 `testing/` 폴더에 모아둘 수 있다.

### 보낸 내용 단언하기

```ts
let receivedBody: unknown
server.use(
  http.post(apiUrl('/notes'), async ({ request }) => {
    receivedBody = await request.json()
    return HttpResponse.json(aNoteDto({ id: 'new' }), { status: 201 })
  }),
)
// ... fill the form, submit
await waitFor(() => expect(receivedBody).toEqual({ title: 'Groceries', body: '' }))
```

폼 값에서 요청으로의 매핑이 중요할 때(trim, 기본값, 필드 이름)는 요청 본문을 단언하라. 그렇지 않다면 사용자가 보는 것을 단언하라.

### 실패와 타이밍 케이스

| 케이스 | 핸들러 |
|---|---|
| 오류 상태 코드 | `HttpResponse.json({ code: 'X' }, { status: 409 })` |
| Rate limit | `HttpResponse.json({ code: 'X' }, { status: 429, headers: { 'Retry-After': '30' } })` |
| 네트워크 실패 | `HttpResponse.error()` |
| 잘못된 응답 형태 | `HttpResponse.json({ unexpected: true })` |
| 느린 응답 (대기 상태, 중복 제출) | 반환 전에 `await delay(500)`, 또는 `delay('infinite')` |
| 순서가 뒤바뀐 응답 (입력하며 검색) | 요청마다 다른 `delay`, 최신 쿼리의 결과가 이기는지 단언 |

중복 제출: submit을 빠르게 두 번 클릭하고 핸들러가 한 번만 실행되었는지 단언하라.

---

## 쿼리와 상호작용

- **role과 accessible name으로 먼저 조회하라**(`getByRole('button', { name: 'Save' })`). 그다음 label(`getByLabelText`), 그다음 텍스트로 조회하라. role로 요소를 찾지 못하는 테스트는 종종 접근성 버그를 발견한 것이다.
- 사용자가 인지할 수 있는 어떤 것도 요소를 식별하지 못할 때만 `data-testid`를 사용하라.
- **비동기 작업 후에 나타나는 모든 것에는 `findBy*`를 사용하라.** 이미 있는 것에는 `getBy*`. `queryBy*`는 부재를 단언할 때만 사용하라.
- `waitFor`는 DOM이 나타나는 것과 관련 없는 단언(요청 본문, 콜백)에만 사용하라. `user` 액션을 `waitFor` 안에 절대 넣지 마라.
- `user.click`, `user.type`, `user.keyboard`를 사용하고, `fireEvent`는 절대 쓰지 마라. `user-event`는 브라우저가 수행하는 전체 이벤트 시퀀스를 실행한다.
- 중요한 흐름에서는 키보드 경로를 테스트하라: `await user.tab()`, `await user.keyboard('{Enter}')`. 드래그 앤 드롭에는 키보드 테스트(Space, 화살표, Space)를 둔다.
- 같은 텍스트가 두 번 존재할 때는 `within(screen.getByRole('dialog'))`로 범위를 좁혀라.
- 실제 번역 파일의 텍스트로 단언하라. 테스트는 앱의 인스턴스와 분리된 `createTestI18n()` 인스턴스로 렌더링한다.
- fake timer를 사용할 때는 `userEvent.setup({ advanceTimers: vi.advanceTimersByTime })`으로 user를 생성하라.

---

## API 테스트

HTTP 클라이언트의 오류 매핑, 인증 헤더, refresh 동작은 MSW에 대해 테스트한다:

```ts
it('JSON이 아닌 502 응답을 서버 오류로 변환한다', async () => {
  server.use(http.get(apiUrl('/notes'), () => new HttpResponse('Bad gateway', { status: 502 })))

  await expect(getNotes('all')).rejects.toMatchObject({ kind: 'server', status: 502 })
})
```

---

## E2E 테스트 (Playwright)

E2E 테스트는 빌드된 앱을 실제 브라우저에서 **로컬에서 실행 중인 백엔드**에 대해 실행한다. MSW를 사용하지 않고 백엔드 요청을 가로채지 않는다. 공유 환경이나 배포된 환경에 대해서는 절대 실행하지 않으므로 실제 데이터를 손상시킬 수 없다.

```
e2e/
  playwright.config.ts
  fixtures.ts          # test user creation, authenticated page fixture
  notes.spec.ts
```

- **범위: 핵심 사용자 여정만.** 로그인, 주요 생성/수정/삭제 흐름, 여러 기능이 관련된 모든 것. 엣지 케이스는 더 빠르고 정밀한 컴포넌트 테스트에 속한다.
- **머지 게이트가 아니다.** 사용자가 요청할 때나 릴리스 전에만 실행하라.
- **설정:** Playwright의 `webServer`는 앱을 빌드하고 `vite preview`를 시작하며, 그 `/api` 프록시는 로컬 백엔드로 전달한다(**react-routing** 참고). 백엔드가 실행 중이 아니면, 테스트는 타임아웃되는 대신 명확한 메시지와 함께 즉시 실패한다.
- **fixture의 인증**은 테스트마다 고유한 사용자로 실제 흐름(예: register → login)을 거친다. 그러면 쿠키는 실제 브라우저에서처럼 Playwright 브라우저 컨텍스트에 존재한다.
- **각 테스트는 fixture에서 API를 통해 자신의 데이터를 생성하며**(새 사용자, 그 사용자의 레코드), 다른 테스트나 기존 데이터에 의존하지 않는다. 그래서 테스트를 병렬로 실행할 수 있다.
- **백엔드가 프론트엔드와 병렬로 개발될 때**, 흐름은 그 엔드포인트가 로컬 백엔드에 존재하게 되면 E2E 테스트를 갖는다. 그 전까지 흐름은 spec을 따르는 MSW 핸들러를 사용한 feature 테스트로 다룬다. E2E 테스트를 추가했는데 실제 API가 그 핸들러와 다르다면, spec을 동기화하고 재생성한 뒤 핸들러를 고쳐라.
- Locator는 Testing Library처럼: `page.getByRole`, `page.getByLabel`.
- web-first 단언(`await expect(locator).toBeVisible()`)을 사용하라. `page.waitForTimeout`은 절대 쓰지 마라.
- 실패 시 trace와 스크린샷을 보관하라(`trace: 'retain-on-failure'`).
- Chromium, Firefox, WebKit, 그리고 모바일 뷰포트 하나에 대해 실행하라.

---

## 안티패턴

| 안티패턴 | 대신 할 일 |
|---|---|
| 영어로 쓴 `it` / `test` 설명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로) |
| API 모듈이나 hook에 대한 `vi.mock` | MSW 핸들러, 실제 API 함수 |
| 페이크 repository를 제공하는 Context | MSW |
| 도메인 객체를 반환하는 핸들러 | DTO fixture로 만든 DTO 형태의 JSON |
| 지어낸 필드나 오류 코드를 가진 핸들러 | spec을 따른다 |
| 전역 서버에 모든 엔드포인트의 기본 핸들러 | 테스트마다 `server.use`, `onUnhandledRequest: 'error'` |
| 첫 번째 선택으로 `getByTestId` | accessible name과 함께 `getByRole` |
| `fireEvent.click` | `await user.click` |
| `await new Promise((r) => setTimeout(r, 100))` | `findBy*`, `waitFor`, MSW `delay` |
| 테스트 간에 공유되는 QueryClient | 테스트마다 `createTestQueryClient()` |
| MSW, 목(mock) 백엔드, 또는 배포된 환경에 대한 Playwright 테스트 | 로컬 백엔드, 또는 대신 feature 테스트 |
| 엣지 케이스에 대한 E2E 테스트 | 컴포넌트 테스트 |

---

## 체크리스트: 기능 테스트하기

- [ ] 모든 구별되는 상태와 각 컨트롤이 보내는 action에 대한 Screen 테스트
- [ ] 로딩, 각 mutation, 사용자가 마주칠 수 있는 각 오류 kind, 그리고 중요한 곳에서의 중복 제출에 대한 MSW 사용 feature 테스트
- [ ] 폼에서 요청으로의 매핑이 중요한 곳에서 요청 본문 단언
- [ ] 페이지가 해당 URL에서 로드되는지(그리고 세션이 필요할 때 리다이렉트하는지) 확인하는 라우트 테스트
- [ ] 핸들러가 DTO fixture와 `apiUrl`을 사용하고 spec을 따른다
- [ ] 엔드포인트가 로컬 백엔드에 존재하게 되면 기능의 주요 여정에 대한 E2E 테스트
