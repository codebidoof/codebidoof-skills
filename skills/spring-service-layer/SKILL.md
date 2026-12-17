---
name: spring-service-layer
description: |
  Spring Boot Kotlin 백엔드의 서비스 및 도메인 레이어 - @Service 클래스, 도메인 모델, 도메인 repository 인터페이스, 트랜잭션 경계, 도메인 예외, 인가 검사, 프로세스 내 Spring application event(모듈 내부 및 모듈 간), @TransactionalEventListener, @Async 리스너, 스케줄된 작업, 로깅을 다룬다. 비즈니스 로직을 작성하거나 변경할 때, 서비스 메서드를 추가할 때, 도메인 모델이나 도메인 예외를 정의할 때, 트랜잭션이 어디서 시작하는지 결정할 때, 이벤트를 발행하거나 수신할 때, 모듈들이 서로에게 반응하도록 만들 때, @Scheduled 작업을 추가할 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "서비스", "비즈니스 로직", "유스케이스", "도메인 모델", "도메인 예외", "@Transactional", "트랜잭션", "롤백", "이벤트", "이벤트 발행해 줘", "ApplicationEventPublisher", "@TransactionalEventListener", "@EventListener", "모듈 간", "사용자가 생성될 때", "@Async", "@Scheduled", "크론 잡", "정리 작업", "로거".
---

# Spring 서비스 및 도메인 레이어

## 원칙

- **서비스가 모든 비즈니스 규칙을 담는다.** 데이터가 필요한 검증, 인가("이 사용자가 채팅에 있는가?"), 상태 전이, 오케스트레이션은 controller, Entity, 리스너가 아니라 `service`에서 일어난다.
- **서비스는 도메인의 언어로 말한다.** 도메인 모델과 일반 값을 받고 반환한다. `infra` 클래스, Spring Data, HTTP 타입이 아니라 도메인 인터페이스에 의존한다.
- **트랜잭션은 비즈니스 작업의 한 단위이며**, public 서비스 메서드에서 시작한다.
- **모듈은 이벤트를 통해 서로에게 반응하며**, 서로의 서비스를 호출하는 방식은 절대 쓰지 않는다.

---

## 도메인 모델 (`domain/model`)

```kotlin
data class Chat(
    val id: ChatId,
    val creator: ChatParticipant,
    val participants: Set<ChatParticipant>,
    val lastMessage: ChatMessage?,
    val createdAt: Instant,
) {

    val lastActivityAt: Instant
        get() = lastMessage?.createdAt ?: createdAt

    fun isParticipant(userId: UserId): Boolean = participants.any { it.userId == userId }
}
```

- 불변 `data class`다. 변경은 복사본을 만든다.
- ID는 절대 null이 아니다. 서비스가 모델을 생성할 때 새 ID(`UUID.randomUUID()`)를 할당하므로, 어디에도 `id!!`가 존재하지 않는다.
- 모델 자신의 데이터만 필요한 순수 동작은 모델에 둔다(`isParticipant`, `isExpired(now)`). 협력 객체가 필요한 것은 서비스에 둔다.
- Spring도, `jakarta.persistence`도, Jackson 어노테이션도 없다.
- ID 타입은 `common.domain.type`의 typealias다(`typealias ChatId = UUID`).

---

## 도메인 Repository 인터페이스 (`domain/repository`)

서비스는 도메인이 소유한 인터페이스를 통해 영속성에 접근한다. `infra`는 이를 JPA로 구현하고(**spring-persistence-jpa** 참고), 단위 테스트는 인메모리 페이크(fake)로 구현한다(**spring-unit-testing** 참고).

```kotlin
interface ChatRepository {

    fun findById(chatId: ChatId): Chat?
    fun findByIdForParticipant(chatId: ChatId, userId: UserId): Chat?
    fun findAllForParticipant(userId: UserId): List<Chat>
    fun save(chat: Chat): Chat
    fun deleteById(chatId: ChatId)
}
```

- 단일 조회는 `T?`를, 여러 건은 `List`/`Set`을 반환하라. `Optional`은 절대 쓰지 말고, Spring의 `Page`/`Pageable`도 절대 쓰지 마라. 페이징은 일반 파라미터(`before: Instant?, limit: Int`)로 전달하라.
- 메서드 이름은 쿼리 방식이 아니라 의도(`findAllForParticipant`)로 지어라.
- 서비스가 실제로 호출하는 메서드만 추가하라. 이것은 범용 CRUD 래퍼가 아니다.
- 프로세스 밖으로 나가는 다른 모든 것에도 같은 패턴이 적용된다: `domain`의 `FileStorage`, `PushNotificationSender`, `EmailSender` 인터페이스를 `infra`에서 구현한다.

---

## 서비스

```kotlin
@Service
class ChatService(
    private val chatRepository: ChatRepository,
    private val chatParticipantRepository: ChatParticipantRepository,
    private val eventPublisher: ApplicationEventPublisher,
    private val clock: Clock,
) {

    @Transactional(readOnly = true)
    fun getChat(chatId: ChatId, requestUserId: UserId): Chat {
        return chatRepository.findByIdForParticipant(chatId, requestUserId)
            ?: throw ChatNotFoundException(chatId)
    }

    @Transactional
    fun addParticipants(chatId: ChatId, requestUserId: UserId, userIds: Set<UserId>): Chat {
        val chat = chatRepository.findById(chatId)
            ?: throw ChatNotFoundException(chatId)

        if (!chat.isParticipant(requestUserId)) {
            throw ChatNotFoundException(chatId)
        }

        val newParticipants = chatParticipantRepository.findAllByIds(userIds)
        if (newParticipants.size != userIds.size) {
            throw ChatParticipantNotFoundException(userIds - newParticipants.map { it.userId }.toSet())
        }

        val updatedChat = chatRepository.save(
            chat.copy(participants = chat.participants + newParticipants)
        )

        eventPublisher.publishEvent(
            ChatParticipantsJoinedEvent(chatId = chatId, userIds = userIds)
        )

        return updatedChat
    }
}
```

- 이름: `<Concept>Service`. 서비스는 메서드 단위가 아니라, 명확히 분리된 유스케이스를 담당할 때 나눠라(`ChatService`, `ChatMessageService`).
- 서비스는 **같은 모듈의** 다른 서비스를 호출할 수 있다. 다른 모듈의 클래스는 절대 건드리지 않는다.
- "반드시 존재해야 하는" 조회는 도메인 예외를 던진다. `null`은 계약이 "검색, 아무것도 못 찾을 수 있음"인 메서드에서만 반환하라.
- 컬렉션은 쿼리 하나로 로드하라(`findAllByIds`). 루프 안에서 요소마다 repository를 한 번씩 호출하지 마라.
- 사용자 입력은 사용하기 전에 서비스에서 한 번 trim하고 정규화하라(이메일은 소문자로, 문자열은 trim).
- 시간은 `Instant.now(clock)`로 읽어라(**spring-di-configuration** 참고).

---

## 트랜잭션

- 데이터베이스를 건드리는 모든 public 서비스 메서드에는 어노테이션을 붙인다: 쓰기에는 `@Transactional`, 읽기에는 `@Transactional(readOnly = true)`.
- `@Transactional`은 `service`에만 나타난다. controller, 리스너, 어댑터, 도메인 클래스에는 절대 붙이지 않는다.
- **트랜잭션 안에서 원격 호출을 하지 않는다.** 트랜잭션 안의 HTTP 호출, 이메일, 푸시 알림은 그 시간 내내 데이터베이스 커넥션을 붙잡고, 어차피 롤백할 수도 없다. 원격 작업은 트랜잭션이 시작되기 전에 하거나, 커밋 후 이벤트 리스너를 통해 하라.
- Spring은 unchecked 예외에서만 롤백한다. 도메인 예외는 `RuntimeException`을 상속한다. Infra 어댑터는 Java SDK의 checked 예외(`IOException`, `FirebaseMessagingException`)를 도메인 예외로 감싼다. 그렇지 않으면 Kotlin이 이를 unchecked로 통과시키고, Spring은 트랜잭션을 **커밋**한다.
- private 메서드나 같은 Bean의 다른 메서드 호출은 절대 자체 트랜잭션을 시작하지 않는다(**spring-di-configuration**의 프록시 함정 참고).

---

## 도메인 예외 (`domain/exception`)

```kotlin
class ChatNotFoundException(val chatId: ChatId) : RuntimeException("Chat not found")

class ChatParticipantNotFoundException(val userIds: Set<UserId>) :
    RuntimeException("One or more users could not be found")
```

- 클라이언트가 처리하고 싶어 할 수 있는 구별되는 실패마다 클래스 하나. 이름: `<Thing><Problem>Exception`.
- 메시지는 **클라이언트에게 보여 줘도 안전하다**: ProblemDetail의 `detail`에 들어가게 된다. ID와 내부 정보는 메시지가 아니라 프로퍼티에 넣어라.
- 모든 모듈이 공유하는 예외(`ForbiddenException`, `UnauthorizedException`)는 `common.domain.exception`에 둔다.
- 새 예외마다 모듈의 예외 핸들러에 매핑을 추가한다(**spring-api-layer** 참고).
- 서비스 안에서 제어 흐름에 예외를 절대 사용하지 마라. 예외는 호출자가 반드시 알아야 하는 실패를 위한 것이다.

---

## 이벤트

모든 이벤트는 프로세스 내 Spring application event다. 두 종류가 있다:

| 종류 | 선언 위치 | 예시 | 소비자 |
|---|---|---|---|
| 모듈 내부 | `<module>.domain.event` | `MessageDeletedEvent` | 같은 모듈(WebSocket 브로드캐스트, 캐시 제거, 커밋 후 부수 효과) |
| 모듈 간 | `common.domain.event.<publisher>` | `UserEvent.Verified` | 다른 모듈 |

### 이벤트 정의

```kotlin
// common.domain.event.user
sealed interface UserEvent {

    val userId: UserId

    data class Created(
        override val userId: UserId,
        val email: String,
        val username: String,
        val verificationToken: String,
    ) : UserEvent

    data class Verified(
        override val userId: UserId,
        val email: String,
        val username: String,
    ) : UserEvent
}
```

- 이벤트 이름은 과거 시제로 지어라: 이미 일어난 일이다.
- 발행하는 모듈마다 `common`에 sealed interface 하나를 소유한다. 모듈은 자신의 이벤트만 발행한다.
- 소비자가 필요로 하는 모든 값을 담아라. 소비자가 발행자를 다시 호출해야 하는 일이 절대 없어야 한다.
- ID, 원시 타입, `Instant`만 담는다. Entity는 절대 안 되고, 다른 모듈의 도메인 모델도 절대 안 된다.

### 발행

`@Transactional` 서비스 메서드 안에서 `ApplicationEventPublisher.publishEvent(...)`로 발행하라. `@TransactionalEventListener`는 그 트랜잭션이 커밋될 때만 실행되므로, 롤백된 작업은 절대 스스로를 알리지 않는다. 트랜잭션 밖에서 발행된 이벤트는 조용히 버려진다.

### 수신 — 같은 모듈

```kotlin
@TransactionalEventListener
fun onMessageDeleted(event: MessageDeletedEvent) {
    broadcastToChat(event.chatId, ...)
}
```

`@TransactionalEventListener`의 기본값은 `AFTER_COMMIT`이다. 데이터가 커밋된 뒤에만 일어나야 하는 부수 효과에 사용하라: WebSocket 브로드캐스트, 원격 호출, 캐시 제거.

### 수신 — 다른 모듈

리스너는 소비하는 모듈의 `api/event` 패키지에 둔다. controller와 같은 진입점이므로 작업을 서비스에 넘기기만 한다:

```kotlin
@Component
class UserEventListener(
    private val chatParticipantService: ChatParticipantService,
) {

    @Async
    @TransactionalEventListener
    fun onUserEvent(event: UserEvent) {
        when (event) {
            is UserEvent.Verified -> chatParticipantService.createParticipant(
                userId = event.userId,
                username = event.username,
                email = event.email,
            )
            is UserEvent.Created -> Unit
        }
    }
}
```

- **모듈 간 리스너에는 `@Async`가 필수다.** 리스너를 자체 트랜잭션과 함께 자체 (가상) 스레드에서 실행하므로, 소비자의 서비스 메서드가 쓰기를 커밋할 수 있고, 소비자가 실패해도 이미 데이터가 커밋된 발행자의 요청을 실패시키지 않는다.
- 리스너가 호출하는 서비스 메서드는 일반 `@Transactional` 메서드다.
- sealed 이벤트에 대한 `when`은 이 모듈이 무시하는 이벤트에 대해 명시적 `-> Unit` 분기를 둔 망라적(exhaustive) 형태다. `else`는 절대 쓰지 마라: 새 이벤트 타입은 모든 소비자에게 결정을 강제해야 한다.
- 리스너는 멱등해야 한다. 같은 이벤트를 두 번 처리해도 중복이 생기면 안 된다(insert 전에 확인하거나, unique 제약 조건을 사용하라).
- `@EnableAsync`는 `:app`에서 한 번 설정한다(**spring-di-configuration** 참고).

알려진 트레이드오프: 커밋과 리스너 완료 사이에 프로세스가 죽으면 `@Async` 커밋 후 이벤트는 유실되고, 리스너 예외는 로그로만 남는다. 이벤트 유실이 허용되지 않는다면, 그것을 전제로 구현하기 전에 사용자에게 제기하라. 표준 해결책은 영속적 event publication registry(Spring Modulith)이며, 이는 의도적인 프로젝트 결정이다.

---

## 스케줄된 작업

```kotlin
@Scheduled(cron = "\${chirp.user.token-cleanup-cron}")
@Transactional
fun deleteExpiredTokens() {
    emailVerificationTokenRepository.deleteExpiredBefore(Instant.now(clock))
}
```

- 스케줄된 메서드는 데이터를 소유한 서비스에 두며, 같은 트랜잭션 규칙을 따른다.
- Cron 표현식은 코드의 리터럴이 아니라 설정에서 가져온다.
- 앱이 언젠가 둘 이상의 인스턴스에서 실행된다면, 모든 스케줄된 작업에는 분산 락(ShedLock)이 필요하다. 조용히 추가하기보다 사용자에게 이를 알려라.

---

## 로깅

```kotlin
private val logger = LoggerFactory.getLogger(javaClass)

logger.info("Created chat {} with {} participants", chat.id, chat.participants.size)
```

- 문자열 템플릿이 아니라 `{}` placeholder를 쓰는 SLF4J를 사용하라: 메시지는 해당 레벨이 활성화되었을 때만 만들어진다.
- ID와 개수를 로그로 남겨라. 비밀번호, 토큰, API key, 이메일, 전체 요청 페이로드는 절대 로그로 남기지 마라.
- 누군가 반드시 살펴봐야 하는 실패에는 예외와 함께 `error`, 처리된 문제에는 `warn`, 비즈니스 이벤트에는 `info`, 진단에는 `debug`.
- `println`은 쓰지 않는다.

---

## 네이밍 컨벤션

| 대상 | 컨벤션 | 예시 |
|---|---|---|
| 서비스 | `<Concept>Service` | `ChatService` |
| 도메인 모델 | 일반 명사 | `Chat`, `ChatMessage` |
| 도메인 repository 인터페이스 | `<Model>Repository` | `ChatRepository` |
| 기타 외부로 나가는 인터페이스 | 역할 명사 | `FileStorage`, `PushNotificationSender` |
| 도메인 예외 | `<Thing><Problem>Exception` | `ChatNotFoundException` |
| 모듈 내부 이벤트 | `<Thing><PastTenseVerb>Event` | `MessageDeletedEvent` |
| 모듈 간 이벤트 | 과거 시제 하위 타입을 가진 sealed `<Publisher>Event` | `UserEvent.Verified` |
| 모듈 간 리스너 | `<Publisher>EventListener` | `UserEventListener` |

---

## 체크리스트: 서비스 메서드 추가

- [ ] 도메인 모델이나 일반 값을 받고 반환하며, DTO나 Entity는 절대 쓰지 않음
- [ ] `@Transactional`(쓰기) 또는 `@Transactional(readOnly = true)`(읽기)
- [ ] 트랜잭션 안에서 원격 호출 없음. 커밋 후 작업은 이벤트를 거침
- [ ] 모든 실패는 클라이언트에 안전한 메시지를 가진 도메인 예외이며, 모듈의 예외 핸들러에서 매핑됨
- [ ] 어떤 변경보다도 먼저 인가를 검사함
- [ ] 루프 안의 repository 호출 없음
- [ ] 시간은 주입된 `Clock`에서
- [ ] 이벤트는 트랜잭션 안에서 발행됨. 모듈 간 이벤트는 `common`에 정의되고 `@Async @TransactionalEventListener`로 소비됨
- [ ] 페이크를 사용한 단위 테스트(**spring-unit-testing** 참고)와 영속성 경로에 대한 통합 테스트(**spring-integration-testing** 참고)
