---
name: spring-di-configuration
description: |
  Kotlin 백엔드를 위한 Spring 의존성 주입과 애플리케이션 설정 - 생성자 주입, stereotype 어노테이션, @Configuration과 @Bean 팩토리, 타입이 있는 불변 @ConfigurationProperties, profile과 application.yml 구성, 환경 변수를 통한 시크릿, 주입된 Clock, 상태 없는 singleton bean, Spring 프록시 함정(@Transactional, @Cacheable, @Async와 함께하는 자기 호출). bean을 만들 때, 의존성을 주입할 때, 설정 값이나 프로퍼티를 추가할 때, @Configuration 클래스를 작성할 때, application.yml이나 profile을 건드릴 때, 서드파티 SDK를 연결할 때, 현재 시간을 읽을 때마다 이 스킬을 사용하라. "주입", "빈", "@Component", "@Service", "@Configuration", "@Bean", "@Value", "@ConfigurationProperties", "application.yml", "프로필", "프로퍼티", "환경 변수", "시크릿", "Clock", "Instant.now", "@PostConstruct", "자기 호출", "프록시" 같은 문구에서 트리거하라.
---

# Spring DI와 설정

## 원칙

- **생성자 주입만 사용한다.** 모든 의존성은 `private val` 생성자 파라미터다. `@Autowired`를 붙인 `lateinit var` 없음, 프로퍼티에 `@Value` 없음, setter 주입 없음.
- **Bean은 상태 없는 singleton이다.** 요청별 데이터는 필드가 아니라 로컬 변수와 파라미터에 둔다.
- **설정에는 타입이 있다.** 설정 값은 불변 `@ConfigurationProperties` 클래스에 바인딩되며, `@Value`로 하나씩 읽지 않는다.
- **시간은 주입된 `Clock`에서 온다.** clock 없는 `Instant.now()`는 없다.
- **시크릿은 환경 변수에서 온다.** 커밋된 파일에 절대 나타나지 않는다.

---

## Stereotype

| 클래스 | 어노테이션 | 레이어 |
|---|---|---|
| 비즈니스 로직, 트랜잭션 | `@Service` | `service` |
| Repository 어댑터, HTTP 클라이언트 어댑터, SDK 래퍼 | `@Component` | `infra` |
| REST 컨트롤러 | `@RestController` | `api` |
| 이벤트 리스너, WebSocket 핸들러, 예외 핸들러 | `@Component` / `@RestControllerAdvice` | `api` |
| 어노테이션을 붙일 수 없는 bean(서드파티 타입)을 위한 팩토리 | `@Configuration(proxyBeanMethods = false)` + `@Bean` | bean이 속하는 곳 어디든 |

`@Repository`는 사용하지 않는다. Spring Data 인터페이스에는 어노테이션이 필요 없고, 어댑터 클래스는 평범한 `@Component`다.

---

## 생성자 주입

```kotlin
@Service
class ChatService(
    private val chatRepository: ChatRepository,
    private val chatParticipantRepository: ChatParticipantRepository,
    private val eventPublisher: ApplicationEventPublisher,
    private val clock: Clock,
) {

    // ...
}
```

- **도메인 인터페이스**(`ChatRepository`)를 주입하라. 그것을 구현하는 `infra` 클래스는 절대 주입하지 마라. Spring은 그 인터페이스를 구현하는 단 하나의 `@Component`를 찾는다.
- 두 bean이 하나의 인터페이스를 구현한다면, 그 인터페이스가 너무 넓은 것이다. `@Qualifier`나 `@Primary`에 손을 뻗기 전에 인터페이스를 쪼개라.
- 생성자 파라미터가 ~6개보다 많다면 클래스가 너무 많은 일을 하는 것이다. 쪼개라.
- 순환 의존성은 설계 오류다. Spring Boot는 순환 의존성이 있으면 시작을 거부한다. `spring.main.allow-circular-references`를 절대 활성화하지 마라.

---

## `@Configuration`과 `@Bean`

bean이 서드파티 타입이거나, 생성 로직이 필요하거나, 초기화가 필요할 때 `@Bean` 메서드를 사용하라:

```kotlin
@Configuration(proxyBeanMethods = false)
class FirebaseConfig {

    @Bean
    fun firebaseMessaging(properties: FirebaseProperties, resourceLoader: ResourceLoader): FirebaseMessaging {
        val credentials = resourceLoader.getResource(properties.credentialsPath).inputStream.use {
            GoogleCredentials.fromStream(it)
        }
        val app = FirebaseApp.initializeApp(
            FirebaseOptions.builder().setCredentials(credentials).build()
        )
        return FirebaseMessaging.getInstance(app)
    }
}
```

- **항상** `proxyBeanMethods = false`. bean은 메서드 파라미터를 통해 서로를 참조하며, 다른 `@Bean` 메서드를 호출해서 참조하지 않는다.
- SDK는 서비스의 `@PostConstruct`가 아니라 `@Bean` 메서드에서 초기화하라. 그러면 소비자는 준비된 SDK 클라이언트를 주입받고, 테스트는 다른 bean을 제공할 수 있다.
- `@Configuration` 클래스는 자신이 만드는 bean의 레이어에 둔다: SDK 클라이언트는 `infra/config`, 횡단 관심사 bean은 `:app`.

### `:app`의 횡단 관심사 bean

```kotlin
@Configuration(proxyBeanMethods = false)
@EnableScheduling
@EnableAsync
class ApplicationConfig {

    @Bean
    fun clock(): Clock = Clock.systemUTC()
}
```

```kotlin
@SpringBootApplication
@ConfigurationPropertiesScan
class ChirpApplication

fun main(args: Array<String>) {
    runApplication<ChirpApplication>(*args)
}
```

---

## 타입이 있는 설정 프로퍼티

관심사당 프로퍼티 클래스 하나이며, 불변이고, 시작 시 검증된다:

```kotlin
@ConfigurationProperties(prefix = "chirp.email")
@Validated
data class EmailProperties(
    @field:NotBlank
    val from: String,
    @field:NotBlank
    val baseUrl: String,
    val verificationExpiry: Duration = Duration.ofHours(24),
    val passwordResetExpiry: Duration = Duration.ofMinutes(30),
)
```

```yaml
chirp:
  email:
    from: mail@example.com
    base-url: "https://chirp.example.com"
    verification-expiry: 24h
    password-reset-expiry: 30m
```

- `val` 프로퍼티와 단일 생성자. Spring은 생성자를 통해 바인딩한다. `var` 없음, 클래스에 `@Configuration` 없음.
- 애플리케이션 클래스의 `@ConfigurationPropertiesScan`이 모든 프로퍼티 클래스를 등록한다. 클래스마다 `@EnableConfigurationProperties`를 추가하지 마라.
- `Long` 분 단위 값이나 쉼표로 구분된 문자열 대신 `Duration`, `DataSize`, enum, 리스트를 사용하라. 그러면 단위가 프로퍼티 이름(`expiry-minutes`)이 아니라 YAML 값(`30m`)에 있게 된다.
- Prefix: 자체 프로퍼티는 `<app>.<module>.<concern>`(`chirp.chat.storage`). 서드파티 SDK 설정도 같은 체계를 따르며(`chirp.notification.firebase`), `firebase:` 같은 맨 최상위 key는 절대 쓰지 않는다.
- 값이 필요한 곳에 프로퍼티 클래스를 주입하라. 프로퍼티 클래스는 그것을 사용하는 레이어에 두며, 보통 `infra/config`나 `service`다.

`@Value`는 단일 일회성 값을 위해 `@Configuration` 클래스의 `@Bean` 메서드 파라미터에서만 허용된다. 같은 prefix에서 두 개의 값이 필요하다면 프로퍼티 클래스를 작성하라.

---

## application.yml 구성

```
app/src/main/resources/
├── application.yml          ← Shared defaults for every environment
├── application-dev.yml      ← Local development overrides
└── application-prod.yml     ← Production overrides
```

- `application.yml`은 구조와 안전한 기본값을 담는다. profile 파일은 재정의만 한다.
- **시크릿은 언제나 기본값 없는 `${ENV_VAR}` 참조로만 쓴다.** 그래야 시크릿이 누락되었을 때 빈 값으로 실행되는 대신 시작 시 실패한다: `password: ${POSTGRES_PASSWORD}`.
- 환경마다 다른 호스트, 포트, URL은 profile 파일이나 환경 변수에 둔다. 어디서나 같은 값은 `application.yml`에 둔다.
- 비즈니스 모듈은 `application.yml`을 포함하지 않는다. 그들의 설정은 `:app`에 모듈의 prefix 아래로 들어가므로, 한 곳에서 앱 전체 설정을 볼 수 있다.
- `application.yml`에 항상 설정하라:

```yaml
spring:
  threads:
    virtual:
      enabled: true
  jpa:
    open-in-view: false
```

---

## 시간 — 주입된 `Clock`

현재 시간을 읽는 모든 클래스는 생성자에서 `java.time.Clock`을 받는다:

```kotlin
val expiresAt = Instant.now(clock).plus(properties.verificationExpiry)
```

- 프로덕션은 `ApplicationConfig`에서 `Clock.systemUTC()`를 받는다. 테스트는 페이크(fake) clock을 전달한다(**spring-unit-testing** 참고).
- 검사를 위해 "지금"이 필요한 도메인 모델은 그것을 파라미터로 받는다: `fun isExpired(now: Instant) = now >= expiresAt`. 스스로 clock을 읽지 않는다.
- 엔티티와 DTO의 기본 파라미터 값(`createdAt: Instant = Instant.now()`)도 허용되지 않는다. 서비스가 자신의 clock으로 타임스탬프를 설정한다.

---

## 상태 없는 Singleton

singleton bean은 많은 요청 스레드에서 동시에 호출된다.

- bean에 `var` 필드와 `mutableListOf()` / `HashMap` 필드를 두지 마라.
- bean이 반드시 상태를 가져야 한다면(WebSocket 세션 레지스트리, 메모리 내 재시도 큐), `java.util.concurrent` 타입(`ConcurrentHashMap`, `ConcurrentHashMap.newKeySet()`, atomic)을 사용하고 모든 복합 업데이트를 하나의 원자적 호출(`compute`, `merge`) 안에 두어라.
- 재시작 후에도 살아남아야 하거나 인스턴스 간에 공유되어야 하는 상태는 bean이 아니라 데이터베이스나 Redis에 속한다.

---

## 프록시 함정

`@Transactional`, `@Cacheable`, `@CacheEvict`, `@Async`, `@Retryable`은 Spring 프록시를 통해 작동한다. bean의 한 메서드에서 **같은 bean의** 다른 메서드로의 호출은 프록시를 우회하며, 어노테이션은 조용히 아무 일도 하지 않는다.

```kotlin
@Service
class ChatMessageService(...) {

    fun deleteMessage(...) {
        // ...
        evictCache(chatId)   // ❌ self-invocation: @CacheEvict is ignored
    }

    @CacheEvict("messages", key = "#chatId")
    fun evictCache(chatId: ChatId) = Unit
}
```

어노테이션이 붙은 메서드를 그 일을 맡은 bean으로 옮기고, 그 bean을 호출하는 방식으로 고쳐라. bean을 자기 자신에게 주입하지 말고, `AopContext.currentProxy()`도 사용하지 마라.

어노테이션이 붙은 메서드는 또한 `public`이어야 하고 open 클래스 안에 있어야 한다. `kotlin-spring` 컴파일러 플러그인이 `@Component`, `@Service`, `@Configuration`, `@Transactional` 클래스를 자동으로 open하므로, 손으로 `open`을 추가하지 마라.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| `@Configuration` 클래스 | `<Concern>Config` | `FirebaseConfig`, `SecurityConfig` |
| `@ConfigurationProperties` 클래스 | `<Concern>Properties` | `EmailProperties`, `StorageProperties` |
| 프로퍼티 prefix | `<app>.<module>.<concern>` | `chirp.chat.storage` |
| 환경 변수 | `SCREAMING_SNAKE_CASE` | `SUPABASE_SERVICE_KEY` |
| 도메인 인터페이스의 구현 | 무엇이 그것을 고유하게 만드는지 설명하고, `Impl`은 쓰지 않는다 | `JpaChatRepository`, `SupabaseFileStorage` |

---

## 체크리스트: Bean 또는 설정 값 추가

- [ ] 의존성은 생성자 파라미터이며, 도메인 인터페이스가 있으면 그 타입으로 선언한다
- [ ] 가변 필드가 없거나, 원자적 업데이트를 하는 스레드 안전한 필드만 있다
- [ ] 설정 값은 `@Validated`가 붙은 `<Concern>Properties` 클래스를 통해 바인딩되며, `@Value` 필드는 절대 쓰지 않는다
- [ ] 시크릿은 기본값 없는 `${ENV_VAR}`로 참조한다
- [ ] 현재 시간은 주입된 `Clock`에서 온다
- [ ] bean에서 자신의 `@Transactional` / `@Cacheable` / `@Async` 메서드로의 호출이 없다
