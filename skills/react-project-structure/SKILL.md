---
name: react-project-structure
description: |
  Vite와 TypeScript로 만든 클라이언트 사이드 React SPA(api/components/hooks를 가진 feature 폴더, 공유 core, 연결 레이어인 src/app)를 위한 폴더 레이아웃, 의존성 규칙, lint로 강제하는 import 경계, 파일 명명, 코드 스타일, npm 의존성 처리를 다룬다. 새 기능을 만들거나, 파일이 어디에 속하는지 결정하거나, core에 공유 모듈을 추가하거나, 앱 전역 provider를 연결하거나, npm 패키지를 추가 또는 업데이트하거나, lint 경계를 변경하거나, 프로젝트 수준의 아키텍처 결정을 내릴 때마다 이 스킬을 사용하라. "feature 추가해 줘", "X는 어디에 둬야 해", "프로젝트 구조", "폴더 구조", "어떻게 구조화해야 해", "공유 코드", "core", "import 경계", "no-restricted-imports", "ESLint", "의존성 추가해 줘", "npm install", "경로 별칭", "프로바이더", "배럴 파일" 같은 문구에 트리거된다.
---

# React 프로젝트 구조

## 이 스킬들이 가정하는 스택

| 영역 | 선택 |
|---|---|
| 앱 유형 | 클라이언트 사이드 SPA. SSR도, React Server Components도 없음 |
| 빌드 | Vite, strict 모드의 TypeScript, npm |
| UI | React Compiler를 사용하는 React 19 |
| 라우팅 | TanStack Router, 파일 기반 |
| 서버 상태 | TanStack Query v5 |
| API 계약 | OpenAPI spec에서 생성된 Zod 스키마와 TS 타입 |
| 폼 | React Hook Form + Zod |
| 스타일링 | 디자인 토큰을 사용하는 Tailwind CSS v4, Radix primitive 기반의 shadcn/ui |
| i18n | react-i18next |
| Lint / format | ESLint, Prettier |
| 테스트 | Vitest, React Testing Library, user-event, MSW, Playwright |

프로젝트가 이 중 한 자리에 다른 도구를 사용한다면, 규칙은 유지하고 코드를 맞춰라. 프로젝트 자체의 지침(`AGENTS.md`, `CLAUDE.md` 또는 비슷한 것)이 이 스킬들보다 우선한다. 충돌을 마주치면 언급하라.

---

## 핵심 철학

- **기능 우선.** 코드는 그것을 사용하는 기능 안에 존재한다. 두 번째 기능이 필요로 할 때만 `core`로 옮긴다.
- **기능은 서로를 절대 import하지 않는다.** 공유 모델, 컴포넌트, 헬퍼는 `core`로 간다. 기능 간 내비게이션은 import가 아니라 라우트에 대한 타입이 지정된 링크를 사용한다(**react-routing** 참고).
- **`src/app`은 모든 기능을 아는 유일한 곳이다.** 라우터, 라우트 파일, 앱 전역 provider, 앱 셸을 담는다.
- **경계는 리뷰가 아니라 linter가 강제한다.** lint 규칙이 될 수 있는 모든 규칙은 lint 규칙으로 만들고, 테스트로 lint 규칙이 여전히 해당 케이스를 잡아낸다는 것을 증명한다.

---

## 폴더 레이아웃

```
api/
  openapi.json          # committed copy of the backend's OpenAPI spec (see react-data-layer)
src/
  main.tsx              # entry point: imports global CSS, i18n init, renders <App />
  index.css             # Tailwind entry + theme import
  testSetup.ts          # Vitest setup (jest-dom matchers, MSW server, cleanup)
  app/
    App.tsx             # app-wide providers + RouterProvider
    router.ts           # createRouter, router context, Register augmentation
    routes/             # TanStack Router file routes (thin, see react-routing)
    routeTree.gen.ts    # generated, committed, excluded from lint and Prettier
  core/
    api/                # HTTP client, DataError, QueryClient factory, shared API code
      generated/        # Zod schemas and DTO types generated from the spec, excluded from lint and Prettier
    auth/               # session state, token handling, auth guard helpers
    ui/                 # design system: components, Icon, icons/, theme tokens
    i18n/               # i18next setup, shared translations, test helper
    utils/              # small pure helpers used by several features
  features/<feature>/
    api/                # API functions, mappers, query and mutation definitions
    components/         # Root + Screen components and feature components
    hooks/              # view-model hooks, reducers, other feature hooks
    utils/              # pure feature logic (validation, sorting, calculations)
    types.ts            # the feature's domain types
```

기능은 필요한 폴더만 만든다. 타입이 하나인 기능은 `types.ts`를 유지한다. 타입이 많은 기능은 `types/` 폴더를 사용해도 된다.

`core`에 새 폴더는 실질적인 내용(여러 파일, 자체 API)이 있는 독립된 관심사에 대해서만 만들어라. 헬퍼 하나는 기존 `core` 폴더에 넣는다.

### 기능 내부의 의존성 방향

```
components  ->  hooks  ->  api  ->  types
     \___________\__________\____->  utils
```

- `types.ts`는 기능의 다른 폴더에서 아무것도 import하지 않는다.
- `api/`는 `components/`나 `hooks/`에서 절대 import하지 않는다.
- 컴포넌트는 view-model hook이 필요 없을 때 `api/`에서 query options를 직접 import해도 된다.
- `@/core/api/generated`에서는 `api/`만 import한다. 컴포넌트, hook, `types.ts`는 도메인 타입으로 작업한다.

이 방향은 관례이며, 리뷰에서 확인한다. 아래의 기능 간 규칙과 core 규칙은 lint 오류다.

---

## 의존성 규칙

| 출발지 | import할 수 있는 것 |
|---|---|
| `src/app` | 모든 것 |
| `src/features/<x>` | 자신의 파일(상대 import), `@/core/**`, `core/ui`가 감싸는 것을 제외한 npm 패키지 |
| `src/core` | 다른 `@/core/**` 폴더, npm 패키지 |

- **기능 안에서 `@/features/...` import는 없다.** 기능 안에서 import는 상대 경로다(`../api/notesApi`). 그러면 "다른 기능을 import하지 마라"가 "기능 안에서 `@/features`를 절대 쓰지 마라"로 바뀌어, 기능별 설정이 필요 없다.
- **`src/app` 밖에서 `@/app/...` import는 없다.**
- **기능은 `@/core/ui`가 감싸는 라이브러리(Radix) 대신 `@/core/ui`를 사용한다.** **react-ui-components**를 참고하라.

### ESLint로 강제하기

ESLint flat config는 폴더 범위의 설정 블록에서 `no-restricted-imports`를 사용한다:

```js
{
  files: ['src/core/**'],
  rules: {
    'no-restricted-imports': ['error', { patterns: [
      { group: ['@/app', '@/app/**', '@/features', '@/features/**'], message: 'core must not import from app or features.' },
      { regex: '^(\\.\\./)+(app|features)(/|$)', message: 'core must not import from app or features.' },
    ] }],
  },
},
{
  files: ['src/features/**'],
  rules: {
    'no-restricted-imports': ['error', { patterns: [
      { group: ['@/app', '@/app/**', '@/features', '@/features/**'], message: 'Features must not import from app or other features. Use relative imports inside a feature.' },
      { regex: '^(\\.\\./)+app(/|$)', message: 'Features must not import from app.' },
      { group: ['@radix-ui/*', 'radix-ui', 'radix-ui/*'], message: 'Use the components from @/core/ui instead.' },
    ] }],
  },
},
```

- ESLint flat config에서 같은 규칙을 설정하는 뒤쪽 블록은 일치하는 파일에 대해 옵션을 병합하지 않고 **대체**한다. 하위 폴더를 위한 블록은 상위 폴더의 모든 패턴을 반복해야 한다.
- 다른 기능으로 올라가는 상대 import(`../../other/api/x`)는 잡히지 않는다. 리뷰에서 잡는다.

### lint 규칙 테스트하기

lint 설정은 아키텍처를 강제하는 유일한 수단이므로, ArchUnit 테스트처럼 테스트를 둔다. `src/app`의 테스트 파일은:

1. 프로젝트의 설정으로 ESLint Node API의 `ESLint` 인스턴스를 생성한다.
2. 가상의 `src/...` 경로에서 `lintText(source, { filePath })`로 작은 메모리 내 fixture를 lint한다. 금지된 import마다 하나, 허용된 import마다 하나씩이다. 파일은 작성하지 않는다.
3. 각 금지 fixture가 예상된 규칙을 오류로 보고하고, 각 허용 fixture가 테스트 대상 규칙을 하나도 보고하지 않는지 단언한다.

경계 규칙을 추가하거나 변경할 때는 그에 대한 금지 fixture와 허용 fixture를 추가하라.

---

## `src/app`에서의 연결

DI 컨테이너는 없다. 기능 코드는 API 함수와 query options를 직접 import하고, 테스트는 MSW로 HTTP를 가로챈다(**react-integration-testing** 참고). React Context는 진정으로 앱 전역인 객체에만 사용한다:

```tsx
// src/app/App.tsx
export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  )
}
```

- `App.tsx`는 provider가 추가되는 유일한 곳이다.
- 라우트 loader가 필요로 하는 객체(`queryClient`)는 라우터가 생성되는 곳에서 설정되는 라우터 context에 들어간다(**react-routing** 참고).
- 테스트를 위해 구현을 교체하려고 Context를 추가하지 마라. 대신 MSW로 네트워크를 페이크로 대체하라.

---

## 파일 명명과 코드 스타일

| 대상 | 규칙 | 예시 |
|---|---|---|
| 컴포넌트 파일 | PascalCase, 주 컴포넌트의 이름을 딴다 | `NoteListScreen.tsx`, `NoteCard.tsx` |
| Hook 파일 | `useXxx.ts` | `useNoteListViewModel.ts` |
| 기타 모듈 | camelCase | `notesApi.ts`, `noteMapper.ts`, `notesQueries.ts` |
| 테스트 | 파일 옆, `.test.ts(x)` | `noteMapper.test.ts` |
| 라우트 파일 | TanStack Router 파일 명명 | `routes/notes/$noteId.tsx` |

- **named export만 사용한다.** default export는 도구가 요구하는 곳(설정 파일)에만 사용한다. `import/no-default-export` 같은 lint 규칙으로 강제하라.
- **`interface`가 아니라 `type`.** `@typescript-eslint/consistent-type-definitions`로 강제한다. module augmentation(`declare module`)은 `interface`가 필요한 유일한 곳이다. 그 줄에 대해서는 이유를 설명하는 짧은 주석과 함께 규칙을 비활성화하라.
- **`any` 금지.** `unknown`을 사용하고 타입을 좁혀라. `@typescript-eslint/no-explicit-any`로 강제한다.
- **TypeScript `enum` 금지.** string literal union을 사용하라. `erasableSyntaxOnly`가 `enum`을 컴파일 오류로 만든다.
- **함수 컴포넌트만 사용한다.**
- **barrel 파일 금지**(폴더를 re-export하는 `index.ts`). 필요한 파일을 import하라. barrel은 순환 import를 숨기고 dev 서버의 hot reload를 느리게 한다. 아이콘은 각각 하나의 파일이며, index에서 re-export하지 않는다. 프로젝트가 원한다면 `core/ui`의 단일 공개 진입점이 유일하게 허용되는 예외다.
- **경로 alias `@/`는 `src/`에 매핑된다.** 현재 기능 밖의 모든 것에 사용하라. 기능 안에서는 상대 import를 사용하라.
- 포매팅은 Prettier가 결정한다. 손으로 포맷하지 마라.

### tsconfig 기준선

`strict`, `noUncheckedIndexedAccess`, `noUnusedLocals`, `noUnusedParameters`, `erasableSyntaxOnly`, `verbatimModuleSyntax`, `noFallthroughCasesInSwitch`. 테스트 파일은 앱 tsconfig에서 제외되며, Node 타입을 추가하는 별도의 테스트 tsconfig로 타입 검사한다.

---

## npm 의존성

- 패키지는 미리 추가하지 말고, 처음으로 필요로 하는 변경에서 추가하라.
- 프로젝트가 합의하지 않은 패키지를 추가하기 전에 물어보라.
- `npm install <pkg>`를 사용하라(도구와 테스트 라이브러리에는 `-D`). `package-lock.json`을 커밋하라.
- 새 패키지를 추가하기 전에 설치된 React, Vite, TypeScript의 메이저 버전을 지원하는지 확인하라.
- 패키지보다 플랫폼을 선호하라: axios 대신 `fetch`, 날짜 포매팅 라이브러리 대신 `Intl`, `uuid` 대신 `crypto.randomUUID()`.
- 여러 병렬 변경이 새 패키지를 필요로 할 때는, 하나의 이른 변경에서 모두 추가하라. `package.json`은 충돌할 가능성이 가장 높은 파일이다.

---

## 체크리스트: 새 기능 추가하기

- [ ] 필요한 폴더만 가진 `src/features/<feature>/`를 만든다
- [ ] 도메인 타입은 `types.ts`에, API 함수와 매퍼는 생성된 DTO 스키마를 사용하여 `api/`에 둔다(**react-data-layer** 참고)
- [ ] Query key, query options, mutation은 `api/<feature>Queries.ts`에 둔다(**react-server-state** 참고)
- [ ] Root + Screen 컴포넌트는 `components/`에, view-model hook은 `hooks/`에 둔다(**react-presentation-mvi** 참고)
- [ ] 기능의 Root를 렌더링하는 라우트 파일은 `src/app/routes/`에 둔다(**react-routing** 참고)
- [ ] 기능의 번역 네임스페이스(**react-ui-components** 참고)
- [ ] 두 번째 기능이 필요로 하는 코드는 기능 간에 import하지 않고 `core`로 옮긴다
