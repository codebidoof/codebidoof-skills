---
name: spring-unit-testing
description: |
  Spring Boot Kotlin 백엔드의 단위 테스트 - 먼저 "이걸 어떻게 깨뜨릴까?"라는 적대적 방법론을 적용하고, 그다음 JUnit 5, AssertK, 도메인 인터페이스의 손으로 작성한 페이크(fake)(Mockito나 MockK는 절대 쓰지 않음), 변경 가능한 페이크 Clock, 기록하는 ApplicationEventPublisher, :common test fixtures의 공유 페이크를 사용하며, Spring context는 쓰지 않는다. 모든 테스트 스위트는 파괴 벡터(break vector) - 유니코드와 이모지 입력, 숫자 오버플로, 경계값, 시간과 만료의 경계, 중복되거나 순서가 뒤바뀐 요청, 모든 협력 객체의 실패 - 를 열거하는 것으로 시작하며, 서로 구별되고 겹치지 않는 테스트 관점만 남긴다. 단위 테스트는 I/O 없이(NO I/O) 메모리에서 실행된다 - 데이터베이스도, 네트워크도, Spring context도, 실제 시계도 없다. 서비스, 도메인 모델, 검증기, 매퍼, 또는 모든 순수 로직의 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "단위 테스트", "서비스 테스트해 줘", "이 로직 테스트해 줘", "페이크 Repository", "페이크 Clock", "JUnit", "AssertK", "assertThat", "assertFailure", "@ParameterizedTest", "매퍼 테스트해 줘", "검증기 테스트해 줘", "테스트 작성해 줘".
---

# Spring 단위 테스트

## 핵심 방법론 — 코드를 깨뜨리고 싶은 사람으로서 테스트하라

**이 스킬에서 다른 무엇보다 먼저 이것을 읽어라. 이것은 작성하는 모든 테스트에 적용되며, 셋업, 라이브러리, 문법에 관한 어떤 질문보다도 앞선다.**

단위에 대한 테스트를 하나라도 작성하기 전에 역할을 바꿔라. 당신은 코드가 동작함을 시연하는 작성자가 아니다. 당신은 이 코드를 넘겨받고, 그것이 틀린 답을 내거나, 데이터를 망가뜨리거나, 다른 사용자의 데이터를 유출하거나, 잘못된 에러를 던지게 만들라고 돈을 받은 적대자다. 그 안에 버그가 있다고 가정하라. 당신의 일은 그 버그를 드러내는 입력, 순서, 또는 협력 객체의 응답을 찾는 것이다.

아래의 모든 것은 세 가지 규칙이 지배한다:

1. **적대자가 먼저다.** 테스트 코드를 작성하기 전에 파괴 벡터를 *글로* 열거하라. 정상 경로(happy path)는 목록의 한 항목일 뿐, 출발점이 아니다.
2. **창의적으로 철저하게.** 뻔한 엣지 케이스는 작성자가 이미 처리한 것들이다. 버그는 아무도 상상하지 못한 경우에 산다: 사용자 이름 속의 이모지, 정확히 지금 만료되는 토큰, 두 번 도착하는 같은 요청, 다른 사람의 채팅에 행동하는 사용자. 그런 것들을 의도적으로 사냥하라.
3. **테스트 하나에 관점 하나.** 모든 테스트는 다른 어떤 테스트도 다루지 않는 관점에서 단위를 공격해야 한다. 모두 같은 이유로 실패하는 테스트 스무 개는 복사본 열아홉 개를 가진 테스트 하나다.

### 1단계 — 공격 표면을 파악하라

명시적으로 나열하라:

- 모든 public 함수와 그 함수가 받는 모든 파라미터.
- 모든 결과: 각 반환 형태와, 던질 수 있는 **각 도메인 예외**.
- 모든 협력 객체(도메인 인터페이스)와, "not found"와 예외 던지기를 포함해 그 협력 객체가 낼 수 있는 모든 결과.
- 모든 부수 효과: 무엇이 저장되고, 삭제되며, 어떤 이벤트가 발행되는지.
- 모든 암묵적 입력: 주입된 `Clock`, 설정 프로퍼티, 기본 파라미터 값.

### 2단계 — 각 항목에 대해 물어라: "이걸 어떻게 깨뜨릴까?"

먼저 파괴 벡터를 산문으로, 평범한 목록으로 적어라. 목록이 더 이상 늘어나지 않을 때까지 계속 물어라. 그런 다음에만 살아남은 벡터마다 하나씩 `@Test` 메서드를 작성하라.

유용한 적대자 질문:

- 어떤 입력이 이 함수가 인자에 대해 가진 가정을 거짓으로 만드는가?
- 타입으로는 합법이지만 도메인으로는 불법인 값은 무엇인가?
- 정확히 경계에서, 그리고 경계를 한 걸음 넘어서는 무슨 일이 일어나는가?
- 이 요청이 두 번 도착하면? 동시에 도착하면? 방금 삭제된 리소스에 대해 도착하면?
- 행동하는 사용자가 이 리소스를 건드릴 권한이 없다면?
- 협력 객체가 성공했지만 쓸모 있는 것을 아무것도 반환하지 않는다면?
- 악의적인 클라이언트라면 여기에 무엇을 보낼까?

### 3단계 — 파괴 벡터 카탈로그

매번 이것을 훑어라. 모든 범주가 모든 단위에 적용되지는 않지만, 각 범주를 반드시 *고려*하고 의식적으로 건너뛰어야 한다. 잊어버려서는 안 된다.

**텍스트와 문자열 입력**

- 빈 문자열, 공백만 있는 문자열, 앞뒤 공백(고유성 검사 전에 *그리고* 저장 전에 trim되는가?).
- 여러 코드 포인트로 이루어진 것을 포함한 **이모지**: `"👍🏽".length == 4`, `"👨‍👩‍👧‍👦".length == 11`. 모든 길이 제한, 잘라내기, 미리보기 텍스트가 파괴 벡터다 — 20자 사용자 이름 제한은 사용자가 보는 글자가 아니라 UTF-16 단위를 센다.
- 동등성, 중복 제거, 검색이 중요한 모든 곳에서 비라틴 문자(아랍어, CJK, 키릴 문자), 결합 문자(코드 포인트 하나인 `"é"` 대 `e` + U+0301).
- 대소문자: 모든 고유성 검사와 조회에서 `"Alice@Example.com"` 대 `"alice@example.com"`. `"ß".uppercase() == "SS"`.
- 매우 긴 입력, 그리고 모든 최대 길이에 정확히 맞는 입력, 하나 모자란 입력, 하나 넘치는 입력.
- 제어 문자, zero-width space(U+200B), bidi override(U+202E).
- 고유성이 중요한 모든 곳(사용자 이름)에서 동형 이의 문자(키릴 문자 `а` 대 라틴 문자 `a`).
- 어딘가에 보간되는 문자열: `"%s"`, `"../.."`, 따옴표, HTML.

**숫자와 산술**

- `0`, `1`, `-1`, 그리고 모든 도메인 경계의 양쪽.
- **오버플로.** `Int.MAX_VALUE + 1`은 조용히 wrap된다. 모든 카운터, `page * pageSize`, 크기 합계, 밀리초 단위 기간이 파괴 벡터다.
- 음수가 아닌 값만 말이 되는 곳의 음수 값(페이지 크기, 수량, TTL).
- 단위 혼동: 설정에서 초 대 밀리초, 분 대 시간.

**컬렉션**

- 비어 있음, 요소 하나, 정확히 한도, 한도 + 1.
- 대소문자만 다른 중복을 포함한 중복.
- **"다른" 사용자 목록에 포함된 행동하는 사용자 자신**(자기 자신과 채팅 만들기).
- 존재하지 않는 목록 속 ID, 존재하는 ID와 없는 ID의 혼합.

**시간과 만료**

- **정확히 지금** 만료되는 토큰(`expiresAt == now`): 만료된 것인가 아닌가? 계약이 이를 명시해야 하고, 테스트가 이를 고정해야 한다.
- 만료 1나노초 전과 후.
- 같은 시각을 두 번 반환하는 시계(`createdAt` 기준 정렬의 동점).
- 로컬 존에서 무언가를 계산한다면 연도 경계, DST 변경.

**상태, 순서, 멱등성**

- 같은 명령 두 번(이중 제출): 두 번째 회원가입, 같은 토큰의 두 번째 인증, 두 번째 삭제.
- 이미 삭제되었거나, 이미 사용되었거나, 이미 만료된 것에 대한 행동.
- 두 번 처리된 이벤트가 중복을 만들어서는 안 된다.
- 모든 상태 전이, 그리고 불가능해야 하는 전이(사용된 토큰으로 비밀번호 재설정).

**인가**

- 소유자나 멤버가 **아닌** 사용자가 수행하는 모든 작업.
- 다른 조건은 같은 ID로, 사용자가 자신의 리소스에 행동하는 경우 대 다른 사람의 리소스에 행동하는 경우.

**협력 객체**

- 모든 repository의 모든 "not found"를 개별적으로.
- 예외를 던지는 협력 객체(스토리지 사용 불가, 발신 실패): 올바른 도메인 예외가 전파되는가, 그리고 그 전에 반쯤 처리된 것은 없는가?
- 퇴화한 페이로드를 가진 성공: 빈 목록, null인 선택 필드.

### 4단계 — 구별되는 관점만

> **프로덕션 코드의 단 하나의 변경이 두 테스트를 같은 이유로 실패하게 만든다면, 두 테스트는 중복이다.**

테스트를 확정하기 전에, 이 테스트가 — 그리고 오직 이 테스트만이 — 지키는 특정 동작, 분기, 또는 줄을 말해 보라. 말할 수 없다면, 그 테스트는 자리를 차지할 자격이 없다.

| 중복 | 구별됨 |
|---|---|
| 하나의 분기를 거치는 `빈 이메일은 거부된다` + `공백 이메일은 거부된다` | `공백 이메일은 거부된다` + `중복 검사 전에 이메일의 앞뒤 공백을 제거한다` |
| 같은 `throw`에 걸리는, 없는 ID 세 개에 대한 테스트 세 개 | 없는 ID 하나로 하는 테스트 하나 + 존재하는 ID와 없는 ID를 섞은 테스트 하나 |
| `채팅을 생성한다` + `채팅을 생성해서 반환한다` | `채팅을 생성한다` + `모든 참가자 ID를 담아 ChatCreatedEvent를 발행한다` |

**여러 데이터 포인트에 걸친 하나의 관점**(같은 거부에 걸리는 잘못된 형식의 이메일 열두 개)이 있을 때 **`@ParameterizedTest`를** 사용하라. 여러 다른 관점을 한 메서드에 몰래 끼워 넣는 데 사용하지 마라. 그런 것들은 각자의 이름을 가질 자격이 있다. 테스트 이름이 파괴 벡터를 문서화하기 때문이다.

```kotlin
@ParameterizedTest
@ValueSource(strings = ["", "   ", "no-at-sign", "@no-local", "a@@b.com"])
fun `형식이 잘못된 이메일은 거부된다`(email: String) {
    assertFailure { service.register(email = email, username = "alice", password = "Secret123!") }
        .isInstanceOf<InvalidEmailException>()
}
```

### 5단계 — 종료 조건

**공개 계약을 바꾸지 않고는 단위를 깨뜨릴 다른 방법을 더 이상 댈 수 없을 때** 테스트 스위트는 완성된다. 파괴 벡터가 공개 표면을 통해 관찰되지 않는다면, 보통 그 단위에 필요한 것은 더 적은 테스트가 아니라 새로운 관찰 지점이다.

---

## 여기서 말하는 단위 테스트란

단위 테스트는:

- 메모리에서, 밀리초 단위로, **Spring context 없이** 실행된다. `@SpringBootTest`도, `@ExtendWith(SpringExtension::class)`도, autowiring도 없다.
- **I/O를 하지 않는다**: 데이터베이스도, Testcontainers도, HTTP도, 파일 시스템도, 실제 시계도 없다.
- I/O 경계를 넘을 모든 도메인 인터페이스에 페이크를 전달하며, 생성자로 단위를 생성한다.
- 그중 어느 것도 그 경계를 넘지 않는 한, 여러 실제 클래스를 함께 연결할 수 있다.

예시:

- ✅ `ChatService` + `FakeChatRepository` + `FakeChatParticipantRepository` + `RecordingEventPublisher` + `MutableClock` → 단위.
- ✅ `Chat.isParticipant`, `EmailVerificationToken.isExpired(now)`, `Chat.toChatDto()` → 단위.
- ❌ Postgres를 대상으로 한 `JpaChatRepository` → 통합(**spring-integration-testing**).
- ❌ WireMock을 대상으로 한 `SupabaseFileStorage` → 통합.
- ❌ `RestTestClient`를 거치는 모든 것 → E2E(**spring-integration-testing**).

단위 테스트가 보여 줄 **수 없어서** 대신 통합 테스트로 다뤄야 하는 것: 트랜잭션 롤백, JPA 매핑과 쿼리, unique 제약 조건, `@TransactionalEventListener` 타이밍, 보안 규칙, JSON 직렬화.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 프레임워크 | JUnit 5 Jupiter(`org.junit.jupiter:junit-jupiter`), `<app>.kotlin.jvm` 컨벤션 플러그인이 추가 |
| Assertion | AssertK(`com.willowtreeapps.assertk:assertk-jvm`) |
| 예외 | AssertK `assertFailure { }` |
| 테스트 더블 | 손으로 작성한 페이크 |
| 시간 | `:common` test fixtures의 `MutableClock` |
| 이벤트 | `:common` test fixtures의 `RecordingEventPublisher` |

- AssertK assertion만 사용한다. `kotlin.test` assert도, JUnit `Assertions.assertEquals`도, AssertJ(`spring-boot-starter-test`가 끌어옴)도 쓰지 않는다. JUnit의 `assertThrows`는 용인되지만 `assertFailure`를 선호하라.
- **Mockito도, MockK도 쓰지 않는다.** `spring-boot-starter-test`가 Mockito를 classpath에 올려 두지만, 절대 import하지 마라.
- `Thread.sleep`도, private 멤버에 대한 리플렉션도 쓰지 않는다.

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` / `@ParameterizedTest` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 동작을 설명하는 백틱 문장으로 써라: `` `이미 채팅에 있는 참가자를 추가해도 중복되지 않는다` ``.
- `@DisplayName`에만 한국어를 쓰고 메서드명을 영어로 두지 마라. 메서드명 자체가 한국어여야 한다.
- 코드 식별자와 고유 명칭(`ChatCreatedEvent`, `CHAT_NOT_FOUND`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

---

## 단위 테스트의 위치

- 모듈의 `src/test/kotlin`, 테스트 대상 클래스와 같은 패키지.
- 이름: `<ClassUnderTest>Test`. 테스트 함수 이름은 동작을 설명하는 [한국어 백틱 문장](#테스트-이름--반드시-한국어로)이다.
- 실행: `./gradlew :chat:test`.
- 한 모듈이 쓰는 페이크는 그 모듈의 `src/test/kotlin/.../fake`에 둔다. 여러 모듈이 쓰는 페이크는 `:common`의 `src/testFixtures`에 두며, `testImplementation(testFixtures(project(":common")))`(컨벤션 플러그인이 추가)을 통해 다른 모듈에 전달된다.

---

## 공유 페이크 (`:common` test fixtures)

```kotlin
class MutableClock(
    private var current: Instant = Instant.parse("2026-01-01T12:00:00Z"),
    private val zone: ZoneId = ZoneOffset.UTC,
) : Clock() {

    override fun instant(): Instant = current
    override fun getZone(): ZoneId = zone
    override fun withZone(zone: ZoneId): Clock = MutableClock(current, zone)

    fun advanceBy(duration: Duration) {
        current += duration
    }

    fun setTo(instant: Instant) {
        current = instant
    }
}
```

```kotlin
class RecordingEventPublisher : ApplicationEventPublisher {

    private val recorded = mutableListOf<Any>()

    val events: List<Any>
        get() = recorded.toList()

    override fun publishEvent(event: Any) {
        recorded += event
    }

    inline fun <reified T> eventsOf(): List<T> = events.filterIsInstance<T>()
}
```

---

## 목(mock)이 아니라 페이크

페이크는 도메인 인터페이스의 동작하는 인메모리 구현체다:

```kotlin
class FakeChatRepository : ChatRepository {

    private val chats = mutableMapOf<ChatId, Chat>()

    var failWith: RuntimeException? = null

    fun given(vararg chat: Chat) {
        chat.forEach { chats[it.id] = it }
    }

    override fun findById(chatId: ChatId): Chat? = chats[chatId]

    override fun findByIdForParticipant(chatId: ChatId, userId: UserId): Chat? =
        chats[chatId]?.takeIf { it.isParticipant(userId) }

    override fun findAllForParticipant(userId: UserId): List<Chat> =
        chats.values.filter { it.isParticipant(userId) }

    override fun save(chat: Chat): Chat {
        failWith?.let { throw it }
        chats[chat.id] = chat
        return chat
    }

    override fun deleteById(chatId: ChatId) {
        chats.remove(chatId)
    }
}
```

- 페이크는 계약이 약속하는 모든 것에 대해 실제 어댑터처럼 동작한다: 참여자 기준 필터링, 알 수 없는 ID에 대한 `null` 반환. 인자와 상관없이 테스트가 설정한 것을 그대로 반환하는 페이크는 버그를 숨긴다.
- 실제 실패 모드를 반영해, 페이크를 실패하게 만드는 방법(`failWith`)을 노출하라.
- **상태와 이벤트**에 대해 assert하고, 호출 패턴에 대해서는 절대 assert하지 마라. "이제 채팅에 참여자가 세 명 있다"는 테스트다. "`save`가 한 번 호출되었다"는 테스트가 아니다.
- 타입이 자신의 것이 아니어서(SDK 클라이언트) 협력 객체를 페이크로 만들 수 없다면, 도메인 인터페이스가 빠져 있는 것이다. 인터페이스를 추가하라(**spring-service-layer** 참고).
- 만들기 쉬운 순수 협력 객체(검증기, 정규화기, 매퍼)는 페이크로 만들지 않고 실제로 사용한다.

---

## 서비스 테스트 예시

```kotlin
class ChatServiceTest {

    private val clock = MutableClock()
    private val chatRepository = FakeChatRepository()
    private val participantRepository = FakeChatParticipantRepository()
    private val eventPublisher = RecordingEventPublisher()

    private val service = ChatService(
        chatRepository = chatRepository,
        chatParticipantRepository = participantRepository,
        eventPublisher = eventPublisher,
        clock = clock,
    )

    private val alice = participant("alice")
    private val bob = participant("bob")
    private val carol = participant("carol")

    @BeforeEach
    fun setUp() {
        participantRepository.given(alice, bob, carol)
    }

    @Test
    fun `멤버가 아닌 사용자는 참가자를 추가할 수 없고 채팅은 그대로 유지된다`() {
        val chat = chat(creator = alice, participants = setOf(alice, bob))
        chatRepository.given(chat)

        assertFailure {
            service.addParticipants(chat.id, requestUserId = carol.userId, userIds = setOf(carol.userId))
        }.isInstanceOf<ChatNotFoundException>()

        assertThat(chatRepository.findById(chat.id)!!.participants).containsExactlyInAnyOrder(alice, bob)
        assertThat(eventPublisher.events).isEmpty()
    }

    @Test
    fun `알 수 없는 사용자를 추가하면 실패하고 존재하는 사용자도 추가되지 않는다`() {
        val chat = chat(creator = alice, participants = setOf(alice, bob))
        chatRepository.given(chat)
        val unknownUserId = UUID.randomUUID()

        assertFailure {
            service.addParticipants(chat.id, requestUserId = alice.userId, userIds = setOf(carol.userId, unknownUserId))
        }.isInstanceOf<ChatParticipantNotFoundException>()

        assertThat(chatRepository.findById(chat.id)!!.participants).containsExactlyInAnyOrder(alice, bob)
    }
}
```

- 테스트마다 새 테스트 클래스 인스턴스(JUnit의 기본값)가 모든 테스트에 새 페이크를 준다. companion object에서 변경 가능한 상태를 공유하지 마라.
- 작은 팩토리 함수(`participant("alice")`, `chat(...)`)는 테스트가 달라지는 부분에 집중하게 해 준다. 페이크 옆에 두라.
- 어차피 `null`이면 테스트 실패가 될 경우, 테스트 코드에서 `!!`는 괜찮다.

---

## 선택적 검증 — 뮤테이션 테스트

테스트 스위트가 통과하고 나면, 뮤테이션 테스트 실행이 스위트가 완전한지에 대한 가장 강력한 검사다. **사용자가 요청할 때만** 실행하라. 뮤턴트가 살아남으면, 그것을 잡았어야 할 테스트를 고치거나, 놓친 파괴 벡터에 대한 테스트를 추가하라. 동작이 관찰되지 않아서 살아남은 뮤턴트는 보통 단위에 새로운 관찰 지점이 필요하다는 뜻이다.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 것 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로) |
| Mockito / MockK, `verify { }` | 페이크, 그리고 결과 상태나 이벤트에 대한 assertion |
| 서비스 로직 테스트에 `@SpringBootTest` | 페이크로 서비스를 생성하라. Spring context는 통합 테스트용이다 |
| 테스트나 테스트 대상 코드의 `Instant.now()` | 단위에 주입된 `MutableClock` |
| 정상 경로만 assert | 먼저 파괴 벡터 카탈로그를 훑어라 |
| 페이크로 실패 시 롤백되는지 테스트 | 실제 데이터베이스를 대상으로 한 통합 테스트 |
| 인자를 무시하고 미리 정해 둔 데이터를 반환하는 페이크 | 인터페이스의 계약을 메모리에서 구현하는 페이크 |
| AssertJ / `kotlin.test` / JUnit assertion | AssertK |
| 같은 한 줄 변경에 여러 테스트가 실패 | 하나만 남기고, 나머지는 새 관점에 써라 |
| ASCII만, 양수만, 중간 범위 값만 | 모든 텍스트 입력에는 유니코드/이모지 케이스를, 모든 숫자에는 경계 케이스를 |
| 방금 읽은 구현을 보고 테스트 작성 | 먼저 계약에서 파괴 벡터를 열거하라 |
