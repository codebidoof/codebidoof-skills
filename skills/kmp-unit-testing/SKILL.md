---
name: kmp-unit-testing
description: |
  Kotlin Multiplatform(Android + iOS)용 단위 테스트 - 먼저 "이것을 어떻게 깨뜨릴 것인가?"라는 적대적 방법론을 적용하고, 그다음 commonTest의 kotlin.test, AssertK, Turbine, 목(mock) 대신 페이크(fake), UnconfinedTestDispatcher, SavedStateHandle, dispatcher 주입, 그리고 선택적인 kotlin-mutation-testing 패스(명시적으로 요청받았을 때만 실행)를 다룬다. 모든 스위트는 파괴 벡터(break vector) - 유니코드와 이모지 입력, 숫자 오버플로, 경계 조건, 순서 및 상태 머신 경쟁 - 를 나열하는 것으로 시작하며, 서로 겹치지 않는 별개의 테스트 각도만 남긴다. 단위 테스트는 전적으로 프로세스 안에서, 메모리 안에서, I/O 없이 실행된다 - 디스크, 네트워크, 데이터베이스, 실제 시계, 실제 동시성 모두 없다. 그 경계를 넘지 않는 한 여러 실제 클래스를 함께 연결할 수 있다. ViewModel, validator, mapper, UseCase, formatter, reducer, 또는 순수 로직 단위의 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "단위 테스트", "ViewModel 테스트해 줘", "이 로직 테스트해 줘", "페이크 Repository", "Turbine", "UnconfinedTestDispatcher", "runTest", "kotlin.test", "commonTest", "검증기 테스트해 줘", "매퍼 테스트해 줘", "유스케이스 테스트해 줘" 같은 문구에서 트리거된다.
---

# KMP 단위 테스트

## 핵심 방법론 — 코드를 깨뜨리려는 사람처럼 테스트하라

**이 스킬에서 무엇보다 먼저 이것을 읽어라. 이는 작성하는 모든 테스트, 모든 클래스와 모든 함수에 적용되며, 설정, 라이브러리, 문법에 관한 어떤 질문보다도 앞선다.**

한 단위에 대한 테스트를 하나라도 작성하기 전에 역할을 바꿔라. 너는 코드가 동작함을 보여 주는 작성자가 아니다. 이 코드를 건네받고, 그것이 틀린 답을 내거나, 크래시하거나, 멈추거나, 상태를 망가뜨리게 만들도록 돈을 받은 적대자다. 그 안에 버그가 있다고 가정하라. 너의 일은 그 버그를 드러내는 입력, 순서, 또는 협력 객체의 응답을 찾는 것이다.

아래의 모든 것은 세 가지 규칙을 따른다:

1. **적대자가 먼저다.** 테스트 코드를 작성하기 전에 파괴 벡터를 *글로* 나열하라. 정상 경로(happy path)는 출발점이 아니다 — 목록의 한 항목일 뿐이다.
2. **창의적으로 소진하라.** 뻔한 엣지 케이스는 작성자가 이미 처리한 것들이다. 버그는 아무도 상상하지 못한 경우에 산다: 이름 필드의 이모지, 래핑되는 `Int`, 거꾸로 가는 시계, 화면이 이미 넘어간 뒤에 도착하는 응답. 이것들을 의도적으로 사냥하라.
3. **테스트 하나에 각도 하나.** 모든 테스트는 다른 어떤 테스트도 다루지 않는 각도에서 단위를 공격해야 한다. 모두 같은 이유로 실패하는 스무 개의 테스트로 이루어진 스위트는 열아홉 개의 복사본을 가진 테스트 하나다.

### 1단계 — 공격 표면을 매핑하라

명시적으로 나열하라:

- 모든 public `fun`과 그것이 받는 모든 파라미터.
- 관찰 가능한 모든 상태 필드와 내보내는 모든 이벤트.
- 모든 반환 값의 모든 분기(`Result.Success` / 각 에러 변형).
- 모든 협력 객체와, 그 협력 객체가 만들어 낼 수 있는 모든 결과.
- 모든 암묵적 입력: `SavedStateHandle` 내용, 주입된 `Clock`, 로케일, 기본 파라미터 값.

### 2단계 — 각 항목마다 물어라: "이것을 어떻게 깨뜨릴 것인가?"

먼저 파괴 벡터를 평범한 목록으로 적어라 — 코드가 아니라 글로. 목록이 더 이상 늘어나지 않을 때까지 계속 물어라. 그다음에야 살아남은 벡터마다 하나씩 `@Test` 메서드를 작성하기 시작하라.

각 항목에 적용해 볼 유용한 적대자 질문:

- 어떤 입력이 이 메서드가 인자에 대해 가정한 것을 거짓으로 만드는가?
- 어떤 값이 타입으로는 합법이지만 도메인으로는 불법인가?
- 정확히 경계에서, 그리고 경계를 한 걸음 넘어서면 무슨 일이 일어나는가?
- 이것이 두 번 도착하면? 순서가 뒤바뀌어 도착하면? 아예 도착하지 않으면?
- 협력 객체가 성공했지만 쓸모 있는 것을 아무것도 반환하지 않으면?
- 악의적이거나 부주의한 사용자가 이 필드에 무엇을 붙여 넣을까?

### 3단계 — 파괴 벡터 카탈로그

단위를 테스트할 때마다 이 목록을 훑어라. 모든 범주가 모든 단위에 해당하지는 않는다 — 하지만 각 범주를 *검토*하고 의식적으로 건너뛰어야 하며, 잊어버려서는 안 된다.

**텍스트와 문자열 입력**

- 빈 문자열; 공백만 있는 문자열; 줄바꿈이나 탭만 있는 문자열; 앞뒤 공백.
- 여러 코드 포인트로 이루어진 것을 포함한 **이모지**: Kotlin에서 `"👍🏽".length == 4`(엄지척 + 피부색 수정자)이고 `"👨‍👩‍👧‍👦".length == 11`(ZWJ 가족)이다. 모든 `length` 검사, `substring`, 잘라내기, 이니셜 추출, 문자 수 세기는 파괴 벡터다 — ZWJ 시퀀스가 절대 반으로 잘리지 않는지, 그리고 `"😀😀😀"`인 이름 필드가 6자로 보고되지 않는지 단언하라.
- 라틴 문자가 아닌 문자 체계: 아랍어/히브리어(RTL), CJK, 키릴 문자, 데바나가리 문자.
- 결합 문자: `"é"`(U+00E9) 대 `"é"`(`e` + U+0301) — 똑같이 렌더링되지만 같지 않은 문자열. 모든 동등성, 중복 제거, 검색 로직은 둘 다로 테스트해야 한다.
- 대소문자 접기: `"ß".uppercase() == "SS"`는 문자열 길이를 바꾼다. 공통 `lowercase()` / `uppercase()`는 로케일 불변이므로, 튀르키예어의 점 없는 `ı`는 `actual`에서 플랫폼 formatter나 로케일 인식 API(`NSLocale`, `java.util.Locale`)를 거치는 코드만 깨뜨린다 — 그 경로는 두 플랫폼 모두에서 테스트하라.
- 아주 긴 입력(1만 자)과, 정확히 최대 길이 경계에 있는 입력, 하나 짧은 입력, 하나 긴 입력.
- 제어 문자(U+0000), 폭 없는 공백(U+200B), 양방향 재정의 문자(U+202E).
- 다른 타입처럼 보이는 문자열: `"007"`, `"1e5"`, `"0x10"`, `"NaN"`, `"Infinity"`, `"+49"`, `"  12  "`, `"1,5"` 대 `"1.5"`.
- 보간되거나 포맷되는 모든 것에 대한 포맷 문자열 및 경로 형태: `"%s"`, `"{0}"`, `"../.."`, HTML/Markdown, 따옴표와 백슬래시.
- 고유성이나 중복 제거가 중요한 모든 곳에서의 동형 이의 문자(키릴 `а` U+0430 대 라틴 `a` U+0061).

**숫자와 산술**

- `0`, `1`, `-1`, 그리고 모든 도메인 경계의 양쪽(min-1, min, max, max+1).
- **오버플로.** Kotlin에서 `Int.MAX_VALUE + 1`은 조용히 음수로 래핑된다 — 예외가 없다. 모든 합계, 카운터, 누산기, 곱셈, 페이지 오프셋(`page * pageSize`), 바이트 크기 합계, 밀리초 단위 기간은 파괴 벡터다. `Int.MAX_VALUE`, `Int.MIN_VALUE`, `Long.MAX_VALUE`로 테스트하라.
- `abs(Int.MIN_VALUE)`는 여전히 `Int.MIN_VALUE`(음수)다.
- 정수 나눗셈의 버림, 그리고 음수 나머지: `-7 % 3 == -1`이지 `2`가 아니다 — 라운드 로빈과 인덱스 래핑 로직을 깨뜨린다.
- 0으로 나누기: `Int`는 예외를 던지고, `Double`은 `Infinity`를 낸다.
- 부동소수점: `NaN != NaN`(`equals`, `distinctUntilChanged`, 정렬, `contains`를 조용히 깨뜨린다), `+Infinity`/`-Infinity`, `-0.0 == 0.0`이지만 `(-0.0).equals(0.0)`은 false, `0.1 + 0.2 != 0.3`.
- 돈이나 정밀한 소수를 애초에 `Double`에 담는 경우 — 반올림 경계(`2.675`)를 테스트하고, 설계를 지적하라.
- 음수가 아닌 값만 의미 있는 곳의 음수 값(수량, 페이지 크기, 기간).
- 단위 혼동: 초 대 밀리초, 바이트 대 KB, 퍼센트를 `0.5`로 표현하느냐 `50`으로 표현하느냐.

**컬렉션**

- 비어 있음; 원소 하나; 정확히 페이지 크기; 페이지 크기 + 1.
- 중복; 모든 원소가 동일함; 대소문자나 유니코드 정규화만 다른 원소.
- 정렬되어 있다고 가정하는 곳의 정렬되지 않은 입력; 정렬에서의 동점(안정 정렬인가?).
- Kotlin 타입상 non-null이라고 주장하는 리스트 안의 null(JSON 역직렬화가 이렇게 만든다).
- O(n^2) 경로라면 멈춰 버릴 아주 큰 컬렉션.
- 호출자가 망가뜨릴 수 있는 가변 참조를 반환하는 단위.

**시간과 날짜**

- 연속된 두 번의 호출에서 *같은* 시각을 반환하는 페이크 `Clock`.
- **거꾸로** 가는 시계(NTP 보정) — 모든 "경과" 또는 "만료 시각" 로직.
- DST 전환: 23시간짜리 날과 25시간짜리 날; 윤일 2월 29일; 연도 넘김.
- Epoch 0, 음수 타임스탬프, 먼 미래의 타임스탬프.
- 정확히 자정, 정확히 만료 시점(`expiresAt == now` — 만료된 것인가?).
- 저장된 시각과 포맷된 출력 사이의 시간대 불일치.

**상태 머신, 순서, 생명주기**

- 같은 액션이 연달아 두 번 디스패치됨(제출 더블 탭) — 멱등성.
- 단위가 이미 로딩 중이거나 요청이 진행 중일 때 도착하는 액션.
- 상태가 이미 넘어간 *뒤에* 도착하는 느린 결과(오래된 응답이 덮어쓰면 안 된다).
- 진행 중 취소, 그다음 재시도.
- 로딩 -> 성공 -> 에러의 모든 순서. 에러 -> 재시도 -> 성공을 포함한다.
- 프로세스 종료 후 `SavedStateHandle`로부터의 복원. 흐름 *도중의* 종료를 포함한다.
- 어떤 액션도 디스패치되기 전의 초기 상태.

**협력 객체**

- 모든 협력 객체의 **모든** 에러 분기 — 대표 하나가 아니라 각 `DataError` 변형을 개별적으로.
- `Result.Error`를 반환하는 대신 예외를 던지는 협력 객체.
- 퇴화된 페이로드를 담은 성공: 빈 리스트, 빈 문자열, 모두 null인 선택 필드.
- 아무것도 내보내지 않고 완료되거나, 같은 값을 두 번 내보내는 `Flow` 협력 객체.

### 4단계 — 서로 다른 각도만

> **프로덕션 코드의 단 한 번의 변경이 두 테스트를 같은 이유로 실패하게 만든다면, 그 두 테스트는 중복이다.**

테스트를 확정하기 전에, 이 테스트가 — 그리고 오직 이 테스트만이 — 지키는 특정 동작, 분기, 또는 줄을 이름 붙여라. 이름 붙일 수 없다면 그 테스트는 자리를 차지할 자격이 없다.

| 중복 | 서로 다름 |
|---|---|
| validator가 둘 다 하나의 분기로 처리하는데 `빈 이메일은 유효하지 않다` + `공백 이메일은 유효하지 않다` | validator가 먼저 trim할 때 `빈 이메일은 유효하지 않다` + `공백만 있는 이메일은 유효하지 않다` — 서로 다른 두 분기 |
| 하나의 `UiText`로 매핑되는 세 `DataError` 변형에 대해 같은 에러 상태를 단언하는 세 테스트 | 각 변형이 서로 다른 메시지로 매핑될 때는 변형마다 테스트 하나. 그렇지 않으면 테이블 기반 테스트 하나 |
| `노트를 불러온다` + `노트를 불러와서 표시한다` | `노트를 불러온다` + `새로고침에 실패하면 이전 노트를 유지한다` |
| 단위가 전혀 읽지 않는 필드의 값만 다른 두 테스트 | 테스트 하나. 필드는 단위가 그것을 읽는 곳에서만 바꿔라 |

**많은 데이터 포인트에 걸친 하나의 각도**(모두 같은 거부 분기에 걸리는 열두 가지 잘못된 이메일 형태)가 있을 때는 **테이블 기반 테스트**를 사용하라. `kotlin.test`에는 `@ParameterizedTest`가 없으므로 입력을 반복하고 단언에서 실패한 입력의 이름을 밝혀라:

```kotlin
@Test
fun `형식이 잘못된 이메일은 거부된다`() {
    listOf("", "   ", "no-at-sign", "@no-local", "a@b", "a@@b.com").forEach { email ->
        assertThat(validator.validateEmail(email), name = "email=\"$email\"")
            .isEqualTo(Result.Error(EmailError.INVALID))
    }
}
```

진정으로 서로 다른 여러 각도를 한 메서드에 몰래 끼워 넣는 데 이것을 쓰지 마라 — 그것들은 각자의 이름을 가질 자격이 있다. 테스트 이름이 곧 파괴 벡터의 문서이기 때문이다.

### 5단계 — 중단 조건

**public 계약을 바꾸지 않고는 단위를 깨뜨릴 다른 방법을 더 이상 이름 붙일 수 없을 때** 스위트는 완성된다.

이름 붙일 수 있는 파괴 벡터가 public 표면을 통해 관찰되지 않는다면, 보통 답은 단위에 새로운 관찰 지점이 필요하다는 것이다 — 그 벡터를 버려야 한다는 것이 아니다.

올바른 지점에서 멈췄음을 *증명*하려면, 선택적인 뮤테이션 테스트 패스([선택적 검증](#선택적-검증--뮤테이션-테스트) 참고)가 사용할 수 있는 가장 강력한 검사다 — 사용자가 명시적으로 요청할 때 실행하라.

---

## 단위 테스트란 무엇인가 (명확한 정의)

단위 테스트는:

- 전적으로 프로세스 안에서, 메모리 안에서 실행된다.
- **I/O를 하지 않는다** — 디스크, 네트워크, 데이터베이스, 실제 시스템 시계(페이크 `Clock`을 사용하라), 실제 동시성 프리미티브 모두 없다.
- 다른 모든 테스트와 독립적이며, 밀리초 단위로 실행된다.
- 편한 만큼 여러 실제 클래스를 함께 연결해도 된다. **그중 어느 것도 그 경계를 넘지 않는 한**.

예시:

- ✅ `LoginViewModel` + 실제 `LoginValidator` + 실제 `EmailNormalizer` + 페이크 `AuthRepository` → 단위.
- ❌ `LoginViewModel` + Ktor `MockEngine` 위의 실제 `AuthRepository` → 통합(네트워크 경계).
- ❌ `UserDao` + 인메모리 Room → 통합(실제 SQLite 엔진).

### 다른 스킬로 전환해야 할 때

- 테스트가 I/O / 프로세스 / 외부 상태 경계(Room, `MockEngine`, 실제 `Clock`, 파일 시스템)를 넘는다 → **kmp-integration-testing**을 사용한다.
- 테스트가 기기나 시뮬레이터에서 Compose UI를 실행한다 → **kmp-ui-testing**을 사용한다.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | `kotlin.test` (`org.jetbrains.kotlin:kotlin-test`, `kmp.library`가 `commonTest`에 추가한다) |
| 단언 | AssertK (`com.willowtreeapps.assertk:assertk`) |
| Flow / StateFlow | Turbine (`app.cash.turbine:turbine`) |
| 코루틴 | `kotlinx-coroutines-test` + `UnconfinedTestDispatcher` |
| 시간 | 주입된 `kotlin.time.Clock`, 테스트에서는 페이크로 대체 |

네 라이브러리 모두 멀티플랫폼이며 `commonTest`에 들어간다. JUnit5는 JVM 전용이므로 어디에서도 사용하지 않는다: `org.junit.*` import도, `@BeforeEach` / `@AfterEach` / `@Nested` / `@ParameterizedTest` / `@DisplayName`도 없다.

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 동작을 설명하는 백틱 문장으로 써라: `` `노트를 클릭하면 NavigateToDetail 이벤트를 방출한다` ``.
- `androidDeviceTest`에서 실행되는 [플랫폼별 단위 테스트](#플랫폼별-단위-테스트도-여전히-단위-테스트다)는 이름에 공백을 쓸 수 없다. 단어를 밑줄로 이어라: `잘못된_Uri는_null을_반환한다`.
- 코드 식별자와 고유 명칭(`NavigateToDetail`, `Uri`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

## 단위 테스트의 위치와 실행 방법

단위 테스트는 테스트 대상 모듈의 **`commonTest`**에 두고, 같은 소스로 두 플랫폼 모두에서 실행한다:

| 실행 대상 | 명령 |
|---|---|
| Android (호스트 JVM, 기기 없음) | `./gradlew :feature:notes:presentation:testAndroidHostTest` |
| iOS 시뮬레이터 | `./gradlew :feature:notes:presentation:iosSimulatorArm64Test` |
| 모든 타깃 | `./gradlew :feature:notes:presentation:allTests` |

단위 테스트는 Android와 iOS **둘 다**에서 통과해야 완료된 것이다. 모듈에 Android 호스트 테스트 컴파일이 활성화되어 있어야 한다(`kmp.library` convention plugin의 `withHostTestBuilder` — **kmp-module-structure** 참고).

공백이 들어간 백틱 테스트 이름은 Android 호스트 JVM과 iOS에서 문제없다.

---

## ViewModel 테스트 설정

```kotlin
class NoteListViewModelTest {
    private val testDispatcher = UnconfinedTestDispatcher()

    @BeforeTest
    fun setUp() {
        Dispatchers.setMain(testDispatcher)
    }

    @AfterTest
    fun tearDown() {
        Dispatchers.resetMain()
    }
}
```

`UnconfinedTestDispatcher`는 코루틴을 즉시 인라인으로 실행한다 — 액션마다 `advanceUntilIdle()`을 호출할 필요가 없다. `@Test`, `@BeforeTest`, `@AfterTest`는 `kotlin.test`에서 온다. `Dispatchers.setMain`은 iOS에서도 동작한다.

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

## 이벤트 테스트하기 (일회성 부수 효과)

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

## 목이 아니라 페이크

모든 Repository, DataSource, 서비스 협력 객체에는 **페이크**를 사용하라. `commonTest`에서 페이크는 유일한 테스트 대역이다: MockK와 Mockito는 JVM 바이트코드 조작에 의존하며 Kotlin/Native에서 실행되지 않으므로, 이를 사용하는 테스트는 iOS에서 실행될 수 없다.

페이크는 실제 인터페이스를 인메모리로 동작하게 구현한 것이다:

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

페이크가 이기는 이유:

- 테스트가 호출 패턴이 아니라 **동작**(최종 상태, 내보낸 값)을 단언한다.
- 프로덕션 인터페이스를 리팩터링해도 테스트가 조용히 깨지지 않는다. 페이크가 컴파일되지 않기 때문이다.
- 페이크 하나가 수십 개의 테스트에 쓰인다. 목은 보통 테스트마다 설정을 중복한다.

타입을 소유하지 않아 협력 객체를 페이크로 만들 수 없다면, 소유한 인터페이스로 감싸고 그것을 페이크로 만들어라.

MockK는 **Android 전용 테스트**(`androidHostTest`)에서만, 그리고 다음 경우에만 허용된다:

- 협력 객체가 서브클래싱할 수 없고 소유하지도 않은 final Android 프레임워크 클래스이며, `androidMain` 코드에서 사용될 때.
- 관찰 가능한 결과가 없는 부수 효과를 검증할 때(드물다 — 이에 대해서는 반박하라).

여러 모듈이 재사용하는 페이크는 `androidHostTest`가 아니라 공유 KMP 테스트 픽스처 모듈(예: `:core:testing`)에 둔다.

---

## 단위는 단일 클래스가 아니다

"단위"는 단일 파일이 아니라 **논리적 동작의 단위**다. `LoginViewModel`의 단위 테스트는 실제 `LoginValidator`, 실제 `EmailNormalizer`, 실제 `PasswordRulesProvider`를 인스턴스화해도 된다 — 모두 순수 로직이며 단위 테스트 경계 안에 머문다. 상상 속의 "테스트 하나에 클래스 하나"라는 순수성 규칙을 만족시키려고 페이크를 추출하지 마라.

경험칙: 협력 객체가 순수 로직이고 생성 비용이 적다면 **실제 것을 사용하라**. I/O 경계를 넘게 될 협력 객체만 페이크로 만들어라.

---

## 플랫폼별 단위 테스트도 여전히 단위 테스트다

클래스가 `androidMain`이나 `iosMain`에 있고 플랫폼 타입이 필요하지만 **I/O를 하지 않는다면**(예: `Uri` / `NSURL` 파싱을 감싸는 순수 헬퍼), 그 테스트는 대응하는 플랫폼 테스트 소스 세트에 두며 이 스킬의 정의에 따라 여전히 단위 테스트다:

| 테스트 대상 코드 | 테스트 소스 세트 | 실행 방식 |
|---|---|---|
| `commonMain` | `commonTest` | Android 호스트 JVM + iOS 시뮬레이터 |
| `androidMain`, Android 프레임워크 필요 | `androidDeviceTest` | `connectedAndroidDeviceTest` (기기/에뮬레이터) |
| `androidMain`, 일반 JVM 타입만 | `androidHostTest` | `testAndroidHostTest` |
| `iosMain` | `iosTest` | `iosSimulatorArm64Test` |

shadow나 Robolectric을 추가해 Android 프레임워크 코드를 JVM에서 억지로 돌리지 마라 — 기기에서 실행하라.

이런 경우는 드물다. 진정한 단위의 대부분은 `commonTest`에서 테스트하는 `commonMain` 코드다. `expect`/`actual` 쌍의 두 actual 모두에 로직이 있다면, 공유 계약을 `commonTest`에서 한 번 테스트해 같은 단언이 두 구현 모두에 대해 실행되게 하라.

---

## 테스트에서의 SavedStateHandle

맵으로 직접 인스턴스화하라 — 목은 필요 없다. 이는 `commonTest`에서 동작한다(`org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-savedstate`):

```kotlin
val savedStateHandle = SavedStateHandle(mapOf("noteId" to "123"))
val viewModel = NoteEditorViewModel(savedStateHandle, FakeNoteRepository())
```

프로세스 종료 후 상태 복원을 검증하려면 핸들에 값을 설정하고, ViewModel을 만들고, 복구된 상태를 단언하라. 런타임에 핸들을 자동으로 복원하는 것은 Android뿐이지만, 이 테스트는 iOS에서도 실행된다.

---

## dispatcher를 주입해야 할 때

다음 두 조건이 **모두** 참일 때만 클래스에 `CoroutineDispatcher`를 주입하라:

1. 클래스가 Main이 아닌 dispatcher로 디스패치한다(예: `withContext(Dispatchers.IO) { … }`).
2. 클래스가 직접 단위 테스트된다.

`viewModelScope`만 사용하는 ViewModel에는 주입된 dispatcher가 필요 **없다** — `Dispatchers.setMain()`이 처리한다.

ViewModel이 아닌 클래스가 `withContext(Dispatchers.IO)`를 사용하고 단위 테스트된다면 주입하라:

```kotlin
// import kotlinx.coroutines.IO  ← required for Dispatchers.IO in common code
class ImageEncoder(private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun encode(bytes: ByteArray): String = withContext(ioDispatcher) { … }
}

// In test:
val encoder = ImageEncoder(ioDispatcher = UnconfinedTestDispatcher())
```

---

## 선택적 검증 — 뮤테이션 테스트

클래스의 `@Test` 메서드를 작성하고 모두 통과했다면, 뮤테이션 테스트 패스는 [핵심 방법론](#핵심-방법론--코드를-깨뜨리려는-사람처럼-테스트하라)에 따른 스위트가 실제로 완전한지 증명하는 가장 강력한 방법이다 — 프로덕션 코드를 깨뜨리고 스위트가 그 파괴를 잡아내는지 확인한다. 이것은 **자동으로 실행되지 않는다**: 사용자가 명시적으로 뮤테이션 테스트를 요청할 때만(또는 더 깊은 신뢰도 검사를 원하고 사용자가 동의할 때만) 테스트 클래스에 대해 `kotlin-mutation-testing` 스킬을 호출하라. 일반적인 단위 테스트를 작성하는 데는 필요하지 않다.

실행할 때는:

1. 테스트가 다루는 프로덕션 파일이 git에서 깨끗한 상태인지 확인한다(`kotlin-mutation-testing`은 안전한 복원을 위해 이를 요구한다).
2. 테스트 클래스에 대해 `kotlin-mutation-testing`을 처음부터 끝까지 실행한다.
3. 보고서에서 **살아남은** 모든 뮤테이션에 대해:
   - "why the test missed it" 줄을 읽는다.
   - 문제의 테스트를 수정해 이제 그 뮤테이션이 죽도록 하거나, 그 파괴 벡터를 잡는 새 테스트를 추가한다.
4. 모든 뮤테이션이 죽을 때까지(또는 그 스킬의 규칙에 따라 올바르게 건너뛸 때까지) 수정한 테스트에 대해서만 `kotlin-mutation-testing`을 다시 실행한다.
5. 사용자에게 보고한다: 어떤 테스트가 첫 패스에서 건강했는지, 어떤 테스트가 수정이 필요했는지, 그리고 수정이 무엇을 다루었는지.

뮤테이션이 바꾸는 프로덕션 동작이 public API를 통해 관찰되지 않아서 살아남는다면, 보통 답은 단위에 새로운 public 관찰 지점이 필요하다는 것이다 — 테스트를 느슨하게 해야 한다는 것이 아니다.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 것 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| 목의 `verify { … }` 호출 패턴을 단언함 | 페이크를 사용하고 결과 상태나 방출 값을 단언하라. |
| `commonTest`에서 MockK / Mockito / JUnit5 / `java.*` 사용 | iOS용으로 컴파일되거나 실행되지 않는다. 페이크, `kotlin.test`, Kotlin/kotlinx 타입을 사용하라. |
| 스위트를 Android에서만 실행함 | `iosSimulatorArm64Test`도 실행하라 — 문자열, 숫자 포맷팅, 동시성 동작은 Kotlin/Native에서 다를 수 있다. |
| 테스트에서 `delay()`나 `Thread.sleep()` 사용 | `UnconfinedTestDispatcher`와 Turbine을 사용하라. |
| 두 `@Test` 메서드가 테스트 클래스의 가변 상태를 공유함 | 상태를 각 테스트의 지역 변수로 만들거나 `@BeforeTest`에서 초기화하라. |
| 실제 `Dispatchers.IO` / `Default`가 테스트 대상 프로덕션 코드에 도달함 | [dispatcher를 주입해야 할 때](#dispatcher를-주입해야-할-때)에 따라 테스트 dispatcher를 주입하라. |
| 페이크가 예외를 조용히 삼키고 성공을 반환함 | 페이크는 실제 실패 모드를 반영해야 한다. `shouldReturnError` 토글을 노출하라. |
| 리플렉션으로 private 필드를 테스트함 | public 표면을 통해 테스트하라. 동작이 관찰되지 않는다면 테스트가 있어서는 안 된다. |
| 정상 경로에서 테스트 스위트를 멈춤 | 완료를 선언하기 전에 [파괴 벡터 카탈로그](#3단계--파괴-벡터-카탈로그)를 훑어라. 뮤테이션 패스는 요청받았을 때 하는 선택적인 심층 검사다. |
| 프로덕션 코드의 같은 한 줄 변경으로 모두 실패할 여러 테스트 | 하나만 남겨라. 나머지는 [4단계 — 서로 다른 각도만](#4단계--서로-다른-각도만)의 각도에 써라. |
| ASCII만, 양수만, 중간 범위 값만 | 모든 텍스트 입력에는 유니코드/이모지 케이스를, 모든 숫자에는 경계와 오버플로 케이스를 둔다. |
| 방금 읽은 구현을 보고 곧바로 테스트를 작성함 | 먼저 *계약*으로부터 파괴 벡터를 나열하라 — 구현을 읽으면 그것이 해야 할 일이 아니라 하는 일을 테스트하게 된다. |
