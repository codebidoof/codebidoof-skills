---
name: spring-persistence-jpa
description: |
  JPA/Hibernate, Spring Data, Postgres, Flyway를 사용하는 Spring Boot Kotlin 백엔드의 영속성 레이어 - Kotlin JPA Entity, Spring Data repository, 도메인 repository 인터페이스를 구현하는 어댑터, Entity 매퍼, JPQL 쿼리와 fetch join, N+1 회피, keyset 페이지네이션, 낙관적 락, 모듈별 스키마, Flyway 마이그레이션을 다룬다. Entity, 테이블, 컬럼, 인덱스, 연관관계, repository, 쿼리, 마이그레이션을 만들거나 변경할 때, 또는 lazy loading, N+1 쿼리, 스키마 불일치를 디버깅할 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "엔티티", "@Entity", "테이블", "컬럼", "데이터베이스에 필드 추가해 줘", "Repository", "JpaRepository", "Spring Data", "쿼리", "@Query", "JPQL", "JOIN FETCH", "N+1", "지연 로딩", "LazyInitializationException", "마이그레이션", "Flyway", "스키마", "인덱스", "외래 키", "@ManyToOne", "@OneToMany", "@ManyToMany", "낙관적 락".
---

# Spring 영속성 (JPA + Flyway)

## 원칙

- **Entity는 절대 `infra` 밖으로 나가지 않는다.** 서비스는 도메인 repository 인터페이스를 통해 도메인 모델만 본다. `infra`의 어댑터가 Spring Data로 인터페이스를 구현하고 Entity를 도메인 모델로 매핑한다.
- **스키마는 Hibernate가 아니라 Flyway가 소유한다.** dev와 테스트를 포함한 모든 환경에서 `spring.jpa.hibernate.ddl-auto: validate`.
- **각 모듈은 Postgres 스키마 하나를 소유한다**(`chat_service`). 어떤 모듈도 다른 모듈의 테이블을 읽지 않으며, 스키마를 가로지르는 외래 키도 없다.
- **모든 쿼리는 무엇을 로드하는지 명시한다.** 모든 연관관계는 lazy이며 의도적으로 fetch된다.

---

## 패키지 레이아웃 (`infra/database`)

```
infra/database
├── entity/        ChatEntity, ChatMessageEntity
├── repository/    SpringDataChatRepository (Spring Data), JpaChatRepository (adapter)
└── mapper/        ChatEntityMappers.kt
```

| 타입 | 가시성 | 역할 |
|---|---|---|
| `SpringDataChatRepository : JpaRepository<ChatEntity, ChatId>` | `internal` | Spring Data 인터페이스. 쿼리만 담당한다. |
| `JpaChatRepository : ChatRepository` | `@Component` | 어댑터. 도메인 인터페이스를 구현하고, 도메인 모델과 상호 매핑한다. |
| `ChatEntity` | 가능하면 `internal` | 테이블의 JPA 매핑. |

Spring Data 인터페이스와 Entity를 `internal`로 표시하면 다른 모듈이 컴파일 시점에 이들을 건드리지 못한다.

---

## Entity

```kotlin
@Entity
@Table(
    name = "chats",
    schema = "chat_service",
)
class ChatEntity(
    @Id
    var id: ChatId,

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "creator_id", nullable = false)
    var creator: ChatParticipantEntity,

    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
        name = "chat_participants_cross_ref",
        schema = "chat_service",
        joinColumns = [JoinColumn(name = "chat_id")],
        inverseJoinColumns = [JoinColumn(name = "user_id")],
    )
    var participants: MutableSet<ChatParticipantEntity> = mutableSetOf(),

    @Column(name = "created_at", nullable = false, updatable = false)
    var createdAt: Instant,

    @Version
    var version: Long? = null,
)
```

- 일반 `class`이며, **`data class`는 절대 쓰지 않는다**. 생성된 `equals`/`hashCode`/`toString`은 모든 프로퍼티를 읽기 때문에 lazy load를 유발하고, `HashSet` 소속 판정을 깨뜨리며, 양방향 연관관계를 통해 끝없이 재귀할 수 있다.
- 프로퍼티는 `var` 생성자 파라미터다. `kotlin-jpa` 플러그인이 Hibernate에 필요한 no-arg 생성자를 추가하고, 컨벤션 플러그인의 `allOpen` 설정이 프록시를 위해 클래스를 open한다(**spring-module-structure** 참고).
- 모든 Entity에 `@Table(name = ..., schema = ...)`를 붙인다. 테이블 이름은 절대 클래스 이름에서 파생되지 않는다.
- `@Column(nullable = ...)`은 Kotlin 타입과 일치한다: non-null Kotlin 타입은 `nullable = false`, nullable 타입은 `nullable = true`.
- **ID는 애플리케이션이 할당한다**(`UUID`, 서비스가 도메인 모델을 만들 때 설정). `@GeneratedValue`가 없으므로 도메인 모델은 절대 null ID를 갖지 않는다.
- 모든 aggregate root에 `@Version var version: Long? = null`을 둔다. 이것은 업데이트 유실에 대비한 낙관적 락을 제공한다. 또한 Spring Data에 Entity가 새것인지 알려 준다: `null`이면 `persist`, 아니면 `merge`. 이것이 없으면 ID가 할당된 Entity에 대한 `save`는 항상 추가 `SELECT`를 날린다.
- 타임스탬프는 서비스의 `Clock`에서 설정되어 전달된다. `Instant.now()` 기본값도, `@CreationTimestamp`도 쓰지 않는다.
- Enum은 `@Enumerated(EnumType.STRING)`으로 저장하며, ordinal은 절대 쓰지 않는다.
- 컬렉션은 `MutableSet`이므로 Hibernate가 제자리에서 변경을 추적할 수 있다. `List`는 `@OrderColumn`과 함께일 때만 사용하라.
- 비즈니스 로직은 Entity에 두지 않는다. `isExpired`는 도메인 모델에 속한다.

### 연관관계

| 관계 | 매핑 |
|---|---|
| Many-to-one | `@ManyToOne(fetch = FetchType.LAZY, optional = false)` + `@JoinColumn(nullable = false)` |
| One-to-many | 매핑하지 않는 편을 선호한다. 자식 쪽을 부모 ID로 조회하라. 부모가 진정으로 자식의 생명주기를 소유할 때만 매핑하라. |
| Many-to-many | 모듈의 스키마에 명시적 `@JoinTable`을 둔 `@ManyToMany(fetch = FetchType.LAZY)` |
| 다른 모듈의 데이터 참조 | 일반 ID 컬럼(`var userId: UserId`), 연관관계는 절대 쓰지 않는다 |

**`FetchType.EAGER`는 절대 쓰지 마라.** 그리고 `@ManyToOne`/`@OneToOne`에는 **항상** `fetch = LAZY`를 명시적으로 설정하라. JPA는 이것들을 기본적으로 eager로 만들기 때문이다. Eager 연관관계는 모든 쿼리에서 로드되며, JPQL에서는 행마다 추가 쿼리 하나로 바뀐다.

---

## Spring Data Repository

```kotlin
internal interface SpringDataChatRepository : JpaRepository<ChatEntity, ChatId> {

    @Query(
        """
        SELECT DISTINCT c
        FROM ChatEntity c
        JOIN FETCH c.creator
        JOIN FETCH c.participants
        WHERE c.id = :chatId
        AND EXISTS (
            SELECT 1 FROM c.participants p WHERE p.userId = :userId
        )
        """
    )
    fun findByIdForParticipant(chatId: ChatId, userId: UserId): ChatEntity?

    @Query(
        """
        SELECT DISTINCT c
        FROM ChatEntity c
        JOIN FETCH c.creator
        JOIN FETCH c.participants
        WHERE EXISTS (
            SELECT 1 FROM c.participants p WHERE p.userId = :userId
        )
        """
    )
    fun findAllForParticipant(userId: UserId): List<ChatEntity>
}
```

- 단일 결과는 `T?`를 반환하라. `Optional`은 절대 쓰지 말고, `findById(id)` 대신 `findByIdOrNull(id)`를 사용하라.
- 단순 조회에는 파생 쿼리(`findByToken`, `findByUserIdIn`)를 쓴다. 쿼리에 join, fetch, 또는 메서드 이름을 길게 만드는 조건이 필요해지는 순간 JPQL을 쓴 `@Query`를 사용하라.
- 매퍼에 데이터를 공급하는 모든 쿼리는 매퍼가 읽는 연관관계를 정확히 `JOIN FETCH`한다. 그것이 쿼리와 매퍼 사이의 계약이다.
- 대량 업데이트와 삭제는 `@Modifying` + `@Query`를 사용한다. 이것들은 영속성 컨텍스트를 우회하므로, `clearAutomatically = true` 없이 한 트랜잭션 안에서 같은 타입의 로드된 Entity와 절대 섞지 마라.
- 일괄 로드는 `...In` 쿼리나 `findAllById(ids)`를 사용한다. `map`, `forEach`, `for` 루프 안의 repository 호출은 N+1이다.
- 네이티브 SQL은 JPQL로 표현할 수 없는 Postgres 기능에만 쓴다. `nativeQuery = true`로 같은 repository 안에 두라.

---

## 어댑터

어댑터는 도메인 인터페이스를 구현한다. 매핑은 어댑터 안에서, 서비스의 트랜잭션 내에서 일어나므로 어댑터가 읽는 lazy 연관관계는 이미 쿼리에 의해 fetch되어 있다.

```kotlin
@Component
internal class JpaChatRepository(
    private val springDataChatRepository: SpringDataChatRepository,
    private val springDataChatParticipantRepository: SpringDataChatParticipantRepository,
) : ChatRepository {

    override fun findByIdForParticipant(chatId: ChatId, userId: UserId): Chat? {
        return springDataChatRepository.findByIdForParticipant(chatId, userId)?.toChat()
    }

    override fun save(chat: Chat): Chat {
        val participantEntities = springDataChatParticipantRepository
            .findAllById(chat.participants.map { it.userId })
            .toMutableSet()

        val entity = springDataChatRepository.findByIdOrNull(chat.id)
            ?.apply { participants = participantEntities }
            ?: chat.toChatEntity(
                creator = participantEntities.first { it.userId == chat.creator.userId },
                participants = participantEntities,
            )

        return springDataChatRepository.save(entity).toChat()
    }

    // ...
}
```

- 이름: `Jpa<Model>Repository`. Spring Data 인터페이스: `SpringData<Model>Repository`. `Impl`은 절대 쓰지 않는다.
- `save`는 기존 Entity를 로드해 변경된 필드를 그 위에 복사하거나, 새 Entity를 만든다. 그러면 `@Version` 검사가 동시 업데이트를 막아 준다.
- 어댑터에는 `@Transactional`이 없다. 서비스의 트랜잭션 안에서 실행된다.
- 어댑터에는 비즈니스 규칙이 없다. 도메인에 관한 `if`를 작성하고 있다면, 그것은 서비스에 속한다.

---

## Entity 매퍼 (`infra/database/mapper`)

```kotlin
internal fun ChatEntity.toChat(lastMessage: ChatMessage? = null): Chat {
    return Chat(
        id = id,
        creator = creator.toChatParticipant(),
        participants = participants.map { it.toChatParticipant() }.toSet(),
        lastMessage = lastMessage,
        createdAt = createdAt,
    )
}
```

- api 매퍼처럼, 대상 타입의 이름을 딴 확장 함수다.
- `!!`를 쓰지 않는다. 매퍼에 `!!`가 필요하다면 Entity의 nullability가 잘못된 것이다.
- 쿼리가 fetch하지 않은 연관관계를 읽는 매퍼는 N+1이거나 `LazyInitializationException`이다. 매퍼가 아니라 쿼리를 고쳐라.

---

## Keyset 페이지네이션

```kotlin
@Query(
    """
    SELECT m
    FROM ChatMessageEntity m
    JOIN FETCH m.sender
    WHERE m.chatId = :chatId
    AND m.createdAt < :before
    ORDER BY m.createdAt DESC, m.id DESC
    """
)
fun findPageBefore(chatId: ChatId, before: Instant, limit: Limit): List<ChatMessageEntity>
```

- 커서 컬럼과 동점 처리용 ID로 정렬하고, 이에 맞는 인덱스(`(chat_id, created_at DESC, id DESC)`)로 뒷받침하라.
- `Pageable`이 아니라 Spring Data의 `Limit` 파라미터를 사용하라. Offset 페이징은 페이지마다 느려지고, 새 데이터가 들어오면 행을 건너뛰거나 반복한다.

---

## Flyway 마이그레이션

```
chat/src/main/resources/db/migration/chat/
├── V2026_10_13_1200__create_chat_tables.sql
└── V2026_10_20_0930__add_message_index.sql
```

```yaml
spring:
  flyway:
    schemas:
      - user_service
      - chat_service
      - notification_service
    locations:
      - classpath:db/migration/user
      - classpath:db/migration/chat
      - classpath:db/migration/notification
  jpa:
    hibernate:
      ddl-auto: validate
```

- 각 모듈은 마이그레이션을 `src/main/resources/db/migration/<module>`에 둔다. 모듈이 `:app`의 의존성이기 때문에 이것들은 앱의 classpath에 포함된다.
- Flyway 한 번의 실행으로 모든 모듈의 location을 적용한다. 버전은 모든 모듈에 걸쳐 고유해야 하므로, `V1`, `V2`는 절대 쓰지 말고 **타임스탬프 버전**(`V2026_10_13_1200__...`)을 사용하라.
- `spring.flyway.schemas`가 스키마를 생성한다. 첫 번째로 나열된 스키마에는 Flyway의 history 테이블도 들어간다.
- 마이그레이션은 **머지된 후에는 절대 수정하지 않는다**. 실수는 새 마이그레이션으로 고쳐라.
- Entity가 의존하는 모든 테이블, 컬럼, 인덱스, 제약 조건은 마이그레이션으로 생성한다. SQL은 손으로 작성하라. Hibernate가 생성한 DDL을 검토 없이 붙여 넣지 마라.
- 모든 외래 키 컬럼과, 자주 쓰이는 쿼리의 `WHERE`나 `ORDER BY`에 사용되는 모든 컬럼에 인덱스를 걸어라. 인덱스는 `@Table(indexes = ...)`가 아니라 SQL에서 선언한다.
- 변경은 앱의 이전 버전이 아직 실행 중이어도 안전해야 한다: nullable 컬럼을 추가하고, 배포하고, 백필한 뒤, 이후 마이그레이션에서 `NOT NULL`을 추가하라. 컬럼 사용을 중단하는 바로 그 릴리스에서 컬럼 이름을 바꾸거나 삭제하지 마라.

```sql
-- V2026_10_13_1200__create_chat_tables.sql
CREATE TABLE chat_service.chat_participants (
    user_id             UUID PRIMARY KEY,
    username            VARCHAR(20)  NOT NULL UNIQUE,
    email               VARCHAR(320) NOT NULL UNIQUE,
    profile_picture_url TEXT,
    created_at          TIMESTAMPTZ  NOT NULL
);

CREATE TABLE chat_service.chats (
    id         UUID PRIMARY KEY,
    creator_id UUID        NOT NULL REFERENCES chat_service.chat_participants (user_id),
    created_at TIMESTAMPTZ NOT NULL,
    version    BIGINT      NOT NULL
);

CREATE INDEX idx_chats_creator_id ON chat_service.chats (creator_id);
```

모든 `Instant`는 `TIMESTAMPTZ`로 저장하라.

---

## 설정

```yaml
spring:
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
  datasource:
    hikari:
      maximum-pool-size: 10
```

- `open-in-view: false`. Controller나 JSON 직렬화 중의 lazy loading은 N+1을 숨기고 요청 전체 동안 커넥션을 붙잡는다.
- 공유 설정에서 `show_sql`을 켜지 마라. 필요할 때 로컬에서 `logging.level.org.hibernate.SQL: debug`를 켜라.
- 가상 스레드에서는 `maximum-pool-size`가 데이터베이스 작업의 실제 동시성 한도다. 스레드 수가 아니라 데이터베이스의 커넥션 한도에 맞춰 크기를 정하라.

---

## 네이밍 컨벤션

| 대상 | 컨벤션 | 예시 |
|---|---|---|
| Entity | `<Model>Entity` | `ChatEntity` |
| Spring Data 인터페이스 | `SpringData<Model>Repository` | `SpringDataChatRepository` |
| 어댑터 | `Jpa<Model>Repository` | `JpaChatRepository` |
| 매퍼 | 대상 이름을 딴 확장 함수 | `fun ChatEntity.toChat()` |
| 스키마 | `<module>_service` | `chat_service` |
| 테이블 | 복수형 `snake_case` | `chat_messages` |
| 인덱스 | `idx_<table>_<columns>` | `idx_chat_messages_chat_id_created_at` |
| 마이그레이션 | `V<yyyy_MM_dd_HHmm>__<description>.sql` | `V2026_10_13_1200__create_chat_tables.sql` |

---

## 체크리스트: 영속성 추가 또는 변경

- [ ] 모듈의 location에 타임스탬프 버전으로 Flyway 마이그레이션 작성. 이전 앱 버전이 실행 중이어도 안전함
- [ ] Entity는 `@Table(name, schema)`, 할당된 ID, aggregate root의 `@Version`을 가진 일반 클래스임
- [ ] 모든 컬럼에서 Kotlin nullability가 `nullable`과 일치함
- [ ] 모든 연관관계가 `LAZY`임. 다른 모듈에 대한 참조는 일반 ID 컬럼임
- [ ] 쿼리가 매퍼가 읽는 모든 것을 `JOIN FETCH`함. 루프 안의 repository 호출 없음
- [ ] 새 외래 키와 쿼리 필터를 위한 인덱스
- [ ] 도메인 인터페이스 메서드는 서비스가 호출할 때만 추가함. 어댑터는 도메인 모델로 매핑함
- [ ] Testcontainers를 통해 Postgres를 대상으로 한 repository 통합 테스트(**spring-integration-testing** 참고)
