---
name: android-presentation-mvi
description: |
  Android/KMP를 위한 MVI 프레젠테이션 레이어 - State, Action, Event, ViewModel, Root/Screen Composable 분리, UI 모델, UiText 오류 매핑, SavedStateHandle을 이용한 프로세스 종료 처리. ViewModel을 만들거나 리뷰하거나, 화면 상태·액션·이벤트를 정의하거나, Composable을 구조화하거나, 오류를 UI 문자열에 매핑하거나, 프로세스 종료를 처리할 때마다 이 스킬을 사용하라. "ViewModel 추가해 줘", "화면 만들어 줘", "MVI", "상태", "액션", "이벤트", "화면 컴포저블", "UiText", "SavedStateHandle", "ObserveAsEvents", "UI 모델" 같은 문구에 트리거된다.
---
 
# Android / KMP 프레젠테이션 레이어 (MVI)
 
## 개요
 
모든 화면은 다음을 가진다:
1. **State** — 모든 UI 상태 필드를 담는 단일 data class.
2. **Action** (Intent) — 사용자가 일으키는 모든 액션의 sealed interface.
3. **ViewModel** — `StateFlow<State>`를 보유하고 `Action`을 처리한다.
4. **Event** *(선택 사항)* — ViewModel이 UI로 내보내야 하는 일회성 사이드 이펙트의 sealed interface. 필요할 때만 추가하라([Event를 추가해야 할 때](#event-일회성-사이드-이펙트-선택-사항) 참고).
 
---
 
## State
 
```kotlin
data class NoteListState(
    val notes: List<NoteUi> = emptyList(),
    val isLoading: Boolean = false,
    val error: UiText? = null
)
```
 
상태는 항상 `.update { }`로 갱신하라 — flow 전체를 교체하지 마라:
```kotlin
_state.update { it.copy(isLoading = true) }
```
 
---
 
## Action (Intent)
 
```kotlin
sealed interface NoteListAction {
    data object OnRefreshClick : NoteListAction
    data class OnNoteClick(val noteId: String) : NoteListAction
    data class OnDeleteNote(val noteId: String) : NoteListAction
}
```
 
---
 
## Event (일회성 사이드 이펙트, 선택 사항)

**Event는 ViewModel만 알고 있는 일회성 사이드 이펙트를 ViewModel이 UI로 내보내야 할 때만 존재한다.** 화면에 그런 사이드 이펙트가 없다면, `Event` 타입을 정의하지 말고, `Channel`을 만들지 말고, `events` Flow를 노출하지 마라.

### Event를 추가해야 할 때

**ViewModel만 결정할 수 있는** 경우에 이벤트를 추가하라. 예를 들면:
- 비동기 작업이 성공한 뒤의 내비게이션(예: 로그인 호출이 성공적으로 완료된 뒤 홈으로 이동).
- 리포지토리 호출에서 돌아온 네트워크 오류 때문에 스낵바를 표시.
- 비즈니스 로직이 끝난 뒤 플랫폼 사이드 이펙트를 트리거(예: 클립보드에 복사, 공유 시트, 생체 인증 프롬프트).

### Event를 추가하지 말아야 할 때

UI가 클릭이나 상태로부터 스스로 결정할 수 있는 것에는 이벤트를 추가하지 마라:
- ViewModel의 결과가 필요 없이 버튼 클릭으로 직접 트리거되는 단순 내비게이션 — `onAction`과 이벤트를 거치는 왕복 없이 Composable의 `onClick`에서 직접 이동하라.
- 표시 여부를 `State`에 boolean이나 nullable 값으로 둘 수 있는 다이얼로그나 바텀 시트 표시.
- `State` 변화를 관찰하여 도출할 수 있는 모든 UI 반응.

**위의 경우 중 어느 것도 화면에 해당하지 않는다면, `Event` sealed interface, `Channel`, `events` Flow를 모두 없애라.** Root Composable의 `ObserveAsEvents` 블록도 제거한다.

### 예시 (이벤트가 필요한 경우)

```kotlin
sealed interface LoginEvent {
    data object LoginSucceeded : LoginEvent
    data class ShowSnackbar(val message: UiText) : LoginEvent
}
```

여기서 `LoginSucceeded`는 비동기 로그인 호출이 끝난 뒤에야 알 수 있고, 네트워크 오류는 ViewModel 안에서만 스낵바 메시지로 바뀔 수 있다 — 둘 다 정당한 이벤트다.

---

## ViewModel

### 이벤트가 있는 경우 (실제로 필요할 때만)

```kotlin
class LoginViewModel(
    private val authRepository: AuthRepository
) : ViewModel() {

    private val _state = MutableStateFlow(LoginState())
    val state = _state.asStateFlow()

    private val _events = Channel<LoginEvent>()
    val events = _events.receiveAsFlow()

    fun onAction(action: LoginAction) {
        when (action) {
            is LoginAction.OnLoginClick -> login()
            /* ... */
        }
    }

    private fun login() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            authRepository.login(state.value.email, state.value.password)
                .onSuccess {
                    _state.update { it.copy(isLoading = false) }
                    _events.send(LoginEvent.LoginSucceeded)
                }
                .onFailure { error ->
                    _state.update { it.copy(isLoading = false) }
                    _events.send(LoginEvent.ShowSnackbar(error.toUiText()))
                }
        }
    }
}
```

### 이벤트가 없는 경우 (내보낼 것이 없을 때의 기본값)

```kotlin
class NoteListViewModel(
    private val noteRepository: NoteRepository
) : ViewModel() {

    private val _state = MutableStateFlow(NoteListState())
    val state = _state.asStateFlow()

    fun onAction(action: NoteListAction) {
        when (action) {
            is NoteListAction.OnRefreshClick -> loadNotes()
            /* OnNoteClick is NOT handled here — the composable navigates directly on click */
        }
    }

    private fun loadNotes() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            noteRepository.getNotes()
                .onSuccess { notes ->
                    _state.update { it.copy(notes = notes.map { it.toNoteUi() }, isLoading = false) }
                }
                .onFailure { error ->
                    _state.update { it.copy(isLoading = false, error = error.toUiText()) }
                }
        }
    }
}
```

오류가 이벤트 대신 `State.error`를 통해 드러나는 점에 주목하라 — UI는 그것을 렌더링하기만 하면 되므로 상태를 관찰하는 것으로 충분하다.
 
---
 
## 코루틴 디스패처
 
클래스가 단위 테스트되고 main이 아닌 디스패처로 디스패치하는 경우가 아니라면 **주입하지 마라**. ViewModel 테스트에서는 테스트 setup에서 `Dispatchers.setMain(UnconfinedTestDispatcher())`를 사용하라.
 
중단(suspension)을 지원하지 않는 블로킹 코드는 다음과 같이 감싸라:
```kotlin
suspend fun compressImage(bytes: ByteArray): ByteArray = withContext(Dispatchers.IO) {
    // blocking compression logic
}
```
 
`CoroutineDispatcher`는 다음 경우에만 주입하라:
1. 클래스가 main이 아닌 디스패처(예: `IO`)로 디스패치하고, **그리고**
2. 그 클래스가 직접 단위 테스트된다.
 
---
 
## 오류를 UI 문자열에 매핑하기

`UiText`(`core:presentation`)는 문자열 리소스에서 비롯되거나 — 또는 비롯될 수 있는 — 문자열을 감싼다:

```kotlin
sealed interface UiText {
    data class DynamicString(val value: String) : UiText
    class StringResource(val id: Int, val args: Array<Any> = emptyArray()) : UiText
}
```

**`UiText`를 사용할 때:** 문자열 리소스에서 오거나, 현지화될 수 있거나, 맥락에 따라 리소스일 수도 동적 값일 수도 있는 모든 문자열(예: `R.string.*`에 매핑되는 오류 메시지).

**일반 `String`을 사용할 때:** 항상 동적이고 리소스에서 절대 오지 않는 값 — 예: 사용자 이름, 포맷된 날짜, 통화 금액. 이런 값은 상태나 UI 모델에서 `String`으로 직접 노출해야 한다.

```kotlin
// UiText — error message that maps to a string resource
data class NoteListState(
    val error: UiText? = null
)

// Plain String — always dynamic, never a resource
data class NoteUi(
    val authorName: String,
    val formattedDate: String
)
```

오류 enum을 `UiText.StringResource`에 매핑하는 `DataError.toUiText()` 확장 함수를 `core:presentation`(또는 기능의 `presentation`)에 정의하라.
 
---
 
## UI 모델 (프레젠테이션 모델)
 
도메인 모델에 UI 전용 포맷팅(날짜, 단위, 통화)이 필요하면, 프레젠테이션 레이어에 전용 UI 모델을 만들어라:
 
```kotlin
data class NoteUi(
    val id: String,
    val title: String,
    val formattedDate: String  // e.g. "Mar 15, 2026"
)
 
fun Note.toNoteUi(): NoteUi = NoteUi(
    id = id,
    title = title,
    formattedDate = date.format(...)
)
```
 
UI 모델에는 항상 `Ui` 접미사를 붙인다(예: `NoteUi`, `TodoItemUi`).
 
---
 
## Composable 구조

Root와 Screen Composable, 그리고 Screen의 `@Preview` 함수는 모두 **같은 파일**(예: `NoteListScreen.kt`)에 둔다. Preview만 모아 둔 별도의 파일을 만들지 마라.

### Root Composable (`Root` 접미사)

ViewModel(`koinViewModel()`을 통해)과 내비게이션에 필요한 콜백들을 받는다. **ViewModel이 `events` Flow를 노출할 때만** 이벤트를 관찰한다. state와 `onAction`을 아래로 전달한다.

버튼 클릭이 직접 트리거하는 단순 내비게이션은 Screen Composable의 `onClick`에서 내비게이션 콜백을 호출하라 — `onAction`과 이벤트를 거쳐 라우팅하지 **마라**.

### Screen Composable (`Screen` 접미사)

`state`, `onAction`, 그리고 ViewModel 왕복이 필요 없는 직접 내비게이션 콜백들을 받는다. ViewModel 참조가 없다. 독립적으로 미리보기할 수 있다.

### 예시 — 이벤트 없음 (클릭 시 내비게이션이 직접 일어남)

```kotlin
// NoteListScreen.kt — Root + Screen in a single file

@Composable
fun NoteListRoot(
    onNavigateToDetail: (String) -> Unit,
    viewModel: NoteListViewModel = koinViewModel()
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    NoteListScreen(
        state = state,
        onAction = viewModel::onAction,
        onNoteClick = onNavigateToDetail
    )
}

@Composable
fun NoteListScreen(
    state: NoteListState,
    onAction: (NoteListAction) -> Unit,
    onNoteClick: (String) -> Unit
) { /* onNoteClick fires directly from the list item's onClick */ }

@Preview
@Composable
private fun NoteListScreenPreview() {
    NoteListScreen(state = NoteListState(), onAction = {}, onNoteClick = {})
}
```

### 예시 — 이벤트 있음 (ViewModel만 아는 일회성 사이드 이펙트)

```kotlin
// LoginScreen.kt

@Composable
fun LoginRoot(
    onLoginSuccess: () -> Unit,
    viewModel: LoginViewModel = koinViewModel()
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    ObserveAsEvents(viewModel.events) { event ->
        when (event) {
            LoginEvent.LoginSucceeded -> onLoginSuccess()
            is LoginEvent.ShowSnackbar -> { /* show snackbar */ }
        }
    }

    LoginScreen(
        state = state,
        onAction = viewModel::onAction
    )
}
```
 
---
 
## 프로세스 종료
 
화면에 복잡한 폼이나 중요한 사용자 입력이 포함된다면, `SavedStateHandle`을 사용해 필수 필드를 복원하라:
 
```kotlin
class NoteEditorViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val noteRepository: NoteRepository
) : ViewModel() {
    private val _state = MutableStateFlow(
        NoteEditorState(
            title = savedStateHandle["title"] ?: "",
            body = savedStateHandle["body"] ?: ""
        )
    )
 
    fun onAction(action: NoteEditorAction) {
        when (action) {
            is NoteEditorAction.OnTitleChange -> {
                savedStateHandle["title"] = action.title
                _state.update { it.copy(title = action.title) }
            }
        }
    }
}
```
 
프로세스 종료 후에 정말 중요한 것만 저장하라 — 상태 전체가 아니다.
 
---
 
## 명명 규칙
 
| 대상 | 규칙 | 예시 |
|---|---|---|
| ViewModel | `<Screen>ViewModel` | `NoteListViewModel` |
| State | `<Screen>State` | `NoteListState` |
| Action | `<Screen>Action` | `NoteListAction` |
| Event *(선택 사항)* | `<Screen>Event` | `LoginEvent` |
| Root Composable | `<Screen>Root` | `NoteListRoot` |
| Screen Composable | `<Screen>Screen` | `NoteListScreen` |
| UI 모델 | `<Model>Ui` | `NoteUi`, `TodoItemUi` |
 
---
 
## 체크리스트: 새 화면 추가
 
- [ ] `feature:presentation`에 `State`와 `Action`을 정의한다
- [ ] `Event` 타입이 필요한지 결정한다(ViewModel만 결정할 수 있는 일회성 사이드 이펙트에만 해당 — [Event를 추가해야 할 때](#event를-추가해야-할-때) 참고). 필요 없다면 `Event` sealed interface, `Channel`, `events` Flow를 모두 생략한다.
- [ ] `feature:presentation`에 `ViewModel`을 구현한다(이벤트가 있을 때만 `events` Flow를 노출)
- [ ] `<Screen>Root` Composable을 만든다(ViewModel을 보유하며, 이벤트가 있을 때만 `ObserveAsEvents`를 추가)
- [ ] `<Screen>Screen` Composable을 만든다(순수 state + onAction + 직접 내비게이션 콜백, 미리보기 가능)
- [ ] 단순한 버튼 클릭 내비게이션은 Composable 콜백을 통해 직접 라우팅한다 — `onAction` + 이벤트를 거치지 않는다
- [ ] 모든 도메인 오류를 확장 함수를 통해 `UiText`에 매핑한다
- [ ] 프로세스 종료 후에도 유지되어야 하는 폼 필드에는 `SavedStateHandle`을 추가한다