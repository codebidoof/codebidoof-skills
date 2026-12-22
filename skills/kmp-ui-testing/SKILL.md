---
name: kmp-ui-testing
description: |
  Kotlin Multiplatform(Android + iOS)용 Compose Multiplatform UI 테스트 - runComposeUiTest를 통해 commonTest에 작성한 공유 테스트를 iOS 시뮬레이터와 Android 기기 테스트로 실행한다(Robolectric 없음, 호스트 JVM Compose 런타임 없음). UI+실제 ViewModel 통합 테스트, 기능 전체 E2E 테스트, E2E 스위트를 위한 Robot 패턴, 그리고 Compose 1.11.0에서 dispatcher가 UnconfinedTestDispatcher에서 StandardTestDispatcher로 바뀐 변경 사항(LaunchedEffect, produceState, rememberCoroutineScope 안에서 코루틴이 실행될 때 명시적인 advanceUntilIdle / mainClock 진행이 필요하다)을 다룬다. 실제 기기, 에뮬레이터, iOS 시뮬레이터에서 Compose UI를 실행하는 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "UI 테스트", "Compose 테스트", "runComposeUiTest", "ComposeUiTest", "화면 테스트해 줘", "E2E 테스트", "feature 테스트", "Robot 패턴", "내비게이션 흐름 테스트해 줘", "계측 UI 테스트", "기기 테스트", "LaunchedEffect 테스트해 줘" 같은 문구에서 트리거된다.
---

# KMP UI 테스트

## UI 테스트란 무엇인가 (명확한 정의)

UI 테스트는:

- `commonTest`에 한 번 작성하고, `runComposeUiTest { }`를 통해 **실제 기기, 에뮬레이터, 또는 iOS 시뮬레이터**에서 Compose Multiplatform UI를 실행한다.
- 컴포넌트의 존재가 아니라 **동작**을 테스트한다.
- 두 가지 형태가 있다:
  - **UI + 실제 ViewModel** — UI 레이어 통합. 화면은 실제 ViewModel에 연결되고, ViewModel의 I/O 협력 객체는 기기 경계에서 페이크(fake)나 대역으로 대체된다.
  - **기능 E2E** — 기능 그래프 전체(실제 VM, 실제 도메인, 실제 데이터 레이어)를 연결하고, 기기 경계에서만 `MockEngine` / 페이크 `Clock`을 쓴다. 완전한 사용자 흐름을 처음부터 끝까지 구동한다.

### 다른 스킬로 전환해야 할 때

- Compose UI가 관여하지 않는 순수 로직 테스트 → **kmp-unit-testing**을 사용한다.
- UI를 렌더링하지 않는 다중 레이어 테스트(예: Repository + Room + MockEngine) → **kmp-integration-testing**을 사용한다.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | `kotlin.test` (`@Test`, `@BeforeTest`, `@AfterTest`) — 공유 테스트에는 JUnit4 rule이 없다 |
| Compose UI 테스트 | `commonTest`의 `org.jetbrains.compose.ui:ui-test` |
| 테스트 진입점 | `runComposeUiTest { }` (`@OptIn(ExperimentalTestApi::class)`) — `createAndroidComposeRule`을 대체한다 |
| 단언 | AssertK |
| 네트워크 경계 | Ktor `MockEngine` (E2E를 위해 실제 데이터 레이어를 연결할 때만) |
| 저장소 경계 | `BundledSQLiteDriver`를 사용한 인메모리 Room (E2E에서만) |
| 러너 | iOS 시뮬레이터(`iosSimulatorArm64Test`) + Android 기기 테스트(`connectedAndroidDeviceTest`, `AndroidJUnitRunner`) |

Android 기기 테스트 설정(모듈당 한 번, convention plugin에서 — **kmp-module-structure** 참고): `commonTest`가 기기 테스트에 컴파일되도록 `withDeviceTestBuilder { sourceSetTreeName = "test" }`로 기기 테스트를 활성화하고, `instrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"`를 설정하고, `androidDeviceTest` 의존성에 `androidx.compose.ui:ui-test-junit4-android` + `androidx.compose.ui:ui-test-manifest`를 추가한다. iOS는 추가 설정이 필요 없다.

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 이 테스트들은 Android 기기에서 실행되므로 이름에 공백을 쓸 수 없다. 백틱 문장 대신 단어를 밑줄로 이어라: `잘못된_비밀번호를_제출하면_오류_메시지를_표시한다`.
- 코드 식별자와 고유 명칭(`ViewModel`, `Snackbar`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, Robot, 페이크의 이름은 영어로 유지하라.

---

## 기기와 시뮬레이터에서만 — Robolectric 없음, 호스트 JVM Compose 없음

모든 UI 테스트는 `commonTest`에 두고 **실제 Android 기기/에뮬레이터와 iOS 시뮬레이터에서** 실행한다. 두 가지는 명시적으로 배제한다:

- **Robolectric** — 프레임워크를 딱 오해를 부를 만큼만 흉내 낸다. 기기 밖에서의 동작은 UI에 중요한 미묘한 방식으로 기기에서의 동작과 달라진다.
- **호스트 JVM에서 UI 테스트 실행**(`testAndroidHostTest`, 또는 데스크톱 JVM 타깃) — 실제 Android나 iOS 없이 Compose 런타임을 실행한다. 실제 레이아웃, 실제 입력 디스패치, 실제 생명주기를 건너뛴다. 사용하지 마라.

항상 다음과 같이 하라:

```kotlin
@OptIn(ExperimentalTestApi::class)
class LoginScreenUiTest {

    @Test
    fun 어떤_동작을_한다() = runComposeUiTest {
        setContent { /* screen under test */ }
        // onNodeWithText(...), mainClock, waitForIdle() are available on `this`
    }
}
```

`createAndroidComposeRule` / `createComposeRule`와 `@get:Rule`은 JUnit4/Android 전용이며 `commonTest`에는 존재하지 않는다.

### UI 테스트를 호스트 JVM에서 제외하기

`commonTest`는 Android 호스트 테스트 실행에도 컴파일된다. UI 테스트가 그곳에서 실행되지 않게 하려면:

- **모든 UI 테스트 클래스 이름을 `*UiTest`로 지어라.** convention plugin이 그 패턴을 호스트 테스트 태스크에서 제외한다:
  ```kotlin
  tasks.withType<Test>().configureEach {
      filter {
          excludeTestsMatching("*UiTest")
          isFailOnNoMatchingTests = false
      }
  }
  ```
  `Test` 태스크는 JVM 호스트 테스트뿐이다 — Android 기기 테스트와 iOS 테스트는 영향을 받지 않는다.
- **테스트 메서드 이름에 공백이 들어가면 안 된다.** 백틱으로 감싼 이름은 Android 기기에서 실패한다. [한국어 단어를 밑줄로 이어라](#테스트-이름--반드시-한국어로).

| 실행 대상 | 명령 |
|---|---|
| iOS 시뮬레이터 | `./gradlew :feature:auth:presentation:iosSimulatorArm64Test` |
| Android 기기/에뮬레이터 | `./gradlew :feature:auth:presentation:connectedAndroidDeviceTest` |

UI 테스트는 **둘 다**에서 통과해야 완료된 것이다.

---

## Compose 버전별 dispatcher 규칙 — 함정

Compose를 업그레이드한 뒤 UI 테스트가 조용히 멈추거나 거짓으로 통과하는 가장 흔한 이유가 바로 이것이다. `LaunchedEffect`, `produceState`, `rememberCoroutineScope`를 건드리는 테스트를 작성하기 전에 이 섹션을 읽어라.

### 1단계 — 프로젝트의 Compose 버전 확인

`libs.versions.toml`에서 `compose-multiplatform` 버전(`org.jetbrains.compose` 플러그인)을 확인한다. Compose Multiplatform 버전은 기반이 되는 Jetpack Compose UI 버전을 따라간다. 동작은 **Compose UI 1.11.0** — 즉 Compose Multiplatform 1.11.0 — 에서 바뀐다.

### Compose 1.11.0+ — `StandardTestDispatcher`가 기본값

Compose UI 테스트 환경의 내부 dispatcher가 `UnconfinedTestDispatcher`에서 `StandardTestDispatcher`로 바뀌었다. **컴포지션 안에서 launch된 코루틴은 자동으로 실행되지 않는다.** 테스트는 명시적으로 시계를 진행시키거나 idle 상태를 기다려야 한다:

```kotlin
@Test
fun 로그인에_실패하면_오류를_표시한다_compose1_11() = runComposeUiTest {
    setContent {
        LoginScreen(viewModel = viewModel)
    }

    onNodeWithText("Sign in").performClick()

    // The LaunchedEffect that observes ViewModel events does NOT advance on its own.
    mainClock.advanceTimeBy(1_000)
    // or:
    waitForIdle()
    // or, for the whole test:
    // mainClock.autoAdvance = true

    onNodeWithText("Wrong password").assertIsDisplayed()
}
```

진행을 생략하면 테스트는 `waitUntil`에서 멈추거나, 더 나쁘게는 부수 효과가 발생하기 전에 단언이 실행되어 통과해 버린다.

### Compose < 1.11.0 — `UnconfinedTestDispatcher`가 기본값

코루틴이 즉시 실행된다. 보통 `waitForIdle()`이면 충분하고, 명시적인 시계 진행은 거의 필요 없다:

```kotlin
@Test
fun 로그인에_실패하면_오류를_표시한다_compose1_11_미만() = runComposeUiTest {
    setContent { LoginScreen(viewModel = viewModel) }
    onNodeWithText("Sign in").performClick()
    waitForIdle()
    onNodeWithText("Wrong password").assertIsDisplayed()
}
```

### 경험칙

프로젝트가 Compose UI 1.11.0 이상이고 **그리고** 테스트 대상 화면이 컴포지션에서 코루틴을 launch한다면(`LaunchedEffect`, `produceState`, `rememberCoroutineScope`), 테스트에 `mainClock.advanceTimeBy(...)`나 `mainClock.autoAdvance = true`가 필요하다고 가정하라.

---

## 무엇을 테스트할 것인가 (그리고 무엇을 테스트하지 말 것인가)

**하지 마라:**

- 모든 stateless 컴포넌트마다 따로 UI 테스트를 작성하기. 컴포넌트가 상태를 받고 액션을 내보낸다면, 모든 시각적 변형을 스냅숏 테스트하는 것은 회귀를 잡지 못하면서 노이즈만 더한다. Stateless 컴포넌트는 테스트가 아니라 프리뷰의 영역이다.
- ViewModel에 있는 로직(상태 전이, 에러 매핑)을 다시 테스트하기. 그것은 `kmp-unit-testing`의 영역이다.

**하라:**

- 실제 ViewModel로 **화면 동작**을 테스트하라: 상태에 따른 UI 변화, 액션 디스패치, 에러 / 로딩 / 빈 상태, 프로세스 종료 후 복원.
- **기능 E2E**를 테스트하라: 내비게이션을 거치는 완전한 정상 경로(happy path) 하나 + 최소 하나의 현실적인 실패 경로(네트워크 에러, 유효성 검사 거부).

---

## UI 테스트 케이스를 나열하는 방법

같은 원칙을 따른다. 모든 화면이나 흐름에 대해 물어라:

> **"이 사용자 흐름은 어떻게 깨질 수 있는가?"**

기본 체크리스트:

- 빈 상태, 로딩 상태, 에러 상태, 재시도 경로.
- 흐름 중간의 네트워크 실패.
- 빠른 더블 클릭(제출 버튼의 디바운싱 / 비활성 상태).
- 흐름 중간의 뒤로 가기 내비게이션.
- 구성 변경(회전) 시 상태 보존 — Android 전용 동작이다. 중요하다면 `androidDeviceTest`의 Android 전용 테스트로 다룬다.
- `SavedStateHandle`을 통한 프로세스 종료 후 복원 — 런타임에서는 Android 전용이다. 복원 로직 자체는 `commonTest`에서 단위 테스트한다(**kmp-unit-testing**).
- iOS 전용: 콘텐츠가 노치 / 홈 인디케이터 뒤에 가려지지 않는지(safe area inset), 그리고 루트가 아닌 모든 화면에 보이는 뒤로 가기 버튼이 있는지.
- 접근성(모든 상호작용 노드에 `contentDescription`이나 보이는 텍스트가 있는지).
- RTL 레이아웃. 단, 화면에 방향이 중요한 레이아웃이 있을 때만.
- 긴 콘텐츠(오버플로, 스크롤, 잘림).

다음으로 떠올릴 수 있는 실패 모드가 이미 다룬 것을 다시 테스트하게 되면 멈춰라.

---

## 노드 선택 — 텍스트 > content description > 테스트 태그

UI 노드는 항상 다음 우선순위로 선택하라:

1. **`onNodeWithText(...)`** — 사용자에게 보이는 텍스트를 표시하는 모든 노드(버튼, 라벨, 에러 메시지).
2. **`onNodeWithContentDescription(...)`** — 보이는 텍스트는 없지만 접근성 라벨이 있는 노드(아이콘 버튼, 이미지만 있는 노드, 라벨이 `Modifier.semantics { contentDescription = ... }`에 있는 필드).
3. **`onNodeWithTag(...)`** — **최후의 수단**. 텍스트로도 content description으로도 노드를 고유하게 지정할 수 없을 때만 쓴다. 순전히 테스트를 위해 프로덕션 코드에 `Modifier.testTag(...)`를 추가하는 것은 허용되지만 드물어야 한다. 그것을 쓰려 한다면 왜 text/contentDescription으로는 안 되는지 간단히 근거를 대라.

이 순서인 이유: 텍스트와 content description은 실제 제품 속성이다 — 사용자와 접근성 서비스에 그대로 전달된다. 이것을 사용하는 테스트는 접근성 검사 역할도 겸하며, UX가 올바른 한 계속 올바르게 유지된다. 테스트 태그는 테스트에만 속하고, 업데이트를 잊기 쉬우며, 사용자에게 아무런 이점도 주지 않는다.

### 하드코딩된 텍스트가 아니라 문자열 리소스를 사용하라

표시되는 텍스트가 프로덕션에서 `stringResource(Res.string.…)`로부터 온다면, **테스트도 같은 리소스를 읽어야 한다** — 리터럴을 중복하지 마라. 공유 테스트에는 `activity.getString(...)`이 없다 — Compose Multiplatform 리소스는 suspend 함수인 `getString`으로 해석한다:

```kotlin
// commonTest helper — import org.jetbrains.compose.resources.getString
fun string(resource: StringResource, vararg args: Any): String =
    runBlocking { getString(resource, *args) }
```

```kotlin
// ❌ Bad — string drifts on translation/copy edits.
onNodeWithText("Sign in").performClick()

// ✅ Good — single source of truth.
onNodeWithText(string(Res.string.login_sign_in)).performClick()
```

`Res`는 모듈에서 생성된 리소스 클래스다. `internal`이므로 테스트는 화면과 같은 모듈에 있어야 한다. `getString`은 테스트 기기의 로케일을 기준으로 해석한다.

`onNodeWithContentDescription(...)`에도 같은 규칙이 적용된다 — 하드코딩하지 말고 리소스를 읽어라.

### 결정 흐름

| 프로덕션 코드가 보여 주는 것… | 사용할 것 |
|---|---|
| 문자열 리소스에서 온 보이는 텍스트 | `onNodeWithText(string(Res.string.x))` |
| 인라인으로 하드코딩된 보이는 텍스트 | `onNodeWithText("…")` (그리고 문자열 리소스로 추출하는 것을 고려하라) |
| 텍스트는 없지만 `contentDescription`이 있음 | `onNodeWithContentDescription(string(Res.string.x))` |
| 둘 다 없고, 노드를 정말로 식별할 수 없음 | 프로덕션에 `Modifier.testTag("login_email_field")`를 추가하고 `onNodeWithTag(...)`로 선택한다 |

---

## UI + 실제 ViewModel

```kotlin
@OptIn(ExperimentalTestApi::class)
class LoginScreenUiTest {

    private lateinit var fakeAuthRepository: FakeAuthRepository
    private lateinit var viewModel: LoginViewModel

    @BeforeTest
    fun setUp() {
        fakeAuthRepository = FakeAuthRepository()
        viewModel = LoginViewModel(
            authRepository = fakeAuthRepository,
            savedStateHandle = SavedStateHandle()
        )
    }

    @Test
    fun 올바른_자격_증명을_제출하면_홈으로_이동한다() = runComposeUiTest {
        setContent {
            LoginScreen(viewModel = viewModel, onLoggedIn = { /* assert via flag */ })
        }

        // Email field uses Modifier.semantics { contentDescription = … } in production.
        onNodeWithContentDescription(string(Res.string.login_email_label))
            .performTextInput("user@pl.com")
        onNodeWithContentDescription(string(Res.string.login_password_label))
            .performTextInput("correctHorseBatteryStaple")
        onNodeWithText(string(Res.string.login_sign_in)).performClick()

        mainClock.advanceTimeBy(2_000)
        onNodeWithText(string(Res.string.home_welcome_title)).assertIsDisplayed()
    }

    @Test
    fun 잘못된_비밀번호를_제출하면_오류_메시지를_표시한다() = runComposeUiTest {
        fakeAuthRepository.shouldReturnError = true

        setContent { LoginScreen(viewModel = viewModel, onLoggedIn = {}) }

        onNodeWithText(string(Res.string.login_sign_in)).performClick()
        mainClock.advanceTimeBy(2_000)

        onNodeWithText(string(Res.string.login_error_wrong_password))
            .assertIsDisplayed()
    }
}
```

ViewModel은 실제이고, Repository는 기기 경계에서 페이크로 대체되며, 화면은 실제 입력 디스패치를 통해 실행된다 — 동일한 테스트가 Android 기기와 iOS 시뮬레이터에서 실행된다.

---

## 기능 E2E

기능 흐름 전체를 테스트하려면 기능 그래프 전체를 연결하고 기기 경계에서만 페이크를 쓴다:

```kotlin
@Test
fun 로그인하면_서버에서_받은_노트가_보인다() = runComposeUiTest {
    val mockEngine = MockEngine { request ->
        when (request.url.encodedPath) {
            "/login" -> respond("""{"token":"abc"}""", HttpStatusCode.OK)
            "/notes" -> respond("""[{"id":"1","title":"Hello"}]""", HttpStatusCode.OK)
            else -> respond("", HttpStatusCode.NotFound)
        }
    }
    val featureGraph = LoginFeatureTestGraph(
        mockEngine = mockEngine,
        database = createTestDatabase()   // expect/actual in-memory Room — see kmp-integration-testing
    )

    setContent {
        LoginFeatureRoot(graph = featureGraph)
    }

    onNodeWithContentDescription(string(Res.string.login_email_label))
        .performTextInput("user@pl.com")
    onNodeWithContentDescription(string(Res.string.login_password_label))
        .performTextInput("hunter2")
    onNodeWithText(string(Res.string.login_sign_in)).performClick()
    mainClock.advanceTimeBy(3_000)

    onNodeWithText("Hello").assertIsDisplayed()
}
```

기능마다 정상 경로 하나와 현실적인 실패 경로들만 둔다. E2E 테스트는 느리다 — 이 수준에서 단위 수준의 커버리지를 다시 하지 마라.

---

## Robot 패턴 (E2E 전용)

E2E 흐름에 테스트 케이스가 3개 이상이거나, 여러 테스트가 같은 다단계 설정/단언을 공유할 때 Robot 패턴으로 UI 상호작용을 캡슐화한다. 단일 화면 UI+VM 통합 테스트에는 쓰지 마라 — 그곳에서는 보일러플레이트를 감수할 가치가 없다.

```kotlin
@OptIn(ExperimentalTestApi::class)
class LoginRobot(private val composeUiTest: ComposeUiTest) {

    fun setContent(graph: LoginFeatureTestGraph) = apply {
        composeUiTest.setContent { LoginFeatureRoot(graph = graph) }
    }

    fun enterCredentials(email: String, password: String) = apply {
        composeUiTest.onNodeWithContentDescription(string(Res.string.login_email_label))
            .performTextInput(email)
        composeUiTest.onNodeWithContentDescription(string(Res.string.login_password_label))
            .performTextInput(password)
    }

    fun submit() = apply {
        composeUiTest.onNodeWithText(string(Res.string.login_sign_in)).performClick()
        composeUiTest.mainClock.advanceTimeBy(2_000)
    }

    fun assertOnNotesScreen() = apply {
        composeUiTest.onNodeWithText(string(Res.string.notes_screen_title)).assertIsDisplayed()
    }

    fun assertWrongPasswordErrorVisible() = apply {
        composeUiTest.onNodeWithText(string(Res.string.login_error_wrong_password))
            .assertIsDisplayed()
    }
}
```

각 메서드는 `apply { … }`를 반환하므로 호출을 체이닝할 수 있다:

```kotlin
@Test
fun 로그인하면_노트_화면으로_이동한다() = runComposeUiTest {
    LoginRobot(this)
        .setContent(graph)
        .enterCredentials("user@pl.com", "hunter2")
        .submit()
        .assertOnNotesScreen()
}
```

---

## 동기화 헬퍼 — 언제 무엇을 쓸 것인가

| 헬퍼 | 사용할 때 |
|---|---|
| `waitForIdle()` | 동기적 리컴포지션 / 애니메이션이 안정될 때까지 기다려야 할 때. 비용이 적다. |
| `mainClock.advanceTimeBy(ms)` | Compose 1.11.0+에서 launch된 코루틴 / 애니메이션이 있을 때. 1.11 이후 가장 흔히 쓰는 헬퍼다. |
| `mainClock.autoAdvance = true` | 테스트 전체가 타이밍 기반이고 정확한 틱은 상관없을 때. |
| `waitUntil(timeoutMillis = …) { … }` | 실제 비동기 소스가 구동하는 조건을 기다릴 때(드물다. 직접 제어할 수 있는 페이크를 선호하라). |

이들은 모두 `ComposeUiTest`(`runComposeUiTest`의 리시버)의 멤버다. `Thread.sleep`이나 `Espresso.onIdle()`은 절대 쓰지 마라 — Compose 시계와 연동되지 않고 iOS에는 존재하지도 않는다.

---

## 여기서 뮤테이션 테스트는 선택적이다

`kotlin-mutation-testing`은 원칙적으로 UI 테스트에도 동작하지만, 실행할 때마다 기기/시뮬레이터 부팅과 전체 UI 테스트 사이클 비용이 든다. 자동으로 적용하지 마라.

E2E 스위트가 가치가 높은 흐름(인증, 결제)을 다루고, 단언이 실제로 계약을 검증하는지 정상 여부를 확인하고 싶을 때만 사용하라.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 것 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| Compose 1.11.0+에서 `mainClock.advanceTimeBy(...)`를 잊음 | 항상 Compose 버전을 확인하라. 컴포지션 안에서 코루틴이 실행되면 시계를 진행시켜라. |
| `Thread.sleep(...)` | `mainClock.advanceTimeBy(...)` 또는 `waitForIdle()`. |
| `onNodeWithTag(...)`부터 찾음 | `onNodeWithText(...)`나 `onNodeWithContentDescription(...)`을 먼저 사용하라. 테스트 태그는 최후의 수단이다. |
| 프로덕션 텍스트가 `stringResource(Res.string.x)`에서 오는데 리터럴을 하드코딩함 | `string(Res.string.x)`로 같은 리소스를 읽어라. 단일 진실 공급원. |
| 나중에 테스트에 필요할지도 몰라 "만일을 위해" 프로덕션에 `Modifier.testTag(...)`를 추가함 | text/contentDescription으로 노드를 정말 식별할 수 없을 때만 태그를 추가하라. |
| stateless 컴포넌트의 모든 시각적 변형을 스냅숏 테스트함 | 프리뷰로 옮겨라. UI 테스트는 동작을 위한 것이다. |
| 기능 전체를 구동하는 단일 거대 테스트 | 동작 하나당 테스트 하나. E2E는 정상 경로 + 현실적인 실패를 다룬다. |
| Robolectric / 호스트 JVM에서 UI 테스트 실행 | 항상 Android 기기와 iOS 시뮬레이터에서 `runComposeUiTest`를 사용하라. 호스트 실행이 건너뛰도록 클래스 이름을 `*UiTest`로 지어라. |
| `commonTest`에서 `createAndroidComposeRule`, `@get:Rule`, `ComponentActivity`, `R.string` 사용 | Android/JUnit4 전용이다 — `runComposeUiTest`, `kotlin.test`, `Res.string`을 사용하라. |
| UI 테스트를 Android에서만 실행함 | `iosSimulatorArm64Test`도 실행하라 — 텍스트 입력, inset, 뒤로 가기 내비게이션은 iOS에서 다르게 동작한다. |
| 시계 진행 없이 중간 UI 상태를 단언함 | 먼저 동기화하고, 그다음 단언하라. |
| UI를 통해 ViewModel 로직을 다시 테스트함 | `kmp-unit-testing`으로 옮겨라. UI 테스트는 UI가 상태를 반영하는지 검증한다. |
