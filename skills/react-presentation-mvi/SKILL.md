---
name: react-presentation-mvi
description: |
  React SPA를 위한 MVI 스타일 프레젠테이션 레이어 - Root/Screen 컴포넌트 분리, useReducer UI 상태와 TanStack Query 데이터를 결합하고 state와 단일 onAction 함수를 노출하는 view-model hook(useXxxViewModel), discriminated union으로 정의한 State와 Action 타입, reducer, 콜백을 통한 일회성 효과, Screen 안에서 React Hook Form과 Zod를 사용하는 폼, mutation의 대기 및 오류 상태, 그리고 view-model hook을 생략해도 되는 경우를 다룬다. 페이지나 화면을 만들거나, view-model hook이나 reducer를 작성하거나, 화면 상태나 action을 정의하거나, 폼을 mutation에 연결하거나, 화면이 데이터를 가져오는 방식을 리뷰할 때마다 이 스킬을 사용하라. "화면 만들어 줘", "페이지 컴포넌트 추가해 줘", "뷰 모델", "useViewModel", "MVI", "상태", "액션", "onAction", "리듀서", "useReducer", "Root 컴포넌트", "Screen 컴포넌트", "폼", "제출", "React Hook Form", "useForm", "zodResolver" 같은 문구에 트리거된다.
---

# React 프레젠테이션 레이어 (MVI)

## 개요

모든 페이지는 다음을 가진다:

1. **Root 컴포넌트** (`<Page>Root`) — 라우트 파일로부터 일반 props(ID, search 값, 내비게이션 콜백)를 받고, view-model hook을 호출하고, Screen을 렌더링한다.
2. **Screen 컴포넌트** (`<Page>Screen`) — `state`, `onAction`, 그리고 직접 콜백을 받는다. UI를 렌더링한다. 데이터를 fetch하지 않는다.
3. **View-model hook** (`use<Page>ViewModel`, 선택 사항) — TanStack Query의 서버 데이터와 reducer의 UI 상태를 결합하여 `{ state, onAction }`을 반환한다.
4. **State와 Action 타입** — `State`는 Screen이 렌더링하는 것이다. `Action`은 사용자가 할 수 있는 모든 것을 `type`으로 구분한 discriminated union이다.

컴포넌트보다 오래 사는 view-model 객체는 없다. 서버 데이터는 view-model이 아니라 Query 캐시에 존재하며, 일회성 효과는 이벤트 채널 대신 콜백이다.

---

## 어떤 상태를 누가 소유하는가

| 상태 | 소유자 |
|---|---|
| 서버 데이터 (목록, 상세) | TanStack Query 캐시(**react-server-state** 참고). reducer로 절대 복사하지 않는다 |
| 새로고침 후에도 유지되거나 공유 가능해야 하는 상태 (필터, 선택된 탭, 검색 텍스트) | URL search params(**react-routing** 참고) |
| 동작을 좌우하는 화면 수준의 UI 상태 (어떤 다이얼로그가 열려 있는지, 선택 모드, 대기 중인 삭제) | view-model hook의 reducer |
| 폼 입력 값과 검증 | 폼 컴포넌트 안의 React Hook Form |
| 순수하게 시각적인 상태 (hover, 드롭다운이 열려 있는지, 어떤 아코디언 항목이 펼쳐져 있는지) | 컴포넌트 자체, 또는 이미 이를 관리하는 Radix primitive |

reducer는 모든 것을 담는 저장소가 아니다. 어떤 값이 한 컴포넌트의 모습에만 영향을 준다면, 그 값은 그 컴포넌트에 머문다. **react-screen-architecture**를 참고하라.

---

## State와 Action

```ts
// src/features/notes/hooks/noteListReducer.ts
export type NoteListReducerState = {
  pendingDeleteId: string | null
  isSelecting: boolean
  selectedIds: ReadonlySet<string>
}

export type NoteListAction =
  | { type: 'deleteClick'; noteId: string }
  | { type: 'deleteConfirm'; noteId: string }
  | { type: 'deleteDismiss' }
  | { type: 'selectionToggle'; noteId: string }
  | { type: 'queryChange'; query: string }

export const initialNoteListState: NoteListReducerState = {
  pendingDeleteId: null,
  isSelecting: false,
  selectedIds: new Set(),
}

export function noteListReducer(
  state: NoteListReducerState,
  action: NoteListAction,
): NoteListReducerState {
  switch (action.type) {
    case 'deleteClick':
      return { ...state, pendingDeleteId: action.noteId }
    case 'deleteConfirm':
    case 'deleteDismiss':
      return { ...state, pendingDeleteId: null }
    case 'selectionToggle': {
      const selectedIds = new Set(state.selectedIds)
      if (!selectedIds.delete(action.noteId)) selectedIds.add(action.noteId)
      return { ...state, selectedIds, isSelecting: selectedIds.size > 0 }
    }
    case 'queryChange':
      return state
  }
}
```

- reducer는 **모든** action을 처리한다. UI 상태를 바꾸지 않는 action은 명시적으로 `state`를 반환한다. `default` 분기가 없으므로, 새 action이 추가되면 TypeScript가 누락된 case를 보고한다.
- reducer는 순수하다: API 호출도, `Date.now()`도, 무작위성도 없다. 순수하지 않은 것은 모두 `onAction`에서 일어난다.
- 상태는 불변이다. 새 객체와 컬렉션을 반환하고, 절대 변경하지 마라.
- reducer와 그 타입은 별도 파일에 두어 React 없이 단위 테스트할 수 있게 한다(**react-unit-testing** 참고).
- Action 이름은 일어나야 할 일이 아니라 사용자가 한 일을 설명한다: `openDeleteDialog`가 아니라 `deleteClick`.

---

## View-Model Hook

```ts
// src/features/notes/hooks/useNoteListViewModel.ts
type Params = {
  filter: NoteFilter
  query: string
  onQueryChange: (query: string) => void
}

export function useNoteListViewModel({ filter, query, onQueryChange }: Params) {
  const { data: notes } = useSuspenseQuery(noteListQueryOptions(filter))
  const deleteNote = useDeleteNoteMutation()
  const [uiState, dispatch] = useReducer(noteListReducer, initialNoteListState)

  const state: NoteListState = {
    ...uiState,
    notes: filterByQuery(notes, query),
    query,
    isDeleting: deleteNote.isPending,
    deleteError: deleteNote.error,
  }

  const onAction = (action: NoteListAction) => {
    dispatch(action)
    switch (action.type) {
      case 'deleteConfirm':
        deleteNote.mutate(action.noteId)
        break
      case 'queryChange':
        onQueryChange(action.query)
        break
    }
  }

  return { state, onAction }
}

export type NoteListState = NoteListReducerState & {
  notes: Note[]
  query: string
  isDeleting: boolean
  deleteError: Error | null
}
```

- `state`는 Query 데이터, reducer 상태, props로부터 렌더링할 때마다 계산된다. 파생 값(`filterByQuery`)은 저장하지 않고 여기서 계산한다.
- `onAction`은 Screen의 유일한 진입점이다. reducer에 dispatch한 다음 효과를 실행한다: mutation, 라우트로의 콜백.
- 라우트 loader가 prefetch한 데이터에는 `useSuspenseQuery`를 사용하라. 그러면 `data`는 항상 정의되어 있고, 로딩과 오류는 라우트의 pending 및 error 컴포넌트가 처리한다.
- `onAction`이나 `state`를 `useCallback`/`useMemo`로 감싸지 마라. React Compiler가 이를 memoize한다(**react-screen-architecture** 참고).

### 일회성 효과

이벤트 채널은 없다. 비동기 결과에 뒤따르는 효과는 Root가 hook에 전달하는 콜백이다:

```ts
export function useNoteEditorViewModel({ noteId, onSaved }: Params) {
  const saveNote = useSaveNoteMutation()

  const onAction = (action: NoteEditorAction) => {
    switch (action.type) {
      case 'submit':
        saveNote.mutate(
          { noteId, values: action.values },
          { onSuccess: (note) => onSaved(note.id) },
        )
        break
    }
  }
  // ...
}
```

- 성공 후 내비게이션, 부모가 소유한 다이얼로그 닫기: 콜백.
- 성공 후 토스트: mutation의 `onSuccess`에서 `core/ui`의 토스트 함수를 호출한다.
- 화면이 보여주는 오류: mutation의 `error`에서 `state`로 들어온다. reducer로 복사하지 마라.

### view-model hook을 생략해도 되는 경우

쿼리 데이터를 표시하기만 하고 자체 UI 상태가 없는 페이지에는 reducer나 view-model hook이 필요 없다. Root가 `useSuspenseQuery`를 호출하고 데이터를 Screen에 전달한다. 첫 번째 UI 상태나 효과를 가진 첫 번째 action이 나타날 때 hook을 추가하라.

---

## Root와 Screen

둘 다 Screen의 이름을 딴 하나의 파일에 존재한다:

```tsx
// src/features/notes/components/NoteListScreen.tsx
type NoteListRootProps = {
  filter: NoteFilter
  query: string
  onSearchChange: (search: { query: string }) => void
}

export function NoteListRoot({ filter, query, onSearchChange }: NoteListRootProps) {
  const { state, onAction } = useNoteListViewModel({
    filter,
    query,
    onQueryChange: (query) => onSearchChange({ query }),
  })
  return <NoteListScreen state={state} onAction={onAction} />
}

type NoteListScreenProps = {
  state: NoteListState
  onAction: (action: NoteListAction) => void
}

export function NoteListScreen({ state, onAction }: NoteListScreenProps) {
  const { t } = useTranslation('notes')
  return (
    <main>
      <h1>{t('list.title')}</h1>
      <ul>
        {state.notes.map((note) => (
          <li key={note.id}>
            <Link to="/notes/$noteId" params={{ noteId: note.id }}>
              {note.title}
            </Link>
            <IconButton
              icon={TrashIcon}
              label={t('list.delete')}
              onClick={() => onAction({ type: 'deleteClick', noteId: note.id })}
            />
          </li>
        ))}
      </ul>
      {/* ... */}
    </main>
  )
}
```

**Root**

- 정확히 하나의 view-model hook을 호출한다(hook이 없으면 하나의 쿼리).
- 라우트 수준의 데이터를 props로 받는다. 라우트 params, search, context를 직접 읽지 않는다.

**Screen**

- props를 받아 JSX를 내보낸다. `useQuery`도, mutation도, API import도 없다.
- `useTranslation`, `<Link>`, 그리고 순수하게 시각적인 관심사를 위한 로컬 상태는 사용해도 된다.
- 단순한 내비게이션은 action이 아니라 Screen 안의 `<Link>`다(**react-routing** 참고).
- MSW나 라우터 없이 props만으로 테스트한다(**react-integration-testing** 참고).
- 레이아웃, 상태, 카피는 디자인에서 가져온다. Screen이 도달할 수 있는 상태에 디자인이 없다면 물어보라.

---

## 폼

React Hook Form은 입력 상태를 React 상태 밖에 보관하므로, 타이핑해도 화면이 다시 렌더링되지 않는다. 폼은 Screen 안의 별도 컴포넌트다. view-model은 submit 시 검증된 값만 본다.

```ts
// src/features/notes/utils/noteForm.ts
export const noteFormSchema = z.object({
  title: z.string().trim().min(1, 'notes:form.titleRequired').max(120, 'notes:form.titleTooLong'),
  body: z.string().max(10_000, 'notes:form.bodyTooLong'),
})

export type NoteFormValues = z.infer<typeof noteFormSchema>
```

```tsx
// src/features/notes/components/NoteForm.tsx
type NoteFormProps = {
  defaultValues: NoteFormValues
  isSubmitting: boolean
  submitError: Error | null
  onSubmit: (values: NoteFormValues) => void
}

export function NoteForm({ defaultValues, isSubmitting, submitError, onSubmit }: NoteFormProps) {
  const { t } = useTranslation('notes')
  const errorMessage = useErrorMessage()
  const translateError = useTranslatedError()
  const { register, handleSubmit, formState } = useForm({
    resolver: zodResolver(noteFormSchema),
    defaultValues,
  })

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <TextField
        label={t('form.title')}
        error={translateError(formState.errors.title?.message)}
        {...register('title')}
      />
      {submitError && <FormError>{errorMessage(submitError)}</FormError>}
      <Button type="submit" isLoading={isSubmitting}>{t('form.save')}</Button>
    </form>
  )
}
```

```tsx
// in NoteEditorScreen
<NoteForm
  defaultValues={state.defaultValues}
  isSubmitting={state.isSaving}
  submitError={state.saveError}
  onSubmit={(values) => onAction({ type: 'submit', values })}
/>
```

- Zod 스키마는 폼 규칙의 유일한 정의다. 그 오류 메시지는 번역 키이며, `useTranslatedError()`로 텍스트로 바뀐다(**react-ui-components** 참고).
- 검증 규칙과 제한(필수 필드, 최대 길이)은 API 계약과 디자인에서 가져온다. 지어내지 마라. 둘이 일치하지 않으면 물어보라.
- `core/ui` 입력 컴포넌트는 `ref`와 `register`의 props를 받으므로 React Hook Form과 바로 동작한다.
- `noValidate`는 브라우저 자체의 검증 말풍선을 끄므로, 모든 메시지는 스키마에서 오고 번역된다.
- 서버의 필드 수준 오류("title already taken" 코드)는 React Hook Form의 `errors` 옵션을 통해 전달되어 해당 필드에 표시된다.
- 타이핑하는 동안 다른 필드의 값이 필요한 폼은 reducer가 아니라 `useWatch`를 사용한다.

---

## 오류

- prefetch된 데이터의 쿼리 오류는 라우트의 `errorComponent`가 처리한다.
- mutation 오류는 mutation에서 `state`로 들어오며, 실패한 것 옆에 인라인으로, 또는 백그라운드 액션의 경우 토스트로 표시된다.
- 메시지는 `useErrorMessage()(error)`에서 오며, 이는 `DataError.kind`(그리고 알려진 API 오류 코드)를 번역 키로 매핑한다. 사용자에게 `error.message`를 절대 보여주지 마라. **react-error-handling**을 참고하라.

---

## 포매팅

기본적으로 미리 포맷된 문자열을 가진 별도의 UI 모델 타입은 없다. 날짜, 숫자, 복수형은 렌더링되는 곳에서 i18next 포매팅이나 `Intl`을 통해 포맷되므로 활성 언어를 따른다(**react-ui-components** 참고). Screen이 도메인 타입과 정말로 다른 형태를 필요로 할 때만 전용 view 타입을 추가하라.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| View-model hook | `use<Page>ViewModel` | `useNoteListViewModel` |
| Reducer | `<page>Reducer.ts` 안의 `<page>Reducer` | `noteListReducer` |
| Reducer state | `<Page>ReducerState` | `NoteListReducerState` |
| Screen state | `<Page>State` | `NoteListState` |
| Action union | `<Page>Action` | `NoteListAction` |
| Action `type` | camelCase, 사용자가 한 일 | `'deleteClick'`, `'queryChange'`, `'submit'` |
| Root 컴포넌트 | `<Page>Root` | `NoteListRoot` |
| Screen 컴포넌트 | `<Page>Screen` | `NoteListScreen` |
| Root + Screen을 담는 파일 | `<Page>Screen.tsx` | `NoteListScreen.tsx` |
| 폼 컴포넌트 | `<Thing>Form` | `NoteForm` |
| 폼 스키마 / 값 | `<thing>FormSchema` / `<Thing>FormValues` | `noteFormSchema`, `NoteFormValues` |

---

## 체크리스트: Screen 추가하기

- [ ] 라우트 파일이 params, search 값, 내비게이션 콜백을 Root에 props로 전달한다
- [ ] view-model hook이 필요한지 결정한다(UI 상태 또는 효과가 있는 action). 필요 없다면 Root가 쿼리를 직접 읽는다
- [ ] `State`, `Action` union, reducer가 `hooks/<page>Reducer.ts`에 있고, 모든 action이 처리된다
- [ ] View-model hook이 prefetch된 데이터에 `useSuspenseQuery`를 사용하고 이를 reducer로 절대 복사하지 않는다
- [ ] Screen은 props만 사용하며, 내비게이션에는 `<Link>`, 그 외 모든 것에는 `onAction`을 사용한다
- [ ] 폼은 오류 메시지로 번역 키를 사용하는 React Hook Form + `zodResolver`를 사용한다
- [ ] 오류는 `useErrorMessage`를 통해 표시하며, `error.message`는 절대 쓰지 않는다
- [ ] reducer에 대한 단위 테스트, Screen과 Root에 대한 컴포넌트 테스트
