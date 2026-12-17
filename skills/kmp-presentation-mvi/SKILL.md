---
name: kmp-presentation-mvi
description: |
  Kotlin Multiplatform(Android + iOS)용 MVI 프레젠테이션 레이어 - State, Action, Event, ViewModel, Root/Screen Composable 분리, UI 모델, UiText 에러 매핑, SavedStateHandle을 이용한 프로세스 종료 대응. ViewModel을 만들거나 리뷰할 때, 화면의 상태·액션·이벤트를 정의할 때, Composable 구조를 잡을 때, 에러를 UI 문자열로 매핑할 때, 또는 프로세스 종료를 처리할 때마다 이 스킬을 사용하라. "ViewModel 추가해 줘", "화면 만들어 줘", "MVI", "상태", "액션", "이벤트", "화면 컴포저블", "UiText", "SavedStateHandle", "ObserveAsEvents", "UI 모델" 같은 문구에서 트리거된다.
---

# KMP 프레젠테이션 레이어 (MVI)

이 레이어의 모든 것은 `commonMain`에 있으며 Android와 iOS가 공유한다.

## 의존성

`ViewModel`, `viewModelScope`, `SavedStateHandle`, `collectAsStateWithLifecycle`은 멀티플랫폼이지만, 반드시 JetBrains 아티팩트에서 가져와야 한다. Kotlin import는 `androidx.lifecycle.*` 그대로 유지된다. `cmp.feature` convention plugin이 이들을 모두 추가한다(**kmp-module-structure** 참고).

| 관심사 | 아티팩트 (`commonMain`) |
|---|---|
| `ViewModel`, `viewModelScope` | `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel` |
| Compose에서의 ViewModel | `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose` |
| `collectAsStateWithLifecycle`, `repeatOnLifecycle` | `org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` |
| `SavedStateHandle` | `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-savedstate` |
| `koinViewModel()` | `io.insert-koin:koin-compose-viewmodel` (import `org.koin.compose.viewmodel.koinViewModel`) |

`androidx.lifecycle:lifecycle-*-compose`를 `commonMain`에 절대 추가하지 마라 — 그 좌표는 Android 전용이다.

## 개요

모든 화면은 다음을 가진다:
1. **State** — 모든 UI 상태 필드를 담는 단일 data class.
2. **Action** (Intent) — 사용자가 일으키는 모든 액션의 sealed interface.
3. **ViewModel** — `StateFlow<State>`를 보유하고 `Action`을 처리한다.
4. **Event** *(선택 사항)* — ViewModel이 UI로 전달해야 하는 일회성 부수 효과의 sealed interface. 필요할 때만 추가한다([Event를 추가해야 할 때](#event-일회성-부수-효과-선택-사항) 참고).

---

## State

```kotlin
data class NoteListState(
    val notes: List<NoteUi> = emptyList(),
    val isLoading: Boolean = false,
    val error: UiText? = null
)
```

상태는 항상 `.update { }`로 갱신하라 — flow 전체를 절대 교체하지 마라:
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

## Event (일회성 부수 효과, 선택 사항)

**Event는 ViewModel만 알고 있는 일회성 부수 효과를 ViewModel이 UI로 전달해야 할 때만 존재한다.** 화면에 그런 부수 효과가 없다면 `Event` 타입을 정의하지 말고, `Channel`을 만들지 말고, `events` Flow를 노출하지 마라.

### Event를 추가해야 할 때

**ViewModel만 결정할 수 있는** 경우에 이벤트를 추가한다. 예를 들면:
- 비동기 작업이 성공한 뒤 내비게이션하기(예: 로그인 호출이 성공적으로 완료된 뒤 홈으로 이동).
- Repository 호출에서 돌아온 네트워크 에러 때문에 스낵바 표시하기.
- 비즈니스 로직이 끝난 뒤 플랫폼 부수 효과 일으키기(예: 클립보드에 복사, 공유 시트, 생체 인증 프롬프트).

### Event를 추가하지 말아야 할 때

UI가 클릭이나 상태로부터 스스로 결정할 수 있는 것에는 이벤트를 추가하지 마라:
- ViewModel의 결과가 필요 없고 버튼 클릭으로 바로 일어나는 단순 내비게이션 — `onAction`과 이벤트를 왕복하지 말고 Composable의 `onClick`에서 바로 이동한다.
- 표시 여부를 `State`에 boolean이나 nullable 값으로 둘 수 있는 다이얼로그나 바텀 시트 표시.
- `State` 변화를 관찰해 도출할 수 있는 모든 UI 반응.

**위의 어떤 경우도 화면에 해당하지 않으면 `Event` sealed interface, `Channel`, `events` Flow를 완전히 없애라.** Root Composable의 `ObserveAsEvents` 블록도 제거한다.

### 예시 (이벤트가 필요한 경우)

```kotlin
sealed interface LoginEvent {
    data object LoginSucceeded : LoginEvent
    data class ShowSnackbar(val message: UiText) : LoginEvent
}
```

여기서 `LoginSucceeded`는 비동기 로그인 호출이 끝난 뒤에야 알 수 있고, 네트워크 에러는 ViewModel 안에서만 스낵바 메시지로 바뀔 수 있다 — 둘 다 정당한 이벤트다.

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

### 이벤트가 없는 경우 (전달할 것이 없을 때의 기본값)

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

에러가 이벤트 대신 `State.error`를 통해 드러나는 점에 주목하라 — UI는 그것을 렌더링하기만 하면 되므로 상태를 관찰하는 것으로 충분하다.

---

## Coroutine Dispatcher

클래스가 단위 테스트 대상이면서 main이 아닌 dispatcher로 디스패치하는 경우가 아니라면 **주입하지 마라**. ViewModel 테스트에서는 테스트 설정에서 `Dispatchers.setMain(UnconfinedTestDispatcher())`를 사용한다.

일시 중단을 지원하지 않는 블로킹 코드는 감싸라:
```kotlin
// import kotlinx.coroutines.IO  ← required for Dispatchers.IO in common code
suspend fun compressImage(bytes: ByteArray): ByteArray = withContext(Dispatchers.IO) {
    // blocking compression logic
}
```

`CoroutineDispatcher`는 다음 경우에만 주입한다:
1. 클래스가 main이 아닌 dispatcher(예: `IO`)로 디스패치하고, **그리고**
2. 그 클래스가 직접 단위 테스트된다.

---

## 에러를 UI 문자열로 매핑하기

`UiText`(`core:presentation`)는 문자열 리소스에서 나왔거나 — 나올 수 있는 — 문자열을 감싼다:

```kotlin
// import org.jetbrains.compose.resources.StringResource
// import org.jetbrains.compose.resources.stringResource
// import org.jetbrains.compose.resources.getString
sealed interface UiText {
    data class DynamicString(val value: String) : UiText
    class Resource(val id: StringResource, val args: Array<Any> = emptyArray()) : UiText

    @Composable
    fun asString(): String = when (this) {
        is DynamicString -> value
        is Resource -> stringResource(id, *args)
    }

    suspend fun asStringAsync(): String = when (this) {
        is DynamicString -> value
        is Resource -> getString(id, *args)
    }
}
```

공유 코드에는 `Int` 리소스 ID가 없다. ID는 Compose Multiplatform의 `StringResource`(`Res.string.*`)이며, 변형 이름은 그 라이브러리 타입과 충돌하지 않도록 `UiText.Resource`로 지었다. Composable 안에서는 `asString()`을, 컴포지션 밖에서는(예: 이벤트로부터 스낵바를 표시할 때) `asStringAsync()`를 사용한다.

**`UiText`를 사용할 때:** 문자열 리소스에서 오거나, 현지화될 수 있거나, 맥락에 따라 리소스일 수도 동적 값일 수도 있는 모든 문자열(예: `Res.string.*`로 매핑되는 에러 메시지).

**일반 `String`을 사용할 때:** 항상 동적이고 절대 리소스에서 오지 않는 값 — 예: 사용자 이름, 포맷된 날짜, 통화 금액. 이런 값은 상태나 UI 모델에서 `String`으로 직접 노출해야 한다.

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

에러 enum을 `UiText.Resource`로 매핑하는 `DataError.toUiText()` 확장 함수를 `core:presentation`(또는 feature의 `presentation`)에 정의한다.

---

## UI 모델 (프레젠테이션 모델)

도메인 모델에 UI 전용 포맷팅(날짜, 단위, 통화)이 필요하면 프레젠테이션 레이어에 전용 UI 모델을 만든다:

```kotlin
data class NoteUi(
    val id: String,
    val title: String,
    val formattedDate: String  // e.g. "Mar 15, 2026"
)

fun Note.toNoteUi(): NoteUi = NoteUi(
    id = id,
    title = title,
    formattedDate = date.format(...)  // kotlinx-datetime formatting — java.time / SimpleDateFormat don't exist in commonMain
)
```

UI 모델에는 항상 `Ui` 접미사를 붙인다(예: `NoteUi`, `TodoItemUi`).

---

## Composable 구조

Root와 Screen Composable은 모두 **같은 파일**(예: `NoteListScreen.kt`)에 둔다.

### Root Composable (`Root` 접미사)

(`koinViewModel()`을 통해) ViewModel과 내비게이션에 필요한 콜백을 받는다. **ViewModel이 `events` Flow를 노출할 때만** 이벤트를 관찰한다. 상태와 `onAction`을 아래로 전달한다.

버튼 클릭이 바로 일으키는 단순 내비게이션은 Screen Composable의 `onClick`에서 내비게이션 콜백을 호출하라 — `onAction`과 이벤트를 거쳐 라우팅하지 **마라**.

### Screen Composable (`Screen` 접미사)

`state`, `onAction`, 그리고 ViewModel 왕복이 필요 없는 직접 내비게이션 콜백을 받는다. ViewModel 참조는 없다. 독립적으로 프리뷰할 수 있다 — `@Preview`는 같은 파일의 `commonMain`에 둔다.

### 예시 — 이벤트 없음 (클릭 시 바로 내비게이션)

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

### 예시 — 이벤트 있음 (ViewModel만 아는 일회성 부수 효과)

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

화면에 복잡한 폼이나 중요한 사용자 입력이 있으면 `SavedStateHandle`을 사용해 필수 필드를 복원한다:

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

플랫폼별 참고 사항:
- `SavedStateHandle`은 `commonMain`에서 컴파일되며 두 플랫폼 모두에서 Koin의 `viewModelOf`로 주입된다.
- **Android**에서는 평소처럼 프로세스 종료 후에도 유지된다.
- **iOS**에서는 앱이 종료된 뒤 아무것도 자동으로 복원되지 않는다. 핸들은 자신의 내비게이션 백 스택 항목이 살아 있는 동안만 존재한다. iOS 앱 강제 종료 후에도 남아야 하는 것은 명시적으로 영속화해야 한다(DataStore / Room).
- 두 플랫폼 모두에서 저장할 수 있는 값만 저장하라: 원시 타입, `String`, 그리고 그것들의 리스트/배열. `Parcelable`은 안 된다 — 구조화된 값은 KotlinX로 직렬화한 `String`으로 저장한다.

---

## 네이밍 규칙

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
- [ ] `Event` 타입이 필요한지 결정한다(ViewModel만 판단할 수 있는 일회성 부수 효과에만 필요하다 — [Event를 추가해야 할 때](#event를-추가해야-할-때) 참고). 필요 없다면 `Event` sealed interface, `Channel`, `events` Flow를 완전히 생략한다.
- [ ] `feature:presentation`에 `ViewModel`을 구현한다(이벤트가 있을 때만 `events` Flow를 노출한다)
- [ ] `<Screen>Root` Composable을 만든다(ViewModel을 보유하고, 이벤트가 있을 때만 `ObserveAsEvents`를 추가한다)
- [ ] `<Screen>Screen` Composable을 만든다(순수한 state + onAction + 직접 내비게이션 콜백, 프리뷰 가능)
- [ ] 단순한 버튼 클릭 내비게이션은 Composable 콜백으로 직접 라우팅한다 — `onAction` + 이벤트를 거치지 않는다
- [ ] 도메인 에러는 확장 함수를 통해 `UiText`로 매핑한다
- [ ] 프로세스 종료 후에도 유지되어야 하는 폼 필드에는 `SavedStateHandle`을 추가한다