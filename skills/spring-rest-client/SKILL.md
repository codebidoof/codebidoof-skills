---
name: spring-rest-client
description: |
  Spring Boot 4 Kotlin 백엔드에서 선언적 HTTP service client로 서드파티 HTTP API를 호출하는 방법 - RestClient 기반의 @HttpExchange 인터페이스, @ImportHttpServices 그룹, base URL과 타임아웃을 위한 spring.http.serviceclient 프로퍼티, RestClientHttpServiceGroupConfigurer를 통한 인증 헤더, 제공자 DTO, 도메인 인터페이스 뒤의 어댑터, 에러 변환, 재시도를 다룬다. 외부 API나 SaaS(스토리지, 결제, 이메일 제공자, 지도, AI API)를 연동할 때, HTTP 클라이언트를 작성할 때, 나가는 REST 호출을 추가할 때, base URL이나 타임아웃을 설정할 때, 원격 서비스의 에러를 처리할 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "API 호출해 줘", "외부 API", "서드파티", "HTTP 클라이언트", "REST 클라이언트", "RestClient", "@HttpExchange", "@GetExchange", "@PostExchange", "HTTP 인터페이스", "ImportHttpServices", "기본 URL", "타임아웃", "연동해 줘", "웹훅 호출", "API 키 헤더".
---

# Spring REST Client (HTTP 서비스 클라이언트)

## 원칙

- **선언적 클라이언트.** 모든 외부 API는 `@HttpExchange`가 붙은 Kotlin 인터페이스이며, `RestClient`가 뒷받침한다. 비즈니스 코드에 손으로 작성한 `.get().uri().retrieve()` 체인을 두지 않는다.
- **외부 API는 도메인 인터페이스 뒤에 숨는다.** 서비스는 Supabase가 아니라 `FileStorage`에 의존한다. HTTP 인터페이스와 그 DTO는 `infra`에 머문다.
- **모든 원격 실패는 어댑터에서 도메인 예외가 된다.** 어떤 `RestClientException`도 `infra` 밖으로 새어 나가지 않는다.
- **모든 클라이언트는 명시적 타임아웃을 가진다.**
- **데이터베이스 트랜잭션 안에서 원격 호출을 하지 않는다**(**spring-service-layer** 참고).

---

## 의존성

```kotlin
// <module>/build.gradle.kts
implementation(libs.spring.boot.starter.restclient)
```

---

## 레이아웃

```
chat
├── domain/storage/FileStorage.kt                ← Interface the service uses
└── infra/http/supabase/
    ├── SupabaseStorageApi.kt                    ← @HttpExchange interface
    ├── SupabaseDtos.kt                          ← Provider request/response DTOs (internal)
    ├── SupabaseFileStorage.kt                   ← Adapter: implements FileStorage
    ├── SupabaseClientConfig.kt                  ← @ImportHttpServices + auth configurer
    └── SupabaseProperties.kt                    ← @ConfigurationProperties
```

제공자마다 패키지 하나. HTTP 인터페이스, 그 DTO, 어댑터는 `internal`이므로 다른 모듈은 접근할 수 없다. 그래도 Spring은 이들을 찾아 주입한다.

---

## 도메인 인터페이스

```kotlin
interface FileStorage {

    fun createUploadUrl(path: String, expiresIn: Duration): UploadUrl
    fun delete(path: String)
}
```

도메인 용어로 말하라. 제공자 이름도, HTTP 타입도, 제공자 DTO도 두지 않는다.

---

## HTTP 인터페이스

```kotlin
@HttpExchange("/storage/v1/object")
internal interface SupabaseStorageApi {

    @PostExchange("/upload/sign/{bucket}/{fileName}")
    fun createSignedUploadUrl(
        @PathVariable bucket: String,
        @PathVariable fileName: String,
        @RequestBody body: CreateSignedUploadUrlRequest,
    ): SignedUploadUrlResponse

    @DeleteExchange("/{bucket}/{fileName}")
    fun deleteObject(
        @PathVariable bucket: String,
        @PathVariable fileName: String,
    )
}
```

```kotlin
internal data class CreateSignedUploadUrlRequest(
    val expiresIn: Long,
)

internal data class SignedUploadUrlResponse(
    val url: String,
)
```

- 제공자 DTO는 제공자의 JSON을 정확히 그대로 반영한다. 유효한 Kotlin 이름이 아니거나 camelCase를 따르지 않는 이름에는 `@JsonProperty`를 사용하라. 여기서 자신의 API DTO나 도메인 모델을 절대 재사용하지 마라.
- 응답 DTO는 읽는 필드만 선언한다. 나머지는 Jackson이 무시하므로, 제공자가 필드를 추가해도 깨지지 않는다.
- 제공자가 생략할 수 있는 필드는 nullable로 만들어라. 제공자가 빠뜨린 non-null 필드는 역직렬화를 실패시킨다.
- 본문이 중요하지 않으면 `Unit`을 반환하고, 헤더나 정확한 상태 코드가 필요할 때만 `ResponseEntity<T>`를 반환하라.

---

## 등록과 설정

```kotlin
@Configuration(proxyBeanMethods = false)
@ImportHttpServices(group = "supabase", types = [SupabaseStorageApi::class])
class SupabaseClientConfig {

    @Bean
    fun supabaseClientConfigurer(properties: SupabaseProperties) =
        RestClientHttpServiceGroupConfigurer { groups ->
            groups.filterByName("supabase").forEachClient { _, builder ->
                builder.defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer ${properties.serviceKey}")
            }
        }
}
```

```kotlin
@ConfigurationProperties(prefix = "chirp.chat.supabase")
@Validated
data class SupabaseProperties(
    @field:NotBlank
    val serviceKey: String,
    @field:NotBlank
    val bucket: String,
    @field:NotBlank
    val publicUrl: String,
)
```

```yaml
spring:
  http:
    clients:
      connect-timeout: 2s
      read-timeout: 10s
    serviceclient:
      supabase:
        base-url: "https://xyz.supabase.co"
        read-timeout: 5s

chirp:
  chat:
    supabase:
      service-key: ${SUPABASE_SERVICE_KEY}
      bucket: profile-pictures
      public-url: "https://xyz.supabase.co/storage/v1/object/public"
```

- 제공자마다 그 이름을 딴 **그룹** 하나. 그룹 이름이 `@ImportHttpServices` 선언, `spring.http.serviceclient.<group>` 프로퍼티, configurer를 연결한다.
- `spring.http.clients.*`는 모든 클라이언트의 기본값을 설정한다. 그룹별 값이 이를 덮어쓴다. 연결 타임아웃과 읽기 타임아웃을 항상 설정하라. 원격 API가 멈춘다고 요청까지 멈춰서는 안 된다.
- Base URL과 타임아웃은 `spring.http.serviceclient.<group>`에 둔다. 시크릿과 제공자 설정은 모듈 자체의 properties 클래스에 둔다.
- 인증 헤더, 요청 인터셉터, 그 밖의 제공자별 클라이언트 조정은 해당 그룹으로 필터링된 `RestClientHttpServiceGroupConfigurer`에 둔다. 한 제공자의 자격 증명을 전역으로 설정하지 마라.

---

## 어댑터와 에러 변환

```kotlin
@Component
internal class SupabaseFileStorage(
    private val api: SupabaseStorageApi,
    private val properties: SupabaseProperties,
) : FileStorage {

    private val logger = LoggerFactory.getLogger(javaClass)

    override fun createUploadUrl(path: String, expiresIn: Duration): UploadUrl {
        val response = callSupabase {
            api.createSignedUploadUrl(
                bucket = properties.bucket,
                fileName = path,
                body = CreateSignedUploadUrlRequest(expiresIn = expiresIn.seconds),
            )
        }
        return UploadUrl(
            uploadUrl = response.url,
            publicUrl = "${properties.publicUrl}/${properties.bucket}/$path",
        )
    }

    override fun delete(path: String) {
        callSupabase {
            try {
                api.deleteObject(bucket = properties.bucket, fileName = path)
            } catch (e: HttpClientErrorException.NotFound) {
                logger.info("File {} was already deleted", path)
            }
        }
    }

    private fun <T> callSupabase(call: () -> T): T {
        return try {
            call()
        } catch (e: RestClientException) {
            logger.warn("Supabase storage call failed", e)
            throw StorageUnavailableException()
        }
    }
}
```

클라이언트가 던지는 예외:

| 상황 | 예외 |
|---|---|
| `4xx` 응답 | `HttpClientErrorException`(상태별 하위 클래스: `.NotFound`, `.Conflict`, ...) |
| `5xx` 응답 | `HttpServerErrorException` |
| 연결 거부, 타임아웃 | `ResourceAccessException` |
| 본문을 읽을 수 없음 | `RestClientException` |

모두 `RestClientException`을 상속한다.

- 도메인에 의미가 있는 특정 상태(삭제 시 `404` = 이미 없음)는 잡아서 도메인 결과나 예외로 변환하라.
- 그 밖의 모든 것은 연동마다 하나의 도메인 예외(`StorageUnavailableException`)로 변환하고, 모듈의 예외 핸들러에서 `502`/`503`으로 매핑하라.
- 실패는 어댑터에서 예외와 함께 한 번만 로그로 남겨라. 요청 본문이나 헤더는 절대 로그로 남기지 마라: 자격 증명과 개인 데이터가 들어 있다.
- `retrieve()` 후에 `response.statusCode.isError`를 확인하지 마라. 그 시점이면 기본 상태 핸들러가 이미 예외를 던졌다.

---

## 재시도

- **멱등한** 호출(`GET`, `PUT`, `DELETE`)만, 그리고 `ResourceAccessException`이나 `5xx`일 때만 재시도하라. 제공자가 멱등성 키를 지원하지 않는 한, 무언가를 생성하는 `POST`는 절대 재시도하지 마라.
- 어댑터 메서드에 Spring Framework의 `@Retryable`(`:app`에 `@EnableResilientMethods`와 함께)을 작은 `maxRetries`와 backoff로 사용하라. 손으로 작성한 재시도 루프는 두지 않는다.
- 재시도는 지연 시간을 배로 늘린다. 읽기 타임아웃 5s에 3회 시도라면 호출자는 15s를 기다릴 수 있다. 이를 염두에 두고 타임아웃 크기를 정하라.

---

## 테스트

- 서비스의 **단위 테스트**는 페이크(fake) `FileStorage`를 사용한다(**spring-unit-testing** 참고). HTTP 인터페이스는 절대 보지 않는다.
- **어댑터 통합 테스트**는 `spring.http.serviceclient.<group>.base-url`을 WireMock으로 향하게 하고 실제 어댑터를 WireMock에 대해 실행한다. 경로, 헤더, 본문 매핑, 에러 변환을 검증한다(**spring-integration-testing** 참고).
- **E2E 테스트**는 어댑터를 페이크 `FileStorage` Bean으로 교체하므로, 테스트 스위트는 실제 제공자를 절대 호출하지 않는다.

---

## 네이밍 컨벤션

| 대상 | 컨벤션 | 예시 |
|---|---|---|
| 도메인 인터페이스 | 역할 명사 | `FileStorage`, `PushNotificationSender` |
| HTTP 인터페이스 | `<Provider><Area>Api` | `SupabaseStorageApi` |
| 제공자 DTO | 제공자 네이밍 반영 + `Request`/`Response` | `SignedUploadUrlResponse` |
| 어댑터 | `<Provider><Role>` | `SupabaseFileStorage` |
| 설정 | `<Provider>ClientConfig` | `SupabaseClientConfig` |
| 그룹 이름 | 제공자 이름, 소문자 | `supabase` |
| 도메인 예외 | `<Role>UnavailableException` | `StorageUnavailableException` |

---

## 체크리스트: 외부 API 추가

- [ ] 도메인 용어로 된 도메인 인터페이스를 `domain`에 둔다. 서비스는 그것에만 의존한다
- [ ] `infra/http/<provider>`에 `@HttpExchange` 인터페이스 + `internal` 제공자 DTO
- [ ] `@ImportHttpServices(group = "<provider>")`. base URL과 타임아웃은 `spring.http.serviceclient.<provider>` 아래에
- [ ] 자격 증명은 env에서 properties 클래스를 거쳐 오고, 그룹으로 필터링된 configurer가 적용한다
- [ ] 어댑터가 모든 `RestClientException`을 도메인 예외로 변환하고, 예외 핸들러에서 매핑한다
- [ ] `@Transactional` 메서드 안에서 호출하지 않는다
- [ ] 재시도는 멱등한 호출에만
- [ ] 단위 테스트용 페이크, 어댑터용 WireMock 통합 테스트
