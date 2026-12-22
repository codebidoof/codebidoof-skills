---
name: spring-integration-testing
description: |
  Spring Boot Kotlin 백엔드를 위한 통합 테스트와 엔드투엔드 테스트 - @ServiceConnection을 사용하는 Testcontainers 기반의 실제 Postgres, Flyway로 마이그레이션된 스키마, @DataJpaTest 어댑터 테스트, 실제 영속성, 트랜잭션, 이벤트를 갖춘 서비스에 대한 모듈 수준의 @SpringBootTest 테스트, HTTP 서비스 클라이언트를 위한 WireMock 테스트, 그리고 실행 중인 서버를 대상으로 RestTestClient를 사용하는 :app의 전체 앱 E2E 테스트. 페이크(fake)는 시스템을 벗어나는 경계(서드파티 API, 이메일, 푸시)만 대체한다. 이것들은 코드베이스에서 가장 가치 있는 테스트다. 데이터베이스, 쿼리, 마이그레이션, 트랜잭션, 이벤트 리스너, 보안 규칙, JSON 직렬화, 외부 HTTP API, 또는 전체 HTTP 흐름을 건드리는 테스트를 작성할 때마다 이 스킬을 사용하라. "통합 테스트", "E2E 테스트", "엔드투엔드", "엔드포인트 테스트해 줘", "API 테스트해 줘", "Repository 테스트해 줘", "쿼리 테스트해 줘", "Testcontainers", "@SpringBootTest", "@DataJpaTest", "RestTestClient", "MockMvc", "WireMock", "실제 데이터베이스로 테스트해 줘", "마이그레이션 테스트해 줘", "트랜잭션 테스트해 줘", "이벤트 리스너 테스트해 줘" 같은 문구에서 트리거하라.
---

# Spring 통합 및 E2E 테스트

**spring-unit-testing**과 같은 적대적 방법론이 적용된다: 먼저 계약에서 파괴 벡터(break vector)를 열거하고, 테스트당 하나의 구별되는 각도를 둔다. 이 스킬은 실제 경계를 넘는 테스트를 다룬다. 이 테스트들은 단위 테스트가 잡을 수 없는 것을 잡는다: 잘못된 쿼리, 누락된 마이그레이션, 롤백되지 않는 트랜잭션, 절대 발생하지 않는 이벤트, 보안 구멍, 깨진 JSON.

## 테스트 유형

| 유형 | 위치 | Spring context | 실제 | 페이크 |
|---|---|---|---|---|
| **영속성** | 모듈 `src/test` | `@DataJpaTest` | Postgres, Flyway, 엔티티, Spring Data, 어댑터 | — |
| **모듈 통합** | 모듈 `src/test` | 모듈의 테스트 앱을 쓴 `@SpringBootTest` | 서비스, 어댑터, Postgres, 트랜잭션, 내부 이벤트 | 원격 제공자, `Clock` |
| **HTTP 클라이언트** | 모듈 `src/test` | 모듈의 테스트 앱을 쓴 `@SpringBootTest` | HTTP 서비스 클라이언트, 어댑터, JSON | 제공자 (WireMock) |
| **E2E** | `:app` `src/test` | `@SpringBootTest(RANDOM_PORT)` | 모든 것: 보안, 컨트롤러, 모든 모듈, 이벤트, Postgres | 원격 제공자, `Clock` |

모두에 적용되는 규칙:

- **H2가 아니라 항상 실제 Postgres.** H2는 Postgres가 거부하는 SQL을 받아들이고, 그 반대도 마찬가지다.
- 스키마는 **실제 Flyway 마이그레이션**에서 나온다. `ddl-auto: validate`는 켜진 채로 두어, 엔티티와 그 마이그레이션이 일치하지 않으면 테스트가 실패하게 한다.
- 시스템을 벗어나는 경계만 페이크로 대체한다: 서드파티 HTTP API, 이메일, 푸시 알림. 페이크는 **도메인 인터페이스**(`FileStorage`, `EmailSender`)를 대체하며, 중간에 있는 클래스는 절대 대체하지 않는다.
- Mockito 없음, `@MockitoBean` 없음. 페이크는 bean으로 등록된다.
- assertion에는 AssertK, 비동기 작업 대기에는 Awaitility. `Thread.sleep`은 절대 쓰지 마라.

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` / `@ParameterizedTest` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 동작을 설명하는 백틱 문장으로 써라: `` `채팅에 없는 사용자는 404와 CHAT_NOT_FOUND를 받는다` ``.
- `@DisplayName`에만 한국어를 쓰고 메서드명을 영어로 두지 마라. 메서드명 자체가 한국어여야 한다.
- 코드 식별자와 고유 명칭(`StorageUnavailableException`, `CHAT_NOT_FOUND`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

---

## 의존성

```toml
[versions]
wiremock = "3.13.1"

[libraries]
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test" }
spring-boot-starter-data-jpa-test = { module = "org.springframework.boot:spring-boot-starter-data-jpa-test" }
spring-boot-starter-security-test = { module = "org.springframework.boot:spring-boot-starter-security-test" }
spring-boot-testcontainers = { module = "org.springframework.boot:spring-boot-testcontainers" }
testcontainers-postgresql = { module = "org.testcontainers:testcontainers-postgresql" }
testcontainers-junit-jupiter = { module = "org.testcontainers:testcontainers-junit-jupiter" }
awaitility-kotlin = { module = "org.awaitility:awaitility-kotlin" }
wiremock = { module = "org.wiremock:wiremock-standalone", version.ref = "wiremock" }
```

추가하기 전에 최신 WireMock 버전을 확인하라. 나머지는 Spring Boot BOM이 관리한다.

---

## 공유 테스트 인프라 (`:common` test fixtures)

```kotlin
// common/build.gradle.kts
dependencies {
    testFixturesApi(libs.spring.boot.testcontainers)
    testFixturesApi(libs.testcontainers.postgresql)
    testFixturesApi(libs.spring.boot.starter.test)
    testFixturesApi(libs.awaitility.kotlin)
}
```

### Postgres 컨테이너

```kotlin
@TestConfiguration(proxyBeanMethods = false)
class PostgresTestConfig {

    @Bean
    @ServiceConnection
    fun postgresContainer(): PostgreSQLContainer = PostgreSQLContainer("postgres:17-alpine")
}
```

- `@ServiceConnection`이 datasource를 컨테이너로 향하게 한다. 데이터베이스 URL을 위한 `@DynamicPropertySource`는 쓰지 않는다.
- 프로덕션과 같은 Postgres 메이저 버전을 사용하라.
- 컨테이너는 bean이므로, 캐시된 Spring context만큼 오래 산다. 같은 설정을 가진 모든 테스트 클래스는 하나의 컨테이너와 하나의 context를 재사용한다. Spring이 캐시할 수 있도록 클래스 간 테스트 설정을 동일하게 유지하라.

### 데이터베이스 클리너

```kotlin
class DatabaseCleaner(
    private val jdbcTemplate: JdbcTemplate,
) {

    fun clean(vararg schemas: String) {
        val tables = jdbcTemplate.queryForList(
            """
            SELECT table_schema || '.' || table_name
            FROM information_schema.tables
            WHERE table_schema IN (${schemas.joinToString { "'$it'" }})
            AND table_type = 'BASE TABLE'
            AND table_name <> 'flyway_schema_history'
            """,
            String::class.java,
        )
        if (tables.isNotEmpty()) {
            jdbcTemplate.execute("TRUNCATE ${tables.joinToString()} CASCADE")
        }
    }
}
```

`@SpringBootTest` 테스트는 `@Transactional`이 **아니다**. 테스트가 관리하는 트랜잭션은 절대 커밋되지 않으므로, `@TransactionalEventListener`는 절대 실행되지 않고 롤백 동작을 관찰할 수 없다. 대신 `@BeforeEach`에서 모듈의 스키마를 정리하라.

---

## 모듈 테스트 애플리케이션

`@DataJpaTest`와 `@SpringBootTest`에는 `@SpringBootConfiguration`이 필요하다. 각 비즈니스 모듈은 테스트 소스의 모듈 루트 패키지에 하나를 가진다:

```kotlin
// chat/src/test/kotlin/com/<company>/<app>/chat/ChatTestApplication.kt
@SpringBootApplication
@ConfigurationPropertiesScan
@Import(PostgresTestConfig::class, ChatTestConfig::class)
class ChatTestApplication
```

```kotlin
@TestConfiguration(proxyBeanMethods = false)
@EnableAsync
class ChatTestConfig {

    @Bean
    fun clock(): MutableClock = MutableClock()

    @Bean
    @Primary
    fun fakeFileStorage(): FakeFileStorage = FakeFileStorage()

    @Bean
    fun databaseCleaner(jdbcTemplate: JdbcTemplate) = DatabaseCleaner(jdbcTemplate)
}
```

```yaml
# chat/src/test/resources/application.yml
spring:
  flyway:
    schemas: [chat_service]
    locations: [classpath:db/migration/chat]
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
  threads:
    virtual:
      enabled: true
  http:
    serviceclient:
      supabase:
        base-url: "http://localhost:1"

chirp:
  chat:
    supabase:
      service-key: test-key
      bucket: test-bucket
      public-url: "http://localhost:1/public"
```

- 모듈의 테스트 앱은 모듈 자체 패키지만 스캔하므로, 모듈 테스트는 빠르게 시작하며 모듈이 몰래 다른 모듈에 의존하지 않음을 증명한다.
- `FakeFileStorage`는 단위 테스트가 사용하는 것과 같은 메모리 내 페이크다. `@Primary` bean으로서 `FileStorage`가 주입되는 곳 어디서나 우선한다. 실제 `SupabaseFileStorage`도 여전히 생성되므로, 테스트 설정이 도달할 수 없는 URL을 가리키는 더미 프로퍼티를 그것에 주는 것이다. WireMock 테스트만 그것과 직접 통신한다.

---

## 영속성 테스트 (`@DataJpaTest`)

각 어댑터를 실제 데이터베이스를 대상으로 테스트하라:

```kotlin
@DataJpaTest
@Import(JpaChatRepository::class, JpaChatParticipantRepository::class)
class JpaChatRepositoryTest @Autowired constructor(
    private val chatRepository: JpaChatRepository,
    private val participantRepository: JpaChatParticipantRepository,
    private val entityManager: TestEntityManager,
) {

    @Test
    fun `findByIdForParticipant는 멤버가 아닌 사용자에게 채팅을 숨긴다`() {
        val alice = participantRepository.save(participant("alice"))
        val bob = participantRepository.save(participant("bob"))
        val carol = participantRepository.save(participant("carol"))
        val chat = chatRepository.save(chat(creator = alice, participants = setOf(alice, bob)))
        entityManager.flush()
        entityManager.clear()

        assertThat(chatRepository.findByIdForParticipant(chat.id, carol.userId)).isNull()
        assertThat(chatRepository.findByIdForParticipant(chat.id, bob.userId)?.participants)
            .isNotNull()
            .containsExactlyInAnyOrder(alice, bob)
    }
}
```

- `@DataJpaTest`는 각 테스트 후 롤백하며, 여기서는 그래도 괜찮다: 커밋에 의존하는 것이 없다.
- **쓰기와 읽기 사이에 항상 `flush()`와 `clear()`를 하라.** 그렇지 않으면 읽기가 persistence context에서 제공되어 네 쿼리가 절대 실행되지 않는다.
- 데이터베이스가 결정하는 것을 테스트하라: 쿼리 필터와 정렬, keyset 페이지네이션 경계(`createdAt`이 같은 경우), unique 제약(`flush()` 시 예외를 기대하라), cascade, `@Version` 충돌, 그리고 mapper가 fetch되지 않은 lazy 연관관계에 접근하지 않는지(`clear()` 먼저, 그다음 매핑).
- `@Autowired constructor`를 쓴 생성자 주입은 `@Autowired`가 등장하는 유일한 곳이다: 테스트 인스턴스는 Spring이 아니라 JUnit이 만든다.

---

## 모듈 통합 테스트

실제 어댑터와 실제 트랜잭션을 갖춘 서비스:

```kotlin
@SpringBootTest(classes = [ChatTestApplication::class])
@RecordApplicationEvents
class ChatServiceIntegrationTest @Autowired constructor(
    private val chatService: ChatService,
    private val chatRepository: ChatRepository,
    private val participantRepository: ChatParticipantRepository,
    private val databaseCleaner: DatabaseCleaner,
    private val events: ApplicationEvents,
) {

    @BeforeEach
    fun setUp() {
        databaseCleaner.clean("chat_service")
    }

    @Test
    fun `참가자 추가에 실패하면 데이터베이스의 채팅은 그대로 유지된다`() {
        val alice = participantRepository.save(participant("alice"))
        val chat = chatRepository.save(chat(creator = alice, participants = setOf(alice)))

        assertFailure {
            chatService.addParticipants(chat.id, requestUserId = alice.userId, userIds = setOf(UUID.randomUUID()))
        }.isInstanceOf<ChatParticipantNotFoundException>()

        assertThat(chatRepository.findById(chat.id)!!.participants).containsExactly(alice)
        assertThat(events.stream(ChatParticipantsJoinedEvent::class.java).count()).isEqualTo(0L)
    }
}
```

실제 트랜잭션만이 보여줄 수 있는 것에 이 테스트를 사용하라: 실패 시 롤백, 올바른 도메인 예외로 드러나는 제약 위반, 커밋 후에만 발행되는 이벤트, 두 동시 업데이트 간의 `@Version` 충돌, 예약된 정리 작업.

### 비동기 이벤트 리스너

모듈 간 리스너는 커밋 후 `@Async`로 실행된다. 실제 트랜잭션 안에서 이벤트를 발행하고(`TransactionTemplate`과 `ApplicationEventPublisher`를 주입하라), 그다음 결과를 기다려라. sleep하지 마라:

```kotlin
transactionTemplate.executeWithoutResult {
    eventPublisher.publishEvent(UserEvent.Verified(userId = userId, email = "alice@example.com", username = "alice"))
}

await atMost Duration.ofSeconds(5) untilAsserted {
    assertThat(participantRepository.findById(userId)).isNotNull()
}
```

**같은 이벤트를 두 번** 처리해도 행이 두 개가 아니라 하나 남는지도 테스트하라.

---

## HTTP 클라이언트 테스트 (WireMock)

```kotlin
@SpringBootTest(classes = [ChatTestApplication::class])
class SupabaseFileStorageTest @Autowired constructor(
    private val fileStorage: SupabaseFileStorage,
) {

    companion object {

        @JvmField
        @RegisterExtension
        val wireMock: WireMockExtension = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort())
            .build()

        @JvmStatic
        @DynamicPropertySource
        fun properties(registry: DynamicPropertyRegistry) {
            registry.add("spring.http.serviceclient.supabase.base-url") { wireMock.baseUrl() }
            registry.add("chirp.chat.supabase.service-key") { "test-key" }
        }
    }

    @Test
    fun `Supabase의 503 응답은 StorageUnavailableException으로 변환된다`() {
        wireMock.stubFor(post(urlPathMatching("/storage/v1/object/upload/sign/.*")).willReturn(serviceUnavailable()))

        assertFailure { fileStorage.createUploadUrl("avatar.png", Duration.ofMinutes(5)) }
            .isInstanceOf<StorageUnavailableException>()
    }

    @Test
    fun `요청에 서비스 키를 담아 보낸다`() {
        wireMock.stubFor(delete(anyUrl()).willReturn(ok()))

        fileStorage.delete("avatar.png")

        wireMock.verify(deleteRequestedFor(anyUrl()).withHeader("Authorization", equalTo("Bearer test-key")))
    }
}
```

- 이곳이 실제 제공자 어댑터가 실행되는 유일한 곳이다. 이 테스트의 context에 명시적으로 포함하고, 다른 모든 테스트에서는 빼라.
- 다룰 것: 정확한 경로와 메서드, 인증 헤더, 요청 본문 형태, 응답 매핑, 모든 오류 변환(중요한 `4xx`, `5xx`, read timeout을 넘는 `withFixedDelay`를 통한 타임아웃, 잘못된 형식의 본문).
- 실제 제공자 응답을 stub에 복사하라. 손으로 지어낸 응답은 통합이 아니라 네 가정을 테스트할 뿐이다.

---

## E2E 테스트 (`:app`)

무작위 포트에서 실행되는 전체 앱을 실제 HTTP로 호출한다:

```kotlin
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(PostgresTestConfig::class, E2eTestConfig::class)
abstract class E2eTest {

    @LocalServerPort
    private var port: Int = 0

    @Autowired
    private lateinit var databaseCleaner: DatabaseCleaner

    @Autowired
    protected lateinit var clock: MutableClock

    @Autowired
    protected lateinit var fakeEmailSender: FakeEmailSender

    protected lateinit var client: RestTestClient

    @BeforeEach
    fun setUpE2e() {
        databaseCleaner.clean("user_service", "chat_service", "notification_service")
        client = RestTestClient.bindToServer().baseUrl("http://localhost:$port").build()
    }
}
```

```kotlin
@TestConfiguration(proxyBeanMethods = false)
class E2eTestConfig {

    @Bean
    @Primary
    fun testClock(): MutableClock = MutableClock()

    @Bean
    @Primary
    fun fakeFileStorage(): FakeFileStorage = FakeFileStorage()

    @Bean
    @Primary
    fun fakeEmailSender(): FakeEmailSender = FakeEmailSender()

    @Bean
    fun databaseCleaner(jdbcTemplate: JdbcTemplate) = DatabaseCleaner(jdbcTemplate)
}
```

- 추상 기본 클래스 하나를 두어, 모든 E2E 클래스가 캐시된 context 하나와 컨테이너 하나를 공유한다.
- 기본 클래스의 필드 주입은 테스트 클래스에 대해 허용되는 예외다.
- `@Primary` 페이크는 시스템을 벗어나는 모든 경계에서 실제 어댑터보다 우선한다.

### 인증 헬퍼

```kotlin
protected fun registerAndLogin(username: String): AuthenticatedUserDto {
    val email = "$username@example.com"
    client.post().uri("/api/auth/register")
        .body(RegisterRequest(email = email, username = username, password = "Secret123!"))
        .exchange()
        .expectStatus().is2xxSuccessful

    val token = fakeEmailSender.lastVerificationTokenFor(email)
    client.get().uri("/api/auth/verify?token=$token").exchange().expectStatus().isOk

    return client.post().uri("/api/auth/login")
        .body(LoginRequest(email = email, password = "Secret123!"))
        .exchange()
        .expectStatus().isOk
        .expectBody<AuthenticatedUserDto>()
        .returnResult()
        .responseBody!!
}
```

토큰은 실제 로그인 흐름에서 나오므로, 테스트가 보안도 함께 다룬다. 인증 객체를 손으로 만들지 마라.

### 예시

```kotlin
class ChatE2eTest : E2eTest() {

    @Test
    fun `채팅에 없는 사용자는 404와 CHAT_NOT_FOUND를 받는다`() {
        val alice = registerAndLogin("alice")
        val bob = registerAndLogin("bob")
        val mallory = registerAndLogin("mallory")
        val chat = createChat(alice, otherUserIds = listOf(bob.user.id))

        client.get().uri("/api/chats/${chat.id}")
            .header(HttpHeaders.AUTHORIZATION, "Bearer ${mallory.accessToken}")
            .exchange()
            .expectStatus().isNotFound
            .expectBody()
            .jsonPath("$.code").isEqualTo("CHAT_NOT_FOUND")
    }

    @Test
    fun `채팅 엔드포인트는 토큰을 요구한다`() {
        client.get().uri("/api/chats")
            .exchange()
            .expectStatus().isUnauthorized
    }
}
```

E2E 테스트가 반드시 다뤄야 하는 것:

- 모든 엔드포인트: 클라이언트가 JSON을 보는 그대로의 성공 status와 본문 형태.
- 엔드포인트가 반환할 수 있는 모든 오류 `code`와 그 status.
- 모든 보호된 라우트에서 토큰 없이 `401`; 다른 사용자의 리소스에 대해 `404`/`403`.
- 검증: 엔드포인트당 하나의 유효하지 않은 본문이 필드 이름과 함께 `400 VALIDATION_FAILED`를 반환한다.
- 모듈 간 흐름: 한 모듈의 동작이 다른 모듈에 나타난다(회원가입 → 인증 → 사용자가 채팅 참가자로 나타남). 비동기 단계에는 Awaitility를 사용한다.
- `clock.advanceBy(...)`를 사용한 시간 의존 흐름: 토큰 만료, refresh token 회전.

---

## 실행

| 범위 | 명령 |
|---|---|
| 모듈 하나 (단위 + 통합) | `./gradlew :chat:test` |
| E2E | `./gradlew :app:test` |
| 전체 | `./gradlew test` |

Testcontainers를 위해 Docker가 반드시 실행 중이어야 한다.

---

## 안티패턴

| 안티패턴 | 대신 할 일 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로) |
| H2 또는 임베디드 데이터베이스 | Testcontainers를 통한 Postgres |
| 테스트에서 `ddl-auto: create-drop` | `ddl-auto: validate`와 함께 실제 Flyway 마이그레이션 |
| `@SpringBootTest` 테스트에 `@Transactional` | `@BeforeEach`에서 스키마를 정리하라; 트랜잭션이 커밋되게 두어라 |
| `@DataJpaTest`에서 `flush()` + `clear()` 없이 다시 읽기 | 쿼리가 실제로 실행되도록 flush하고 clear하라 |
| `@MockitoBean` / Mockito | 도메인 인터페이스의 `@Primary` 페이크 bean |
| 실제 서드파티 API 호출 | E2E에서는 페이크, 어댑터 테스트에서는 WireMock |
| 비동기 리스너를 위한 `Thread.sleep` | Awaitility `untilAsserted` |
| 테스트 클래스마다 다른 `@Import` / 프로퍼티 세트 | context가 캐시되도록 테스트 유형당 하나의 공유 설정 |
| E2E 테스트에서 `SecurityContext`를 손으로 만들기 | 로그인 흐름에서 나온 실제 토큰 |
| 오류의 status 코드만 assert | ProblemDetail `code`도 assert하라 |
