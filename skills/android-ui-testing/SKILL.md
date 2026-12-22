---
name: android-ui-testing
description: |
  Android/KMP를 위한 Compose UI 테스트 - createAndroidComposeRule을 통한 계측 테스트만 사용(Robolectric 없음, JVM 전용 Compose 런타임 없음). UI+실제 ViewModel 통합 테스트, 전체 기능 E2E 테스트, E2E 스위트를 위한 Robot 패턴, 그리고 UnconfinedTestDispatcher에서 StandardTestDispatcher로 바뀐 Compose 1.11.0 디스패처 변경(LaunchedEffect, produceState, rememberCoroutineScope 안에서 코루틴이 실행될 때 명시적인 advanceUntilIdle / mainClock 진행이 필요함)을 다룬다. 실제 디바이스나 에뮬레이터에서 Compose UI를 실행하는 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "UI 테스트", "Compose 테스트", "ComposeTestRule", "createAndroidComposeRule", "화면 테스트해 줘", "E2E 테스트", "feature 테스트", "Robot 패턴", "내비게이션 흐름 테스트해 줘", "계측 UI 테스트", "androidTest", "LaunchedEffect 테스트해 줘" 같은 문구에 트리거된다.
---

# Android / KMP UI 테스트

## UI 테스트란 무엇인가 (명확한 정의)

UI 테스트는:

- `createAndroidComposeRule<ComponentActivity>()`를 통해 **실제 디바이스나 에뮬레이터**에서 Compose UI를 실행한다.
- 컴포넌트의 존재가 아니라 **동작**을 테스트한다.
- 두 가지 유형이 있다:
  - **UI + 실제 ViewModel** — UI 레이어 통합. 화면은 실제 ViewModel에 연결되고, ViewModel의 I/O 협력자는 디바이스 경계에서 페이크(fake)나 테스트 더블로 대체된다.
  - **기능 E2E** — 전체 기능 그래프가 연결되며(실제 VM, 실제 도메인, 실제 데이터 레이어), 디바이스 경계에서만 `MockEngine` / 페이크 `Clock`을 사용한다. 완전한 사용자 흐름을 엔드투엔드로 구동한다.

### 다른 스킬로 전환해야 할 때

- Compose UI가 관여하지 않는 순수 로직 테스트 → **android-unit-testing**을 사용하라.
- UI를 렌더링하지 않는 다중 레이어 테스트(예: 리포지토리 + Room + MockEngine) → **android-integration-testing**을 사용하라.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | JUnit4 (다른 곳에서 JUnit5를 사용하더라도 Compose UI 테스트는 JUnit4 규칙을 필요로 한다) |
| Compose UI 테스트 | `androidx.compose.ui:ui-test-junit4` |
| Compose 테스트 규칙 | `createAndroidComposeRule<ComponentActivity>()` |
| 단언 | AssertK |
| 네트워크 경계 | Ktor `MockEngine` (E2E를 위해 실제 데이터 레이어를 연결할 때만) |
| 저장소 경계 | 인메모리 Room (E2E에만) |
| 러너 | Android 계측 (`AndroidJUnitRunner`) |

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 이 테스트들은 Android 기기에서 실행되므로 이름에 공백을 쓸 수 없다. 백틱 문장 대신 단어를 밑줄로 이어라: `잘못된_비밀번호를_제출하면_오류_메시지를_표시한다`.
- 코드 식별자와 고유 명칭(`ViewModel`, `Snackbar`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, Robot, 페이크의 이름은 영어로 유지하라.

---

## 계측 전용 — Robolectric 없음, JVM Compose 없음

이 프로젝트의 모든 UI 테스트는 `androidTest/` 아래에서 **실제 디바이스나 에뮬레이터에서** 실행된다. 두 도구는 명시적으로 배제된다:

- **Robolectric** — 오해를 불러일으킬 정도로만 프레임워크를 시뮬레이션한다. 디바이스 밖에서의 동작은 UI에 중요한 미묘한 방식으로 디바이스에서의 동작과 달라진다.
- **`createComposeRule()` (JVM 헤드리스 변형)** — 실제 Android 없이 JVM에서 Compose 런타임을 실행한다. 실제 레이아웃, 실제 입력 디스패치, 실제 생명주기를 건너뛴다. 사용하지 마라.

항상:

```kotlin
@get:Rule
val composeTestRule = createAndroidComposeRule<ComponentActivity>()
```

---

## Compose 버전별 디스패처 규칙 — 함정

이것은 Compose를 업그레이드한 뒤 UI 테스트가 조용히 멈추거나 거짓으로 통과하는 가장 흔한 단일 원인이다. `LaunchedEffect`, `produceState`, `rememberCoroutineScope`에 닿는 테스트를 작성하기 전에 이 섹션을 읽어라.

### 1단계 — 프로젝트의 Compose 버전 감지

`libs.versions.toml`(또는 `build.gradle.kts`)에서 `compose-bom` 또는 `androidx.compose.ui:ui` 버전을 확인하라. 동작은 **Compose UI 1.11.0**을 기점으로 바뀐다.

### Compose 1.11.0+ — `StandardTestDispatcher`가 기본값

Compose UI 테스트 규칙의 내부 디스패처가 `UnconfinedTestDispatcher`에서 `StandardTestDispatcher`로 바뀌었다. **컴포지션 안에서 실행된 코루틴은 자동으로 실행되지 않는다.** 테스트는 명시적으로 시계를 진행시키거나 유휴 상태를 기다려야 한다:

```kotlin
@Test
fun 로그인에_실패하면_오류를_표시한다_compose1_11() {
    composeTestRule.setContent {
        LoginScreen(viewModel = viewModel)
    }

    composeTestRule.onNodeWithText("Sign in").performClick()

    // The LaunchedEffect that observes ViewModel events does NOT advance on its own.
    composeTestRule.mainClock.advanceTimeBy(1_000)
    // or:
    composeTestRule.waitForIdle()
    // or, for the whole test:
    // composeTestRule.mainClock.autoAdvance = true

    composeTestRule.onNodeWithText("Wrong password").assertIsDisplayed()
}
```

진행을 건너뛰면, 테스트는 `waitUntil`에서 멈추거나, 더 나쁘게는 사이드 이펙트가 발생하기 전에 단언이 실행되어 통과해 버린다.

### Compose < 1.11.0 — `UnconfinedTestDispatcher`가 기본값

코루틴이 즉시 실행된다. 보통 `waitForIdle()`이면 충분하고, 명시적인 시계 진행은 거의 필요하지 않다:

```kotlin
@Test
fun 로그인에_실패하면_오류를_표시한다_compose1_11_미만() {
    composeTestRule.setContent { LoginScreen(viewModel = viewModel) }
    composeTestRule.onNodeWithText("Sign in").performClick()
    composeTestRule.waitForIdle()
    composeTestRule.onNodeWithText("Wrong password").assertIsDisplayed()
}
```

### 경험 법칙

프로젝트가 Compose UI 1.11.0 이상이고 **그리고** 테스트 대상 화면이 컴포지션에서 코루틴을 실행한다면(`LaunchedEffect`, `produceState`, `rememberCoroutineScope`), 테스트에 `mainClock.advanceTimeBy(...)` 또는 `mainClock.autoAdvance = true`가 필요하다고 가정하라.

---

## 무엇을 테스트할 것인가 (그리고 무엇을 테스트하지 **말아야** 하는가)

**하지 마라:**

- 모든 무상태(stateless) 컴포넌트에 대해 개별적으로 UI 테스트를 작성하는 것. 컴포넌트가 상태를 받고 액션을 내보낸다면, 모든 시각적 변형을 스냅샷 테스트하는 것은 회귀를 잡지 못하면서 노이즈만 더한다. 무상태 컴포넌트는 테스트가 아니라 프리뷰에 속한다.
- ViewModel에 있는 로직(상태 전환, 오류 매핑)을 다시 테스트하는 것. 그것은 `android-unit-testing`의 영역이다.

**하라:**

- 실제 ViewModel과 함께 **화면 동작**을 테스트하라: 상태 기반 UI 변화, 액션 디스패치, 오류 / 로딩 / 빈 상태, 프로세스 종료 후 복원.
- **기능 E2E**를 테스트하라: 내비게이션을 거치는 완전한 정상 경로(happy path) + 최소 하나의 현실적인 실패 경로(네트워크 오류, 검증 거부).

---

## UI 테스트 케이스를 열거하는 방법

같은 규율이다. 모든 화면이나 흐름에 대해 물어라:

> **"이 사용자 흐름은 어떻게 깨질 수 있는가?"**

기본 체크리스트:

- 빈 상태, 로딩 상태, 오류 상태, 재시도 경로.
- 흐름 도중의 네트워크 실패.
- 빠른 더블 클릭(디바운싱 / 제출 버튼의 비활성 상태).
- 흐름 도중의 뒤로 가기 내비게이션.
- 구성 변경(회전) 시 상태 유지.
- `SavedStateHandle`을 통한 프로세스 종료 후 복원.
- 접근성(모든 상호작용 노드에 `contentDescription`이나 보이는 텍스트가 있음).
- RTL 레이아웃, 단 화면에 의미 있는 방향성 레이아웃이 있을 때만.
- 긴 콘텐츠(오버플로, 스크롤, 말줄임).

다음으로 떠올릴 수 있는 실패 모드가 이미 다룬 것을 다시 테스트하게 될 때 멈춰라.

---

## 노드 선택 — 텍스트 > content description > 테스트 태그

UI 노드는 항상 이 우선순위로 선택하라:

1. **`onNodeWithText(...)`** — 사용자에게 보이는 텍스트를 표시하는 모든 노드(버튼, 라벨, 오류 메시지).
2. **`onNodeWithContentDescription(...)`** — 보이는 텍스트는 없지만 접근성 라벨이 있는 노드(아이콘 버튼, 이미지 전용 노드, 라벨이 `Modifier.semantics { contentDescription = ... }`에 있는 필드).
3. **`onNodeWithTag(...)`** — **최후의 수단**, 텍스트와 content description 어느 것으로도 노드를 고유하게 지정할 수 없을 때만. 순전히 테스트를 위해 프로덕션 코드에 `Modifier.testTag(...)`를 추가하는 것은 허용되지만 드물어야 한다. 그것에 손이 간다면, 왜 text/contentDescription이 통하지 않는지 간단히 정당화하라.

이 순서인 이유: 텍스트와 content description은 실제 제품 속성이다 — 사용자와 접근성 서비스에 그대로 전달된다. 이것들을 사용하는 테스트는 접근성 검사 역할도 겸하며, UX가 올바른 한 계속 올바르게 유지된다. 테스트 태그는 테스트 전용이고, 업데이트를 잊기 쉬우며, 사용자에게 아무런 이점도 주지 않는다.

### 하드코딩된 텍스트가 아니라 문자열 리소스를 사용하라

프로덕션에서 표시되는 텍스트가 `stringResource(R.string.…)`에서 온다면, **테스트도 같은 리소스를 읽어야 한다**. 리터럴을 복제하지 마라:

```kotlin
// ❌ Bad — string drifts on translation/copy edits.
composeTestRule.onNodeWithText("Sign in").performClick()

// ✅ Good — single source of truth.
val signIn = composeTestRule.activity.getString(R.string.login_sign_in)
composeTestRule.onNodeWithText(signIn).performClick()
```

`composeTestRule.activity`는 `createAndroidComposeRule<ComponentActivity>()`의 호스트 `ComponentActivity`다. `.getString(...)`은 테스트 런타임의 로케일을 기준으로 해석된다.

같은 규칙이 `onNodeWithContentDescription(...)`에도 적용된다 — 리소스를 읽어라, 하드코딩하지 마라.

### 결정 흐름

| 프로덕션 코드가 보여주는 것… | 사용 |
|---|---|
| 문자열 리소스에서 온 보이는 텍스트 | `onNodeWithText(activity.getString(R.string.x))` |
| 인라인으로 하드코딩된 보이는 텍스트 | `onNodeWithText("…")` (그리고 문자열 리소스로 추출하는 것을 고려하라) |
| 텍스트는 없지만 `contentDescription`이 있음 | `onNodeWithContentDescription(activity.getString(R.string.x))` |
| 둘 다 없고, 노드를 정말로 식별할 수 없음 | 프로덕션에 `Modifier.testTag("login_email_field")`를 추가하고, `onNodeWithTag(...)`로 선택하라 |

---

## UI + 실제 ViewModel

```kotlin
class LoginScreenTest {

    @get:Rule
    val composeTestRule = createAndroidComposeRule<ComponentActivity>()

    private lateinit var fakeAuthRepository: FakeAuthRepository
    private lateinit var viewModel: LoginViewModel

    @Before
    fun setUp() {
        fakeAuthRepository = FakeAuthRepository()
        viewModel = LoginViewModel(
            authRepository = fakeAuthRepository,
            savedStateHandle = SavedStateHandle()
        )
    }

    private fun string(@StringRes id: Int) = composeTestRule.activity.getString(id)

    @Test
    fun 올바른_자격_증명을_제출하면_홈으로_이동한다() {
        composeTestRule.setContent {
            LoginScreen(viewModel = viewModel, onLoggedIn = { /* assert via flag */ })
        }

        // Email field uses Modifier.semantics { contentDescription = … } in production.
        composeTestRule.onNodeWithContentDescription(string(R.string.login_email_label))
            .performTextInput("user@pl.com")
        composeTestRule.onNodeWithContentDescription(string(R.string.login_password_label))
            .performTextInput("correctHorseBatteryStaple")
        composeTestRule.onNodeWithText(string(R.string.login_sign_in)).performClick()

        composeTestRule.mainClock.advanceTimeBy(2_000)
        composeTestRule.onNodeWithText(string(R.string.home_welcome_title)).assertIsDisplayed()
    }

    @Test
    fun 잘못된_비밀번호를_제출하면_오류_메시지를_표시한다() {
        fakeAuthRepository.shouldReturnError = true

        composeTestRule.setContent { LoginScreen(viewModel = viewModel, onLoggedIn = {}) }

        composeTestRule.onNodeWithText(string(R.string.login_sign_in)).performClick()
        composeTestRule.mainClock.advanceTimeBy(2_000)

        composeTestRule.onNodeWithText(string(R.string.login_error_wrong_password))
            .assertIsDisplayed()
    }
}
```

ViewModel은 실제이고, 리포지토리는 디바이스 경계에서 페이크로 대체되며, 화면은 실제 입력 디스패치를 통해 실행된다.

---

## 기능 E2E

완전한 기능 흐름이라면, 전체 기능 그래프를 연결하고 디바이스 경계에서만 페이크를 사용하라:

```kotlin
@Test
fun 로그인하면_서버에서_받은_노트가_보인다() {
    val mockEngine = MockEngine { request ->
        when (request.url.encodedPath) {
            "/login" -> respond("""{"token":"abc"}""", HttpStatusCode.OK)
            "/notes" -> respond("""[{"id":"1","title":"Hello"}]""", HttpStatusCode.OK)
            else -> respond("", HttpStatusCode.NotFound)
        }
    }
    val featureGraph = LoginFeatureTestGraph(
        mockEngine = mockEngine,
        database = Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java).build()
    )

    composeTestRule.setContent {
        LoginFeatureRoot(graph = featureGraph)
    }

    val activity = composeTestRule.activity
    composeTestRule.onNodeWithContentDescription(activity.getString(R.string.login_email_label))
        .performTextInput("user@pl.com")
    composeTestRule.onNodeWithContentDescription(activity.getString(R.string.login_password_label))
        .performTextInput("hunter2")
    composeTestRule.onNodeWithText(activity.getString(R.string.login_sign_in)).performClick()
    composeTestRule.mainClock.advanceTimeBy(3_000)

    composeTestRule.onNodeWithText("Hello").assertIsDisplayed()
}
```

기능당 정상 경로 하나와 현실적인 실패 경로들을 유지하라. E2E 테스트는 느리다 — 이 수준에서 단위 수준의 커버리지를 다시 하지 마라.

---

## Robot 패턴 (E2E 전용)

E2E 흐름에 테스트 케이스가 3개 이상 있거나, 여러 테스트가 같은 다단계 setup/단언을 공유할 때, Robot 패턴을 사용하여 UI 상호작용을 캡슐화하라. 단일 화면 UI+VM 통합 테스트에는 사용하지 마라 — 거기서는 보일러플레이트가 그만한 가치가 없다.

```kotlin
class LoginRobot(private val composeTestRule: ComposeContentTestRule) {

    private val activity get() = composeTestRule.activity
    private fun string(@StringRes id: Int) = activity.getString(id)

    fun setContent(graph: LoginFeatureTestGraph) = apply {
        composeTestRule.setContent { LoginFeatureRoot(graph = graph) }
    }

    fun enterCredentials(email: String, password: String) = apply {
        composeTestRule.onNodeWithContentDescription(string(R.string.login_email_label))
            .performTextInput(email)
        composeTestRule.onNodeWithContentDescription(string(R.string.login_password_label))
            .performTextInput(password)
    }

    fun submit() = apply {
        composeTestRule.onNodeWithText(string(R.string.login_sign_in)).performClick()
        composeTestRule.mainClock.advanceTimeBy(2_000)
    }

    fun assertOnNotesScreen() = apply {
        composeTestRule.onNodeWithText(string(R.string.notes_screen_title)).assertIsDisplayed()
    }

    fun assertWrongPasswordErrorVisible() = apply {
        composeTestRule.onNodeWithText(string(R.string.login_error_wrong_password))
            .assertIsDisplayed()
    }
}
```

각 메서드는 `apply { … }`를 반환하므로 호출을 체이닝할 수 있다:

```kotlin
@Test
fun 로그인하면_노트_화면으로_이동한다() {
    LoginRobot(composeTestRule)
        .setContent(graph)
        .enterCredentials("user@pl.com", "hunter2")
        .submit()
        .assertOnNotesScreen()
}
```

---

## 동기화 헬퍼 — 언제 무엇을 사용하는가

| 헬퍼 | 사용하는 경우 |
|---|---|
| `composeTestRule.waitForIdle()` | 동기적인 리컴포지션 / 애니메이션이 안정되어야 할 때. 비용이 적다. |
| `composeTestRule.mainClock.advanceTimeBy(ms)` | 실행된 코루틴 / 애니메이션이 있는 Compose 1.11.0+. 1.11 이후 가장 흔한 헬퍼. |
| `composeTestRule.mainClock.autoAdvance = true` | 테스트 전체가 타이밍 기반이고 정확한 틱은 신경 쓰지 않을 때. |
| `composeTestRule.waitUntil(timeoutMillis = …) { … }` | 실제 비동기 소스가 구동하는 조건을 기다릴 때(드묾, 직접 제어하는 페이크를 선호하라). |

`Thread.sleep`이나 `Espresso.onIdle()`에 절대 손대지 마라 — 이것들은 Compose 시계와 통합되지 않는다.

---

## 여기서 뮤테이션 테스트는 선택 사항이다

`kotlin-mutation-testing`은 원칙적으로 UI 테스트에서도 동작하지만, 실행할 때마다 디바이스 부팅과 전체 계측 테스트 주기의 비용이 든다. 자동으로 적용하지 마라.

E2E 스위트가 가치가 높은 흐름(인증, 결제)을 다루고 단언이 실제로 계약을 실행하는지 기본 점검을 원할 때만 사용하라.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 일 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| Compose 1.11.0+에서 `mainClock.advanceTimeBy(...)`를 잊음 | 항상 Compose 버전을 확인하라. 컴포지션 안에서 코루틴이 실행될 때는 시계를 진행시켜라. |
| `Thread.sleep(...)` | `mainClock.advanceTimeBy(...)` 또는 `waitForIdle()`. |
| `onNodeWithTag(...)`부터 손댐 | 먼저 `onNodeWithText(...)`나 `onNodeWithContentDescription(...)`를 사용하라. 테스트 태그는 최후의 수단이다. |
| 프로덕션 텍스트가 `stringResource(R.string.x)`에서 오는데 리터럴을 하드코딩 | `composeTestRule.activity.getString(R.string.x)`로 같은 리소스를 읽어라. 단일 진실 공급원. |
| 나중에 테스트에 필요할 "혹시 몰라서" 프로덕션에 `Modifier.testTag(...)`를 추가 | text/contentDescription으로 노드를 정말로 식별할 수 없을 때만 태그를 추가하라. |
| 무상태 컴포넌트의 모든 시각적 변형을 스냅샷 테스트 | 프리뷰로 옮겨라. UI 테스트는 동작을 위한 것이다. |
| 기능 전체를 구동하는 단일 거대 테스트 | 동작당 테스트 하나. E2E는 정상 경로 + 현실적인 실패를 다룬다. |
| Robolectric / `createComposeRule()` JVM | 항상 `createAndroidComposeRule<ComponentActivity>()`를 통한 계측. |
| 시계 진행 없이 중간 UI 상태를 단언 | 먼저 동기화하고, 그다음 단언하라. |
| UI를 통해 ViewModel 로직을 다시 테스트 | `android-unit-testing`으로 옮겨라. UI 테스트는 UI가 상태를 반영하는지 검증한다. |
