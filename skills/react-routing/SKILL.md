---
name: react-routing
description: |
  TanStack Router(파일 기반 라우트, Vite 플러그인, 자동 코드 분할)를 사용한 React SPA의 타입 안전 라우팅 - src/app/routes의 얇은 라우트 파일, path params, Zod로 검증한 search params, TanStack Query 데이터를 prefetch하는 loader, 기능 간 타입이 지정된 <Link> 내비게이션, 콜백을 통한 비동기 결과 이후의 내비게이션, pending/error/not-found 컴포넌트, 라우터 context, beforeLoad를 사용한 인증 guard, 라우트 테스트, 그리고 API 프록시와 SPA fallback을 갖춘 same-origin 호스팅을 다룬다. 페이지나 라우트를 추가하거나, 페이지 간에 링크하거나, path 또는 search params를 읽거나, 페이지의 데이터를 prefetch하거나, 라우트를 보호하거나, not-found나 라우트 오류를 처리하거나, 라우터를 설정하거나, dev 프록시와 호스팅을 설정할 때마다 이 스킬을 사용하라. "프록시", "호스팅", "SPA 폴백", "라우트 추가해 줘", "페이지 추가해 줘", "새 화면", "링크 연결", "이동", "useNavigate", "Link", "경로 파라미터", "검색 파라미터", "쿼리 문자열", "validateSearch", "로더", "beforeLoad", "리다이렉트", "보호된 라우트", "인증 가드", "찾을 수 없음", "404 페이지", "errorComponent", "pendingComponent", "라우터 컨텍스트", "createFileRoute", "라우트 트리" 같은 문구에 트리거된다.
---

# React 라우팅 (TanStack Router)

## 원칙

- **URL은 "나는 어디에 있는가"에 대한 단일 진실 공급원이다.** 사용자가 북마크하거나, 공유하거나, 새로고침할 수 있어야 하는 모든 것(페이지, 선택된 항목, 필터, 활성 탭)은 path나 search params에 있다.
- **라우트 파일은 얇다.** params, search 검증, loader, guard를 선언한 다음 기능의 Root 컴포넌트 하나를 렌더링한다. 그 이상의 UI도 로직도 없다.
- **링크는 진짜 링크다.** 사용자가 어딘가로 가기 위해 클릭하는 모든 것은 `<Link>`이므로, 가운데 클릭, "새 탭에서 열기", "링크 복사"를 지원하는 `<a href>`를 렌더링한다. `navigate()`는 비동기 결과에 뒤따르는 내비게이션을 위한 것이다.
- **라우트는 타입이 지정된다.** 존재하지 않는 경로나 params가 누락된 링크는 타입 오류다.

---

## 설정

Vite 플러그인이 `src/app/routes/`에서 라우트 트리를 생성한다:

```ts
// vite.config.ts
plugins: [
  // Must run before the React plugin so it can split route files first.
  tanstackRouter({
    target: 'react',
    routesDirectory: './src/app/routes',
    generatedRouteTree: './src/app/routeTree.gen.ts',
    autoCodeSplitting: true,
  }),
  react(),
]
```

`routeTree.gen.ts`는 커밋되며 ESLint와 Prettier에서 제외된다. dev 서버와 `vite build`가 이를 재생성한다.

```ts
// src/app/router.ts
export type RouterContext = {
  queryClient: QueryClient
}

/** Creates the app router. Tests pass a memory history and a fresh QueryClient. */
export function createAppRouter(queryClient: QueryClient, history?: RouterHistory) {
  return createRouter({
    routeTree,
    history,
    context: { queryClient },
    defaultPreload: 'intent',
    // TanStack Query decides freshness, so the router must not cache loader results itself.
    defaultPreloadStaleTime: 0,
    defaultPendingComponent: PagePending,
    defaultErrorComponent: PageError,
  })
}

export const router = createAppRouter(queryClient)

declare module '@tanstack/react-router' {
  // Module augmentation only works with an interface.
  // eslint-disable-next-line @typescript-eslint/consistent-type-definitions
  interface Register {
    router: typeof router
  }
}
```

```tsx
// src/app/routes/__root.tsx
export const Route = createRootRouteWithContext<RouterContext>()({
  component: Outlet,
  notFoundComponent: NotFoundPage,
})
```

- `defaultPreload: 'intent'`는 사용자가 링크에 hover하거나 focus할 때 loader를 시작한다.
- `Register` augmentation은 앱의 모든 `<Link>`, `useNavigate`, `redirect`를 라우트 트리에 대해 타입 검사하게 만든다. `src/app`을 절대 import하지 않는 기능 코드도 포함된다.

---

## 라우트 파일

```tsx
// src/app/routes/notes/$noteId.tsx
export const Route = createFileRoute('/notes/$noteId')({
  loader: ({ context, params }) =>
    context.queryClient.ensureQueryData(noteQueryOptions(params.noteId)),
  component: NoteDetailRoute,
})

function NoteDetailRoute() {
  const { noteId } = Route.useParams()
  const navigate = useNavigate()
  return (
    <NoteDetailRoot
      noteId={noteId}
      onNoteDeleted={() => navigate({ to: '/notes' })}
    />
  )
}
```

- 라우트 파일은 params와 search를 읽는 유일한 파일이다. 기능의 Root는 이를 일반 props로 받으므로, Root를 라우터 없이 테스트할 수 있다.
- 파일 라우트에는 `export const Route`가 필요하다. 컴포넌트는 같은 파일 안의 export하지 않는 로컬 함수다. 자동 코드 분할이 이를 별도 chunk로 옮긴다.
- 어떤 기능에도 속하지 않는 페이지(not-found, 임시 시작 페이지)는 `src/app`에 존재한다.

### Path params

Path params는 문자열이다. ID는 그대로 전달하라. param에 형식(숫자, slug)이 있다면, 라우트에서 `params: { parse, stringify }`로 파싱하고 잘못된 값에는 `notFound()`를 throw하여, 기능이 잘못된 형식의 ID를 절대 보지 않게 하라.

### Search params

Search params는 Zod 스키마로 검증하라. TanStack Router는 Zod 스키마를 직접 받아들인다:

```tsx
// src/app/routes/notes/index.tsx
const noteListSearchSchema = z.object({
  filter: z.enum(['all', 'archived']).catch('all'),
  query: z.string().catch(''),
})

export const Route = createFileRoute('/notes/')({
  validateSearch: noteListSearchSchema,
  loaderDeps: ({ search }) => ({ filter: search.filter }),
  loader: ({ context, deps }) =>
    context.queryClient.ensureQueryData(noteListQueryOptions(deps.filter)),
  component: NoteListRoute,
})

function NoteListRoute() {
  const search = Route.useSearch()
  const navigate = useNavigate({ from: Route.fullPath })
  return (
    <NoteListRoot
      filter={search.filter}
      query={search.query}
      onSearchChange={(next) => navigate({ search: (prev) => ({ ...prev, ...next }) })}
    />
  )
}
```

- 모든 필드에 `.catch(default)`를 붙여, 손으로 수정했거나 오래된 URL이 오류 페이지를 보여주는 대신 기본값으로 대체되게 하라.
- `loaderDeps`는 loader가 사용하는 search 필드를 정확히 나열한다. 이것이 없으면 해당 필드가 바뀔 때 loader가 다시 실행되지 않는다.
- 새로고침 후에도 유지되어야 하는 것은 search params에 들어간다(**react-screen-architecture** 참고).

---

## Loader

Loader는 TanStack Query 캐시에 **prefetch**만 한다. 컴포넌트는 같은 query options로 `useSuspenseQuery`를 사용해 같은 데이터를 읽는다(**react-server-state** 참고).

```ts
loader: ({ context, params }) =>
  context.queryClient.ensureQueryData(noteQueryOptions(params.noteId)),
```

- 요청은 컴포넌트가 렌더링된 후가 아니라 내비게이션이 시작되자마자, 라우트의 코드 chunk 로딩과 병렬로 시작된다.
- Query options는 기능의 `api/<feature>Queries.ts`에서 온다. `src/app`은 기능을 import해도 되므로, 이렇게 하면 라우트 파일이 얇게 유지된다.
- 페이지가 유용한 무언가를 보여주기 전에 필요한 것만 prefetch하라. 보조 데이터(사이드바 개수, "관련" 목록)는 해당 컴포넌트가 fetch한다.
- 컴포넌트가 `Route.useLoaderData()`로 읽도록 loader에서 데이터를 반환하지 마라. Query 캐시가 서버 데이터의 단일 출처다.
- throw하는 loader(API의 `DataError`)는 라우트의 `errorComponent`를 렌더링한다. 없는 리소스는 `throw notFound()`해야 한다(**react-error-handling** 참고).

---

## 내비게이션

### 링크

```tsx
<Link to="/notes/$noteId" params={{ noteId: note.id }}>
  {note.title}
</Link>
```

- 사용자가 시작하는 모든 내비게이션에는 `@tanstack/react-router`의 `<Link>`를 사용하라. 기능 코드에서도, 다른 기능의 페이지로 가는 경우에도 마찬가지다. 경로는 라우트 트리에 대해 검사되며, 어떤 기능 코드도 import되지 않는다.
- 내비게이션하는 클릭 가능한 카드나 목록 행은 `onClick`을 가진 `div`나 `button`이 아니라 콘텐츠를 감싼 `<Link>`다.
- 필터링된 뷰로 링크하려면 `<Link>`에 `search`를 사용하라: `<Link to="/notes" search={{ filter: 'archived' }}>`.

### 비동기 결과 이후의 내비게이션

내비게이션이 action의 결과에 달려 있을 때(노트가 생성된 후, 로그인한 후), 기능은 어디로 갈지 결정하지 않는다. 라우트 파일이 Root에 콜백을 전달하고, Root가 그것을 view-model hook에 전달하며, hook은 성공 시 이를 호출한다:

```tsx
// route file
<NoteEditorRoot onSaved={(noteId) => navigate({ to: '/notes/$noteId', params: { noteId } })} />
```

이렇게 하면 기능을 다른 흐름에서도 재사용할 수 있고, view-model을 라우터 없이 테스트할 수 있다.

---

## Pending, Error, Not-Found 상태

| 상황 | 처리 주체 |
|---|---|
| Loader가 아직 실행 중 (pending 지연 이후) | 라우트 `pendingComponent`, 또는 라우터의 `defaultPendingComponent` |
| Loader나 컴포넌트가 throw함 | 라우트 `errorComponent`, 또는 `defaultErrorComponent` |
| URL이 어떤 라우트와도 일치하지 않음 | 루트 라우트의 `notFoundComponent` |
| 라우트는 일치하지만 리소스가 존재하지 않음 | loader에서 `throw notFound()`, `notFoundComponent`가 렌더링 |

- 기본 컴포넌트는 `src/app`에 존재하며 번역된 텍스트를 사용한다.
- `errorComponent`는 `reset`을 받는다. `router.invalidate()`를 호출하는 재시도를 제공하라(**react-error-handling** 참고).
- Not-found는 사용자가 입력한 URL을 유지한다. `/404` 라우트로 리다이렉트하지 마라.
- 디자인에 not-found나 오류 페이지가 아직 없다면, 만들기 전에 물어보라.

---

## 보호된 라우트

인증이 필요한 페이지를 pathless 레이아웃 라우트 아래에 그룹으로 묶어라:

```
src/app/routes/
  login.tsx
  _authenticated.tsx          # guard
  _authenticated/
    notes/index.tsx           # -> /notes
    notes/$noteId.tsx         # -> /notes/$noteId
```

```tsx
// src/app/routes/_authenticated.tsx
export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ location }) => {
    if (!(await ensureSession())) {
      throw redirect({ to: '/login', search: { redirect: location.href } })
    }
  },
})
```

- `ensureSession()`은 `core/auth`에서 온다. 예를 들어 refresh 엔드포인트와 httpOnly refresh 쿠키를 통해 세션을 복원한다(**react-security** 참고).
- guard는 보안이 아니라 UX 기능이다. 백엔드는 모든 인가되지 않은 요청을 스스로 거부해야 한다.
- 로그인 후에는, `redirect` search param이 앱 내부의 경로인지 확인한 후에만 그곳으로 내비게이션하라(**react-security** 참고).

---

## 테스트

라우트 테스트는 memory history와 새 QueryClient, 그리고 HTTP용 MSW를 사용하여 특정 URL에서 라우터 전체를 렌더링한다:

```ts
// src/app/renderAppAt.tsx
/** Renders the whole app router starting at [path]. */
export function renderAppAt(path: string) {
  const queryClient = createTestQueryClient()
  const router = createAppRouter(queryClient, createMemoryHistory({ initialEntries: [path] }))
  return { router, queryClient, ...renderWithProviders(<RouterProvider router={router} />, { queryClient }) }
}
```

- 라우트 로딩은 비동기이므로 `findBy*` 쿼리를 사용하라.
- `router.state.location.pathname`과 `router.state.location.search`로 URL을 단언하라.
- MSW와 쿼리 관례는 **react-integration-testing**을 참고하라.

---

## 호스팅

권장 설정: SPA와 API가 **하나의 origin**을 공유한다. CORS가 없고, refresh 쿠키가 `SameSite=Strict`로 동작한다(**react-security** 참고).

| 환경 | `/api/**` | 그 외 모든 경로 |
|---|---|---|
| Production | 호스트가 백엔드로 프록시한다 | `index.html` (SPA fallback), 정적 asset |
| `vite` dev 서버 / `vite preview` | Vite의 `server.proxy` / `preview.proxy`가 백엔드로 전달한다 | Vite가 SPA fallback과 함께 앱을 제공한다 |

```ts
// vite.config.ts
export default defineConfig(({ mode }) => {
  // No VITE_ prefix, so the target never ends up in the client bundle.
  const env = loadEnv(mode, process.cwd(), '')
  const apiProxy = { '/api': { target: env.API_PROXY_TARGET ?? 'http://localhost:8080', changeOrigin: false } }
  return {
    server: { proxy: apiProxy },
    preview: { proxy: apiProxy },
    // ...
  }
})
```

- `/api/**`가 아닌 모든 경로는 `index.html`을 제공해야 한다. 그렇지 않으면 딥 링크를 새로고침할 때 서버가 404를 반환한다.
- 앱의 어떤 라우트도 `/api`로 시작해서는 안 된다.
- Production 호스트는 보안 헤더도 설정한다(**react-security** 참고).
- API가 다른 origin에 있어야 한다면, 그것은 결과(CORS, 쿠키 `SameSite`, CSRF)가 따르는 결정이다. 우회하지 말고 문제를 제기하라.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 라우트 파일 | 경로 세그먼트를 파일과 폴더로, params에는 `$param` | `routes/notes/$noteId.tsx` |
| Pathless 레이아웃 | `_name.tsx` + `_name/` 폴더 | `_authenticated.tsx` |
| 로컬 라우트 컴포넌트 | `<Page>Route` | `NoteDetailRoute` |
| Search 스키마 | 라우트 파일 안의 `<page>SearchSchema` | `noteListSearchSchema` |
| 내비게이션 콜백 prop | `on<Result>` | `onSaved`, `onNoteDeleted` |

---

## 체크리스트: 페이지 추가하기

- [ ] 라우트 파일이 `src/app/routes/` 아래에 있고, 페이지에 세션이 필요하면 `_authenticated/` 안에 있다
- [ ] Search params를 `.catch()` 기본값이 있는 Zod 스키마로 검증한다
- [ ] Loader가 `ensureQueryData`와 기능의 query options로 페이지의 주요 쿼리를 prefetch하며, search에 의존하는 쿼리에는 `loaderDeps`를 사용한다
- [ ] 라우트 컴포넌트가 params와 search를 읽고 기능의 Root를 일반 props로 렌더링한다
- [ ] 페이지로의 링크는 타입이 지정된 `to`와 `params`를 가진 `<Link>`를 사용한다
- [ ] 비동기 결과 이후의 내비게이션은 라우트 파일에서 온 콜백을 거친다
- [ ] `renderAppAt`을 사용하는 라우트 테스트가 페이지가 해당 URL에서 로드되는지 다룬다
