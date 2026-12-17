---
name: react-screen-architecture
description: |
  React SPA를 위한 화면 수준 아키텍처 - 리렌더링 동작, 상태 배치와 co-location, 파생 상태, useEffect가 허용되는 경우와 대신 사용할 것, Suspense boundary, 목록과 key, 새로고침 후에도 유지되는 상태, 저장되지 않은 변경 사항이 있는 페이지 떠나기, 디자인의 breakpoint를 통한 반응형 레이아웃, 키보드로 접근 가능한 드래그 앤 드롭, React Compiler에 의한 자동 memoization, hover와 터치, focus와 키보드 처리, 문서 제목, 그리고 애니메이션을 다룬다. 이 스킬은 화면을 어떻게 구조화하는지에 관한 것이며, 개별 컴포넌트를 어떻게 만드는지(react-ui-components 참고)나 Root/Screen/view-model 분리가 어떻게 동작하는지(react-presentation-mvi 참고)에 관한 것이 아니다. 화면을 구조화하거나, 상태를 어디에 둘지 결정하거나, useEffect를 추가하거나, 불필요한 리렌더링을 고치거나, memoization을 추가하거나, 목록을 렌더링하거나, 레이아웃을 반응형으로 만들거나, 애니메이션을 추가할 때마다 이 스킬을 사용하라. "React Compiler", "드래그 앤 드롭", "dnd-kit", "리렌더", "성능", "useEffect", "useMemo", "useCallback", "memo", "파생 상태", "상태 끌어올리기", "Suspense", "key prop", "긴 목록", "가상화", "반응형", "브레이크포인트", "모바일 레이아웃", "matchMedia", "호버", "포커스", "키보드", "문서 제목", "저장되지 않은 변경 사항", "애니메이션", "트랜지션", "prefers-reduced-motion" 같은 문구에 트리거된다.
---

# React 화면 아키텍처

## 핵심 원칙

컴포넌트는 상태를 렌더링하고 사용자 입력을 전달한다. 로직은 reducer, view-model hook, `utils/`, API 레이어에 존재한다. Screen에는 비즈니스 규칙도, 표시를 위한 포매팅 이상의 데이터 변환도 없으며, effect는 가능한 한 적다.

---

## 리렌더링

컴포넌트는 자신의 상태가 바뀔 때, 부모가 리렌더링될 때, 또는 읽고 있는 context가 바뀔 때 리렌더링된다. 리렌더링은 저렴하다. 비싸지는 것은 큰 서브트리가 키 입력마다 또는 프레임마다 리렌더링될 때다.

- **상태는 트리에서 가능한 한 낮게 유지하라.** 한 컴포넌트가 사용하는 상태는 그 컴포넌트에 존재한다. 그것을 필요로 하는 가장 가까운 컴포넌트까지만 끌어올려라.
- **수동 memoization은 하지 않는다.** React Compiler가 컴포넌트, 값, 콜백을 자동으로 memoize한다. `useMemo`, `useCallback`, `memo`를 쓰지 마라. 유일한 예외는 React가 아닌 라이브러리가 identity로 비교하고 컴파일러가 볼 수 없는 값이다. 이유를 설명하는 짧은 주석을 추가하라.
- 컴파일러가 컴포넌트를 건너뛴다면(Rules of React를 어기는 코드에서는 bail out한다), 수동 memoization을 추가하지 말고 코드를 고쳐라.
- 프로젝트가 React Compiler를 실행하지 않는다면, 기본적으로가 아니라 측정 결과 문제가 드러난 곳에서만 memoize하라.
- **입력은 화면을 리렌더링하지 않는다.** 폼은 React Hook Form의 uncontrolled input을 사용한다(**react-presentation-mvi** 참고). controlled input은 검색창처럼 화면의 나머지 부분이 반응하는 값에만 사용한다.
- **Context는 상태 저장소가 아니다.** 자주 바뀌는 context 값은 모든 consumer를 리렌더링한다. 앱 전역 context는 변하는 UI 상태가 아니라 안정적인 객체(QueryClient, i18n)를 담는다.

---

## 파생 상태

props, state, 쿼리 데이터로부터 계산할 수 있는 값이라면, 렌더링 중에 계산하라:

```tsx
// Good
const visibleNotes = filterByQuery(notes, query)

// Bad: an extra render, and a frame where the two values disagree
const [visibleNotes, setVisibleNotes] = useState(notes)
useEffect(() => setVisibleNotes(filterByQuery(notes, query)), [notes, query])
```

여러 컴포넌트가 공유하는 서버 데이터의 파생에는 TanStack Query의 `select` 옵션을 사용하라(**react-server-state** 참고).

---

## Effect

`useEffect`는 React 외부의 무언가와 동기화하기 위한 것이다. 작성하기 전에 이 표를 확인하라:

| 하고 싶은 것 | effect 대신 사용할 것 |
|---|---|
| 데이터 fetch | TanStack Query(`useSuspenseQuery`, `useQuery`)와 라우트 loader |
| 다른 값으로부터 값 계산 | 렌더링 중에 계산한다 |
| 클릭이나 submit에 반응 | 이벤트 핸들러, 또는 `onAction` |
| mutation 후 내비게이션 | 콜백을 호출하는 mutation의 `onSuccess` |
| ID가 바뀔 때 상태 리셋 | 컴포넌트에 `key={id}` |
| 변경 사항을 부모에게 알림 | 이벤트 핸들러에서 부모의 콜백을 호출한다 |

유효한 사용: 브라우저 API 구독(`resize`, `online`/`offline`, `matchMedia`), `document.title` 설정, 무언가가 나타난 후 focus 관리, React가 아닌 라이브러리 통합.

- 모든 effect를 `core`나 기능의 `hooks/`에 있는 이름 있는 커스텀 hook(`useDocumentTitle`, `useOnlineStatus`)으로 추출하여, Screen에 날것의 effect가 없게 하라.
- 모든 구독에는 cleanup이 있다.
- 외부 store를 구독할 때는 `useEffect` + `useState`보다 `useSyncExternalStore`를 선호하라.
- `StrictMode`는 개발 환경에서 effect를 두 번 실행한다. 그 때문에 무언가가 깨진다면, effect에 cleanup이 빠진 것이다.

---

## Suspense Boundary

- 라우트가 기본 boundary다. loader와 코드 chunk가 로드되는 동안 그 `pendingComponent`가 표시된다(**react-routing** 참고).
- 독립적으로 로드되는 보조 섹션(사이드바, "관련 항목" 패널)은 `useSuspenseQuery`를 호출하는 컴포넌트를 감싸는 자체 `<Suspense fallback={...}>`를 가져서 페이지를 막지 않는다.
- 모든 컴포넌트를 각자의 `Suspense`로 감싸지 마라. 하나씩 나타났다 사라지는 여러 스피너는 하나보다 보기 나쁘다.
- Fallback은 콘텐츠 크기에 맞춘 skeleton이어서 데이터가 도착할 때 레이아웃이 튀지 않는다. 디자인의 로딩 상태를 사용하라.

---

## 목록

```tsx
{state.notes.map((note) => (
  <NoteCard key={note.id} note={note} />
))}
```

- `key`는 데이터의 안정적인 ID다. 재정렬, 필터링, 편집될 수 있는 목록에서는 배열 인덱스를 절대 쓰지 마라. 그러면 React가 잘못된 컴포넌트 상태를 재사용한다.
- 긴 목록(수백 행 이상)은 예를 들어 TanStack Virtual로 가상화한다. 짧은 목록은 가상화하지 마라. 브라우저의 페이지 내 찾기를 망가뜨리고 복잡도를 더한다.
- 더 많은 페이지를 로드하는 목록은 `useInfiniteQuery`를 사용한다(**react-server-state** 참고).

---

## 새로고침과 페이지 떠나기

모든 새로고침, 모든 새 탭, 모든 공유된 링크는 URL에서 시작한다.

- **새로고침 후에도 유지됨:** path와 search params. 필터, 정렬 순서, 선택된 탭, 열린 항목을 그곳에 넣어라.
- **새로고침 후에 유지되지 않음:** reducer 상태, 폼 입력, 페이지 내 스크롤 위치. 대부분의 상태에는 이것으로 충분하다.
- **저장되지 않은 변경 사항:** 상당한 사용자 입력이 있는 폼은 TanStack Router의 `useBlocker`를 사용하여 떠나기 전에 물어본다. 탭을 닫을 때도 포함된다. 프롬프트가 어떻게 보이는지는 디자인에서 가져온다.
- 키 입력마다 URL에 쓰는 경우(검색창)는 `navigate({ search, replace: true })`를 사용하여 각 키 입력이 history 항목이 되지 않게 한다.
- 사용자가 유지되기를 기대하는 경우(초안 등)가 아니라면 화면 상태를 보관하려고 `localStorage`를 사용하지 마라. 토큰이나 개인 데이터는 절대 그곳에 저장하지 마라(**react-security** 참고).

---

## 반응형 레이아웃

레이아웃 차이는 JavaScript가 아니라 CSS다:

```tsx
<div className="grid grid-cols-1 gap-4 tablet:grid-cols-2 desktop:grid-cols-3">
```

레이아웃은 각 대상 크기(일반적으로 휴대폰, 태블릿, 데스크톱)에 대한 디자인의 프레임에서 가져온다. 화면을 만들기 전에 모든 크기를 비교하라.

- Tailwind는 mobile-first다: 접두사 없는 클래스는 가장 작은 크기를 위한 것이고, breakpoint 접두사가 그 위에 더해진다. 디자인 시스템이 대신 큰 크기를 먼저 작성하고 `phone:` variant로 오버라이드할 수도 있다. 프로젝트마다 한 방향을 골라 그것을 유지하라.
- 테마에 한 번 정의된, 디자인에서 가져온 이름과 값을 가진 breakpoint를 사용하라. 테마 밖의 media query나 `matchMedia` 호출에 너비를 절대 쓰지 마라.
- 컴포넌트 트리 자체가 달라질 때만(예: 큰 화면의 사이드 내비게이션 대 작은 화면의 하단 바) JavaScript에서 창 크기를 읽어라(`useSyncExternalStore`를 통한 `matchMedia`). 그 hook은 `core/ui`에 둔다. 가능하다면 breakpoint 숫자를 반복하는 대신 CSS에서 레이아웃을 읽어라.
- 모든 상호작용은 터치, 마우스, 키보드로 동작한다. hover로만 도달할 수 있는 것은 없다. hover 스타일은 `hover:` variant를 사용하며, Tailwind v4는 이미 이를 hover할 수 있는 기기로 제한한다.
- **드래그 앤 드롭**은 포인터, 터치, **키보드** 지원과 함께 집기, 이동, 놓기, 취소에 대한 스크린 리더 안내를 제공하는 라이브러리를 사용한다(예: 키보드 sensor를 사용하는 dnd-kit). 키보드 사용자는 Space, 화살표 키, Escape로 항목을 이동한다. 디자인에 없다면 항목을 이동하는 다른 방법("Move to…" 메뉴 같은)을 추가하지 마라.
- breakpoint 경계(각 breakpoint의 1픽셀 아래와 정확히 그 지점)에서 레이아웃을 테스트하라.

---

## Focus, 키보드, 페이지 제목

- 시맨틱 요소(`main`, `nav`, `h1`–`h3`, `button`, `a`, `ul`)를 사용하여 추가 코드 없이 키보드와 스크린 리더 내비게이션이 동작하게 하라. 각 페이지에는 정확히 하나의 `h1`이 있다.
- 상호작용 요소는 `button`이나 `a`이며, `onClick`을 가진 `div`는 절대 아니다.
- 다이얼로그, 메뉴, popover는 `core/ui`(내부적으로 Radix)에서 오며, focus trapping, Escape, focus 복귀를 처리한다.
- 각 페이지는 공유 hook을 통해 번역된 `document.title`을 설정한다.
- 파괴적인 action이 focus된 요소를 제거한 후(행 삭제), 목록 제목처럼 적절한 곳으로 focus를 옮겨라.

---

## 애니메이션

- CSS transition이나 Tailwind의 `transition-*` 클래스로 `transform`과 `opacity`를 애니메이션하라. 이는 레이아웃이나 리렌더링 없이 compositor에서 실행된다.
- `width`, `height`, `top`, `left`를 애니메이션하지 마라.
- 매 프레임 업데이트되는 React 상태로 애니메이션을 구동하지 마라.
- 동작 줄이기 설정을 존중하라: `motion-safe:`와 `motion-reduce:` variant를 사용하라.

---

## 체크리스트: 화면 구조화하기

- [ ] 각 상태에는 하나의 소유자가 있다: Query 캐시, URL, reducer, 폼, 또는 로컬 컴포넌트
- [ ] 렌더링 중에 계산할 수 있는 상태가 없다
- [ ] 모든 `useEffect`는 React 외부의 무언가와 동기화하고, 이름 있는 커스텀 hook 안에 있으며, cleanup을 가진다
- [ ] 수동 memoization이 없다(React Compiler가 처리한다)
- [ ] 목록은 안정적인 ID를 key로 사용한다
- [ ] 공유 가능하고 새로고침과 관련된 상태는 search params에 있다
- [ ] 테마의 breakpoint variant를 통해 반응형이며, 모든 크기에서 디자인과 일치하고, 터치와 키보드로 동작한다(드래그 앤 드롭 포함)
- [ ] 하나의 `h1`, 시맨틱 요소, 번역된 페이지 제목
- [ ] 애니메이션은 `transform`/`opacity`를 사용하고 동작 줄이기 설정을 존중한다
