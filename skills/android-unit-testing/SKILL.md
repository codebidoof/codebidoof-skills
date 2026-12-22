---
name: android-unit-testing
description: |
  Android 단위 테스트 - JUnit5, AssertK, Turbine, 목(mock)보다 페이크(fake) 우선, UnconfinedTestDispatcher, SavedStateHandle, 디스패처 주입, 엣지 케이스의 철저한 열거, 그리고 선택적인 kotlin-mutation-testing 패스(명시적으로 요청된 경우에만 실행). 단위 테스트는 전적으로 프로세스 내부, 메모리 안에서 실행되며 I/O가 전혀 없다 - 디스크, 네트워크, 데이터베이스, 실제 시계, 실제 동시성이 없다. 그 경계를 넘지 않는 한 여러 실제 클래스를 함께 연결할 수 있다. ViewModel, validator, mapper, UseCase, formatter, reducer 또는 모든 순수 로직 단위에 대한 테스트를 작성하거나 리뷰할 때 언제든 이 스킬을 사용한다. 다음과 같은 문구에서 트리거한다: "단위 테스트", "ViewModel 테스트해 줘", "이 로직 테스트해 줘", "페이크 Repository", "Turbine", "UnconfinedTestDispatcher", "runTest", "JUnit5", "검증기 테스트해 줘", "매퍼 테스트해 줘", "유스케이스 테스트해 줘".
---

# Android 단위 테스트

## 단위 테스트란 무엇인가(명확한 정의)

단위 테스트는:

- 전적으로 프로세스 내부, 메모리 안에서 실행된다.
- **I/O를 전혀 하지 않는다** — 디스크, 네트워크, 데이터베이스, 실제 시스템 시계(페이크 `Clock`을 사용하라), 실제 동시성 프리미티브가 없다.
- 다른 모든 테스트와 독립적이며 밀리초 단위로 실행된다.
- 편한 만큼 많은 실제 클래스를 함께 연결할 수 있다. **단, 그중 어느 것도 그 경계를 넘지 않아야 한다**.

예:

- ✅ `LoginViewModel` + 실제 `LoginValidator` + 실제 `EmailNormalizer` + 페이크 `AuthRepository` → 단위.
- ❌ `LoginViewModel` + `MockWebServer` 위의 실제 `AuthRepository` → 통합(네트워크 경계).
- ❌ `UserDao` + 인메모리 Room → 통합(실제 SQLite 엔진).

### 다른 스킬로 전환해야 할 때

- 테스트가 I/O / 프로세스 / 외부 상태 경계를 넘는다(Room, MockWebServer, 실제 `Clock`, 파일 시스템, WorkManager) → **android-integration-testing**을 사용하라.
- 테스트가 기기에서 Compose UI를 실행한다 → **android-ui-testing**을 사용하라.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | JUnit5 |
| 단언 | AssertK |
| Flow / StateFlow | Turbine |
| 코루틴 | `kotlinx-coroutines-test` + `UnconfinedTestDispatcher` |

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 동작을 설명하는 백틱 문장으로 써라: `` `노트를 클릭하면 NavigateToDetail 이벤트를 방출한다` ``.
- `androidTest/`에서 실행되는 [계측 단위 테스트](#계측-단위-테스트도-여전히-단위-테스트다)는 이름에 공백을 쓸 수 없다. 단어를 밑줄로 이어라: `잘못된_Uri는_null을_반환한다`.
- `@DisplayName`에만 한국어를 쓰고 메서드명을 영어로 두지 마라. 메서드명 자체가 한국어여야 한다.
- 코드 식별자와 고유 명칭(`NavigateToDetail`, `Uri`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

---

## 단위의 테스트 케이스를 열거하는 방법

단위 테스트 스위트는 공개 계약을 바꾸지 않고 단위를 망가뜨릴 다른 방법을 더 이상 댈 수 없을 때 **완전하다**. 정상 경로(happy path)에서 멈추지 마라.

절차:

1. 단위의 **공개 표면**을 나열하라 — 모든 `fun`, 관찰 가능한 모든 상태 필드, 방출되는 모든 이벤트, 모든 반환값 분기.
2. 관찰 가능한 모든 동작에 대해 다음을 물어라:

   > **"이 동작을 어떻게 망가뜨릴 수 있을까?"**

   댈 수 있는 파괴 벡터(break vector)마다 테스트를 작성하라.
3. 모든 단위에 대해 다음 기본 체크리스트를 훑어라:

   - 빈 입력.
   - 단일 요소 입력.
   - 큰 / 반복되는 입력.
   - Null / 선택적 필드, 기본값.
   - 모든 협력자의 각 오류 분기(성공, 모든 `DataError`, 예외).
   - 단위가 이미 바쁜 동안 디스패치된 Action(로딩 중, 진행 중인 네트워크 요청, 디바운스 구간).
   - 멱등성: 같은 Action을 연속으로 두 번.
   - 로딩 → 성공 → 실패 전환을 모든 순서로.
   - 프로세스 종료 후 `SavedStateHandle`로부터의 상태 복원.
   - 모든 숫자 / 범위 로직의 경계값(0, 1, max, max+1, 음수).
4. 다음에 댈 수 있는 테스트가 이미 다룬 것을 다시 테스트하는 것일 때만 멈춰라.

올바른 지점에서 멈췄음을 증명하고 싶다면, 선택적인 뮤테이션 테스트 패스([선택적 검증](#선택적-검증--뮤테이션-테스트) 참고)가 가장 강력한 확인 수단이다 — 사용자가 명시적으로 요청할 때 실행하라.

---

## ViewModel 테스트 설정

```kotlin
class NoteListViewModelTest {
    private val testDispatcher = UnconfinedTestDispatcher()

    @BeforeEach
    fun setUp() {
        Dispatchers.setMain(testDispatcher)
    }

    @AfterEach
    fun tearDown() {
        Dispatchers.resetMain()
    }
}
```

`UnconfinedTestDispatcher`는 코루틴을 즉시 인라인으로 실행한다 — 매 Action 후에 `advanceUntilIdle()`을 호출할 필요가 없다.

---

## Turbine으로 상태 테스트하기

```kotlin
@Test
fun `노트를 불러오면 로딩 상태 다음에 노트 목록을 방출한다`() = runTest {
    val repo = FakeNoteRepository().apply {
        notes = listOf(Note("1", "Hello"))
    }
    val viewModel = NoteListViewModel(repo)

    viewModel.state.test {
        assertThat(awaitItem().notes).isEmpty()
        viewModel.onAction(NoteListAction.OnRefreshClick)
        assertThat(awaitItem().isLoading).isTrue()
        val loaded = awaitItem()
        assertThat(loaded.isLoading).isFalse()
        assertThat(loaded.notes).hasSize(1)
    }
}
```

---

## 이벤트 테스트하기(일회성 부수 효과)

```kotlin
@Test
fun `노트를 클릭하면 NavigateToDetail 이벤트를 방출한다`() = runTest {
    val viewModel = NoteListViewModel(FakeNoteRepository())

    viewModel.events.test {
        viewModel.onAction(NoteListAction.OnNoteClick("123"))
        assertThat(awaitItem()).isEqualTo(NoteListEvent.NavigateToDetail("123"))
    }
}
```

---

## 목보다 페이크

Repository, DataSource, 서비스 협력자에는 **항상** **페이크**를 우선하라. 페이크가 불가능할 때만 목을 사용하라(예: 상속할 수 없는 final 프레임워크 클래스. 그 경우에도 직접 제어하는 얇은 래퍼를 우선하라).

페이크는 실제 인터페이스를 동작하는 인메모리 구현이다:

```kotlin
class FakeNoteRepository : NoteRepository {

    var notes = listOf<Note>()
    var shouldReturnError = false

    override suspend fun getNotes(): Result<List<Note>, DataError.Local> {
        return if (shouldReturnError) Result.Error(DataError.Local.UNKNOWN)
        else Result.Success(notes)
    }

    override suspend fun insertNote(note: Note): EmptyResult<DataError.Local> {
        notes = notes + note
        return Result.Success(Unit)
    }
}
```

페이크가 나은 이유:

- 테스트가 호출 패턴이 아니라 **동작**(최종 상태, 방출된 값)을 단언한다.
- 프로덕션 인터페이스를 리팩터링하면 페이크가 컴파일되지 않으므로 테스트가 조용히 깨지지 않는다.
- 페이크 하나로 수십 개의 테스트를 지원한다. 목은 보통 테스트마다 설정을 중복한다.

목(MockK)은 다음 경우에만 허용된다:

- 협력자가 상속할 수 없고 직접 소유하지 않은 final 프레임워크 클래스다.
- 관찰 가능한 결과가 없는 부수 효과를 검증한다(드물다 — 이에 대해서는 반대 의견을 제시하라).

---

## 단위는 단일 클래스가 아니다

"단위"는 단일 파일이 아니라 **논리적 동작의 단위**다. `LoginViewModel`의 단위 테스트는 실제 `LoginValidator`, 실제 `EmailNormalizer`, 실제 `PasswordRulesProvider`를 인스턴스화할 수 있다 — 이들은 모두 순수 로직이며 단위 테스트 경계 안에 머문다. 상상 속의 "테스트당 클래스 하나"라는 순수성 규칙을 만족시키려고 페이크를 추출하지 마라.

경험칙: 협력자가 순수 로직이고 생성 비용이 싸다면 **실제 것을 사용하라**. I/O 경계를 넘는 협력자만 페이크로 만들어라.

---

## 계측 단위 테스트도 여전히 단위 테스트다

클래스가 Android 프레임워크 타입을 필요로 하지만 **I/O를 전혀 하지 않는다면**(예: `Uri` 파싱을 감싼 순수 헬퍼), `androidTest/` 아래에 두어도 이 스킬의 정의에 따라 여전히 단위 테스트다. shadow나 래퍼를 추가해 억지로 JVM에서 돌리려 하지 마라 — 계측 테스트로 실행하라.

이는 드물다. 대부분의 진짜 단위는 JVM 전용이다. 하지만 단위가 정말로 Android를 필요로 한다면 계측 단위 테스트도 괜찮다.

---

## 테스트에서의 SavedStateHandle

맵으로 직접 인스턴스화하라 — 목을 쓰지 마라:

```kotlin
val savedStateHandle = SavedStateHandle(mapOf("noteId" to "123"))
val viewModel = NoteEditorViewModel(savedStateHandle, FakeNoteRepository())
```

프로세스 종료 후 상태 복원을 검증하려면 handle에 값을 설정하고, ViewModel을 생성한 뒤, 복원된 상태를 단언하라.

---

## 디스패처를 주입해야 할 때

다음 **두 가지가 모두** 참일 때만 클래스에 `CoroutineDispatcher`를 주입하라:

1. 클래스가 Main이 아닌 디스패처로 디스패치한다(예: `withContext(Dispatchers.IO) { … }`).
2. 클래스가 직접 단위 테스트된다.

`viewModelScope`만 사용하는 ViewModel은 주입된 디스패처가 **필요 없다** — `Dispatchers.setMain()`이 이를 처리한다.

ViewModel이 아닌 클래스가 `withContext(Dispatchers.IO)`를 사용하고 단위 테스트된다면 주입하라:

```kotlin
class ImageEncoder(private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun encode(bytes: ByteArray): String = withContext(ioDispatcher) { … }
}

// In test:
val encoder = ImageEncoder(ioDispatcher = UnconfinedTestDispatcher())
```

---

## 선택적 검증 — 뮤테이션 테스트

클래스의 `@Test` 메서드가 작성되고 통과하면, 뮤테이션 테스트 패스는 [테스트 케이스를 열거하는 방법](#단위의-테스트-케이스를-열거하는-방법)에 따른 스위트가 실제로 완전한지 증명하는 가장 강력한 방법이다 — 프로덕션 코드를 망가뜨리고 스위트가 그 파손을 잡아내는지 확인한다. 이는 **자동으로 실행되지 않는다**: 사용자가 명시적으로 뮤테이션 테스트를 요청할 때만(또는 더 깊은 신뢰도 확인이 필요하고 사용자가 동의할 때) 테스트 클래스에 대해 `kotlin-mutation-testing` 스킬을 호출하라. 일반적인 단위 테스트 작성에는 필요하지 않다.

실행할 때는:

1. 테스트가 실행하는 프로덕션 파일이 git에서 깨끗한 상태인지 확인하라(`kotlin-mutation-testing`은 안전한 복원을 위해 이를 요구한다).
2. 테스트 클래스에 대해 `kotlin-mutation-testing`을 처음부터 끝까지 실행하라.
3. 보고서의 모든 **살아남은(survived)** 뮤테이션에 대해:
   - "why the test missed it" 줄을 읽어라.
   - 해당 뮤테이션이 이제 잡히도록 문제가 된 테스트를 수정하거나, 그 파괴 벡터를 잡아내는 새 테스트를 추가하라.
4. 모든 뮤테이션이 잡힐 때까지(또는 그 스킬의 규칙에 따라 올바르게 건너뛸 때까지) 수정한 테스트에 대해서만 `kotlin-mutation-testing`을 다시 실행하라.
5. 사용자에게 보고하라: 첫 패스에서 건강했던 테스트, 수정이 필요했던 테스트, 그리고 수정이 무엇을 다루었는지.

뮤테이션이 변경하는 프로덕션 동작이 공개 API를 통해 관찰 가능하지 않아서 살아남았다면, 대개 답은 테스트를 느슨하게 하는 것이 아니라 단위에 새로운 공개 관찰 지점이 필요하다는 것이다.

---

## 안티패턴

| 안티패턴 | 대신 할 일 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| 목의 `verify { … }` 호출 패턴에 대해 단언 | 페이크를 사용하고 결과 상태나 방출값에 대해 단언하라. |
| 테스트에서 `delay()` 또는 `Thread.sleep()` 사용 | `UnconfinedTestDispatcher`와 Turbine을 사용하라. |
| 두 `@Test` 메서드가 테스트 클래스의 가변 상태를 공유 | 상태를 각 테스트의 지역 변수로 두거나 `@BeforeEach`에서 초기화하라. |
| 테스트 대상 프로덕션 코드에 실제 `Dispatchers.IO` / `Default`가 도달 | [디스패처를 주입해야 할 때](#디스패처를-주입해야-할-때)에 따라 테스트 디스패처를 주입하라. |
| 페이크가 예외를 조용히 삼키고 성공을 반환 | 페이크는 실제 실패 모드를 반영해야 한다. `shouldReturnError` 토글을 노출하라. |
| 리플렉션으로 private 필드를 테스트 | 공개 표면을 통해 테스트하라. 동작이 관찰 가능하지 않다면 테스트가 있어서는 안 된다. |
| 테스트 스위트를 정상 경로에서 멈춤 | 완료를 선언하기 전에 [엣지 케이스 체크리스트](#단위의-테스트-케이스를-열거하는-방법)를 훑어라. 뮤테이션 패스는 요청 시 수행하는 선택적인 더 깊은 확인이다. |
