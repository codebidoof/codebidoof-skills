---
name: react-server-state
description: |
  TanStack Query v5를 사용하는 React SPA의 서버 상태 - QueryClient와 그 기본값(staleTime, 일시적 오류에만 재시도, 백그라운드 오류 토스트), query key 팩토리를 갖춘 기능(feature)별 queries 파일 하나, 라우트 loader와 컴포넌트가 공유하는 queryOptions, useSuspenseQuery 대 useQuery, 파생 데이터를 위한 select, 필터가 바뀌는 동안 이전 데이터 유지, mutation 훅, invalidation 대 setQueryData, 롤백을 갖춘 낙관적 업데이트, infinite query, 여러 기능이 공유하는 데이터, 로그아웃 시 캐시 지우기, 테스트용 QueryClient를 다룬다. 서버 데이터를 가져오거나 캐싱할 때, query나 mutation을 작성할 때, query key를 고를 때, 캐시된 데이터를 무효화하거나 업데이트할 때, 페이지네이션이나 무한 스크롤을 추가할 때, prefetch할 때, TanStack Query를 설정할 때마다 이 스킬을 사용하라. "TanStack Query", "React Query", "useQuery", "useSuspenseQuery", "useMutation", "queryOptions", "쿼리 키", "무효화", "invalidateQueries", "setQueryData", "낙관적 업데이트", "다시 가져오기", "staleTime", "캐시", "프리페치", "ensureQueryData", "무한 스크롤", "페이지네이션", "useInfiniteQuery", "QueryClient", "서버 상태" 같은 문구에서 트리거하라.
---

# React 서버 상태 (TanStack Query)

## 원칙

- **서버 데이터는 Query 캐시에만 존재한다.** 이를 `useState`, reducer, context에 절대 복사하지 마라. 대신 렌더링 중에 그로부터 파생하라(**react-screen-architecture** 참고).
- **기능마다 한 곳에서 query를 정의한다.** `api/<feature>Queries.ts`가 key 팩토리, 모든 `queryOptions`, 모든 mutation 훅을 담는다. 라우트 loader와 컴포넌트가 같은 정의를 사용하므로, key를 두 번 타이핑하는 일이 없다.
- **mutation은 캐시를 명시적으로 업데이트한다.** 모든 mutation은 자신이 어떤 캐시된 데이터를 바꾸는지를, 그것을 무효화하거나 새 값을 써넣는 방식으로 명시한다.
- **`useEffect`에서 fetch하지 마라.**

---

## QueryClient (`core/api`)

```ts
// src/core/api/queryClient.ts
const retryableKinds: ReadonlySet<DataErrorKind> = new Set(['network', 'timeout', 'server', 'tooManyRequests'])

export function createQueryClient() {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        // Data is already on screen, so the page doesn't show an error. Tell the user the refresh failed.
        if (query.state.data !== undefined) showBackgroundErrorToast(error)
      },
    }),
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        retry: (failureCount, error) =>
          failureCount < 2 && isDataError(error) && retryableKinds.has(error.kind),
      },
      mutations: {
        retry: false,
      },
    },
  })
}

export const queryClient = createQueryClient()
```

- **`staleTime`**은 데이터가 얼마나 오래 신선한 것으로 간주되는지에 대한 프로젝트 기본값이다. 라이브러리 기본값인 `0`은 마운트할 때마다 refetch한다. 데이터가 훨씬 더 자주 또는 훨씬 덜 자주 바뀌면 query별로 재정의하라.
- **일시적 오류만 재시도하라.** `404`나 `403`을 재시도하면 오류 페이지만 늦어질 뿐이다.
- **mutation은 재시도하지 않는다.** 재시도된 `POST`는 무언가를 두 번 만들 수 있다.
- `refetchOnWindowFocus`는 켜진 상태(기본값)로 둔다. 탭으로 다시 돌아오는 사용자는 신선한 데이터를 받는다.
- 앱은 QueryClient 하나를 만든다. 테스트는 테스트마다 새로 하나를 만든다([테스트](#테스트) 참고).

---

## Queries 파일

```ts
// src/features/notes/api/notesQueries.ts
export const notesKeys = {
  all: ['notes'] as const,
  lists: () => [...notesKeys.all, 'list'] as const,
  list: (filter: NoteFilter) => [...notesKeys.lists(), filter] as const,
  details: () => [...notesKeys.all, 'detail'] as const,
  detail: (noteId: string) => [...notesKeys.details(), noteId] as const,
}

export function noteListQueryOptions(filter: NoteFilter) {
  return queryOptions({
    queryKey: notesKeys.list(filter),
    queryFn: ({ signal }) => getNotes(filter, signal),
  })
}

export function noteQueryOptions(noteId: string) {
  return queryOptions({
    queryKey: notesKeys.detail(noteId),
    queryFn: ({ signal }) => getNote(noteId, signal),
  })
}
```

- **key는 계층적이며** 기능 이름으로 시작한다. `notesKeys.lists()`를 무효화하면 모든 목록이, `notesKeys.all`을 무효화하면 그 기능의 모든 것이 대상이 된다.
- **key는 `queryFn`이 사용하는 모든 변수를 포함한다.** key에 없는 필터는 다른 필터의 캐시된 결과를 반환한다.
- **key는 단순 값을 담는다**(문자열, 숫자, 일반 객체). `Date` 객체나 클래스 인스턴스는 넣지 마라.
- **`queryOptions`**는 `queryKey`, `queryFn`, 데이터 타입이 함께 다니게 한다. 그러면 `getQueryData(noteQueryOptions(id).queryKey)`가 타입을 갖게 된다.
- **`signal`을 API 함수로 전달하라.** 그래야 다른 곳으로 이동할 때 요청이 취소된다.

---

## 데이터 읽기

| 상황 | 사용 |
|---|---|
| 라우트 loader가 prefetch한 페이지의 주 데이터 | `useSuspenseQuery(options)`, 여기서 `data`는 항상 정의되어 있다 |
| 페이지의 한 섹션에 있는 부차적 데이터 | 자체 `<Suspense>` 안의 `useSuspenseQuery`, 또는 인라인 로딩과 오류를 갖춘 `useQuery` |
| 사용자 입력에 의존하며 suspend되면 안 되는 query(입력하는 대로 검색, 제자리에서 바뀌는 필터) | `placeholderData: keepPreviousData`를 쓴 `useQuery` |
| 무언가를 기다려야 하는 query | `enabled`를 쓴 `useQuery` |

```ts
const { data: notes } = useSuspenseQuery(noteListQueryOptions(filter))

const { data: archivedCount } = useQuery({
  ...noteListQueryOptions('archived'),
  select: (notes) => notes.length,
})
```

- **`select`**는 캐시를 바꾸지 않고 컴포넌트별로 데이터를 파생한다. 컴포넌트는 선택된 값이 바뀔 때만 다시 렌더링된다.
- 컴포넌트에서 API 함수를 직접 호출하지 마라. API 함수는 `queryFn`과 `mutationFn`에서만 호출된다.
- 라우트 loader에서 `queryClient.ensureQueryData(options)`로 prefetch하라(**react-routing** 참고). 사용자가 다음에 필요로 할 가능성이 높은 데이터는 hover나 focus 시 `queryClient.prefetchQuery(options)`를 사용하라.

---

## Mutation

mutation 훅은 같은 queries 파일에 둔다:

```ts
export function useCreateNoteMutation() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: createNote,
    onSuccess: (note) => {
      queryClient.setQueryData(noteQueryOptions(note.id).queryKey, note)
      return queryClient.invalidateQueries({ queryKey: notesKeys.lists() })
    },
  })
}

export function useDeleteNoteMutation() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: deleteNote,
    onSuccess: (_result, noteId) => {
      queryClient.removeQueries({ queryKey: notesKeys.detail(noteId) })
      return queryClient.invalidateQueries({ queryKey: notesKeys.lists() })
    },
  })
}
```

- **기본적으로 무효화하라.** 서버가 클라이언트가 아는 것보다 더 많은 것(정렬 순서, 카운터, 타임스탬프)을 바꾸더라도 무효화는 올바르다.
- 응답에 새 엔티티가 담겨 있으면 **추가로 `setQueryData`**를 쓴다. 그러면 상세 페이지가 다른 요청 없이 즉시 그것을 보여준다.
- `onSuccess`에서 **무효화 promise를 반환하라.** 그러면 목록이 refetch될 때까지 mutation이 pending 상태로 남으므로, UI가 잠깐 동안 이전 목록을 보여주지 않는다.
- **캐시 업데이트는 훅의 `onSuccess`에, UI 효과는 호출의 `onSuccess`에 둔다.** `mutate(values, { onSuccess: (note) => onSaved(note.id) })`(**react-presentation-mvi** 참고). 훅의 콜백은 컴포넌트가 언마운트되어도 실행된다. 호출의 콜백은 그렇지 않다.
- 이벤트 핸들러에서는 `mutateAsync`가 아니라 `mutate`를 사용하라. `mutateAsync`는 실패 시 throw하므로 자체 `try/catch`가 필요하다.

### 낙관적 업데이트

토글, 재정렬(drag & drop), 완료 표시처럼 사용자가 즉각적인 피드백을 필요로 할 때만 사용한다. 그 외의 모든 것은 서버를 기다린다. 변경을 낙관적으로 처리할지는 제품 결정이다. 디자인에 명시되어 있지 않으면 물어보라.

```ts
export function useArchiveNoteMutation() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: archiveNote,
    onMutate: async (noteId) => {
      const { queryKey } = noteQueryOptions(noteId)
      await queryClient.cancelQueries({ queryKey })
      const previous = queryClient.getQueryData(queryKey)
      if (previous) queryClient.setQueryData(queryKey, { ...previous, archivedAt: new Date() })
      return { previous }
    },
    onError: (_error, noteId, context) => {
      if (context?.previous) {
        queryClient.setQueryData(noteQueryOptions(noteId).queryKey, context.previous)
      }
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: notesKeys.all }),
  })
}
```

- **항상** 나가는 query를 먼저 취소하라. 그래야 더 느린 refetch가 낙관적 값을 덮어쓰지 않는다.
- **항상** 오류 시 롤백하고 settle되면 무효화하라.
- 보류 중인 변경을 보여주는 컴포넌트가 하나뿐이라면, 캐시를 건드리는 것보다 `isPending` 동안 mutation의 `variables`를 렌더링하는 편이 더 간단하다.

---

## 페이지네이션과 무한 목록

- 페이지 번호가 있는 목록: 페이지는 key와 검색 파라미터의 일부다. 다음 페이지가 로드되는 동안 이전 페이지가 보이도록 `placeholderData: keepPreviousData`를 사용하라.
- 무한 스크롤: `infiniteQueryOptions` + `useInfiniteQuery`(또는 `useSuspenseInfiniteQuery`)를 사용하고, `getNextPageParam`이 마지막 페이지에서 커서를 읽는다.

---

## 여러 기능이 공유하는 데이터

기능은 다른 기능의 key를 import할 수 없다(**react-project-structure** 참고). 두 기능이 같은 서버 데이터를 읽거나 바꿀 때는, 그 API 함수, 스키마, query 정의를 `core/api`로 옮기고, 두 기능 모두 거기서 사용한다. `['notes']`처럼 손으로 타이핑한 key로 다른 기능의 데이터를 무효화하지 마라.

---

## 세션 변경

- 로그아웃 시 또는 세션이 끝날 때 `queryClient.clear()`를 호출하라. 다음 사용자는 이전 사용자의 캐시된 데이터를 보면 안 된다(**react-security** 참고).
- 로그인 시에는 아무것도 지울 필요가 없다. 로그아웃 시 캐시가 이미 지워졌기 때문이다.

---

## 테스트

```ts
export function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: Infinity },
      mutations: { retry: false },
    },
  })
}
```

- 테스트마다 새 QueryClient를 쓴다. 공유된 클라이언트는 테스트 간에 캐시된 데이터를 누출한다.
- `retry: false`로 하여, 오류 테스트가 재시도를 기다리지 않고 즉시 실패하게 한다.
- 테스트는 MSW와 실제 API 함수를 거친다(**react-integration-testing** 참고).

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| Queries 파일 | `api/<feature>Queries.ts` | `notesQueries.ts` |
| Key 팩토리 | `<feature>Keys` | `notesKeys` |
| Query options | `<thing>QueryOptions` | `noteQueryOptions`, `noteListQueryOptions` |
| Mutation 훅 | `use<Verb><Thing>Mutation` | `useCreateNoteMutation` |

---

## 체크리스트: Query 또는 Mutation 추가

- [ ] 기능의 key 팩토리에서 나온 key이며, `queryFn`이 사용하는 모든 변수를 포함한다
- [ ] 기능의 queries 파일에 `queryOptions`가 있고, `signal`을 전달한다
- [ ] 페이지의 주 데이터라면 라우트 loader에서 prefetch하고, `useSuspenseQuery`로 읽는다
- [ ] mutation 훅이 무엇을 무효화하거나 써넣는지 명시하고, 무효화 promise를 반환한다
- [ ] UI 효과(내비게이션, 다이얼로그 닫기)는 호출의 `onSuccess`에, 캐시 업데이트는 훅의 것에 둔다
- [ ] 낙관적 업데이트는 취소, 롤백, 무효화와 함께일 때만 쓴다
- [ ] 새 QueryClient와 MSW로 테스트한다
