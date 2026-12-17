---
name: spring-security
description: |
  Spring Boot Kotlin 백엔드의 인증과 인가 - Spring Security의 OAuth2 resource server를 통한 stateless JWT access token(HMAC 서명, 앱 자체가 발급), 불투명하고 회전되는 refresh token, :app의 SecurityFilterChain, public 라우트와 인증 필요 라우트, 현재 사용자 읽기(requestUserId), 비밀번호 해싱, 이메일 인증과 비밀번호 재설정을 위한 일회용 토큰, 리소스 소유권 검사, 커스텀 인증 필터(API key), WebSocket 핸드셰이크 인증을 다룬다. 로그인, 회원가입, 토큰, 보안 설정, 라우트 보호, 현재 사용자, 비밀번호, 역할, API key, CORS, 또는 401이나 403을 반환하는 모든 것을 건드릴 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "보안", "인증", "로그인", "회원가입", "JWT", "액세스 토큰", "리프레시 토큰", "SecurityFilterChain", "permitAll", "authenticated", "현재 사용자", "requestUserId", "비밀번호 해시", "BCrypt", "API 키", "필터", "OncePerRequestFilter", "401", "403", "역할", "권한", "CORS", "WebSocket 인증".
---

# Spring Security

## 원칙

- **Stateless.** HTTP 세션도, CSRF 토큰도 없다. 모든 요청은 bearer access token을 담는다.
- **Spring Security의 JWT 지원을 사용하고, 직접 구현하지 마라.** 검증은 OAuth2 resource server(`JwtDecoder`)를, 발급은 `JwtEncoder`를 거친다. JWT를 파싱하는 커스텀 필터도, 토큰 파싱을 감싸는 포괄적 `try/catch`도 두지 않는다.
- **두 단계의 인가.** 필터 체인은 *누가 애초에 라우트를 호출할 수 있는지*(public 대 인증 필요, 역할)를 결정한다. 서비스는 *이 사용자가 이 리소스를 건드릴 수 있는지*(소유권, 멤버십)를 결정하고 도메인 예외를 던진다.
- **시크릿은 저장 시 해시되지 않은 채로 서버를 절대 떠나지 않는다.** 비밀번호, refresh token, 일회용 토큰은 해시로 저장한다.

---

## 의존성

```kotlin
// :app and :common
implementation(libs.spring.boot.starter.security)
implementation(libs.spring.boot.starter.security.oauth2.resource.server)

// tests
testImplementation(libs.spring.boot.starter.security.test)
```

---

## 각 요소의 위치

| 요소 | 위치 |
|---|---|
| `SecurityFilterChain`, 라우트 규칙 | `:app` (`api/security/SecurityConfig`) |
| `JwtDecoder` Bean, `JwtProperties`, `requestUserId` | `:common` (`infra/security`, `api`) |
| `JwtEncoder`, 토큰 발급, login/refresh/logout | `:user` (`infra/security`, `service`) |
| 비밀번호 해싱 | `:user` (`domain` 인터페이스 `PasswordHasher`, `infra` 구현체) |
| 소유권 검사 | 각 모듈의 서비스 |

필터 체인은 모든 모듈의 public 라우트를 알아야 하므로 `:app`에 있다.

---

## JWT 설정

```kotlin
@ConfigurationProperties(prefix = "chirp.security.jwt")
@Validated
data class JwtProperties(
    @field:NotBlank
    val secretBase64: String,
    val accessTokenTtl: Duration = Duration.ofMinutes(15),
    val refreshTokenTtl: Duration = Duration.ofDays(30),
) {

    fun secretKey(): SecretKey = SecretKeySpec(Base64.getDecoder().decode(secretBase64), "HmacSHA256")
}
```

```yaml
chirp:
  security:
    jwt:
      secret-base64: ${JWT_SECRET_BASE64}
      access-token-ttl: 15m
```

시크릿은 최소 256 랜덤 비트(`openssl rand -base64 32`)이며, 오직 환경 변수에서만 가져온다.

### Decoder (`:common`)

```kotlin
@Configuration(proxyBeanMethods = false)
class JwtDecoderConfig {

    @Bean
    fun jwtDecoder(properties: JwtProperties): JwtDecoder {
        return NimbusJwtDecoder
            .withSecretKey(properties.secretKey())
            .macAlgorithm(MacAlgorithm.HS256)
            .build()
            .apply {
                setJwtValidator(
                    DelegatingOAuth2TokenValidator(
                        JwtValidators.createDefault(),
                        JwtClaimValidator<String>(TOKEN_TYPE_CLAIM) { it == ACCESS_TOKEN_TYPE },
                    )
                )
            }
    }
}
```

`type` claim 검사는 access token이 아닌 것이 요청을 인증하지 못하도록 막는다.

### Encoder와 발급 (`:user`)

```kotlin
@Component
class JwtAccessTokenIssuer(
    private val jwtEncoder: JwtEncoder,
    private val properties: JwtProperties,
    private val clock: Clock,
) : AccessTokenIssuer {

    override fun issue(userId: UserId): AccessToken {
        val now = Instant.now(clock)
        val expiresAt = now.plus(properties.accessTokenTtl)
        val claims = JwtClaimsSet.builder()
            .subject(userId.toString())
            .claim(TOKEN_TYPE_CLAIM, ACCESS_TOKEN_TYPE)
            .issuedAt(now)
            .expiresAt(expiresAt)
            .build()
        val header = JwsHeader.with(MacAlgorithm.HS256).build()

        val token = jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).tokenValue
        return AccessToken(value = token, expiresAt = expiresAt)
    }
}
```

```kotlin
@Bean
fun jwtEncoder(properties: JwtProperties): JwtEncoder =
    NimbusJwtEncoder(ImmutableSecret<SecurityContext>(properties.secretKey()))
```

- Access token은 수명이 짧고(≈15분) `sub`(사용자 ID), `type`, `iat`, `exp`, 그리고 앱에 역할이 있다면 역할만 담는다. 이메일도, 사용자 이름도, 개인 데이터도 담지 않는다.
- `AccessTokenIssuer`는 도메인 인터페이스이므로 `AuthService`는 페이크(fake)로 단위 테스트할 수 있는 상태를 유지한다.

---

## Refresh Token

Refresh token은 JWT가 아니라 **불투명한 랜덤 문자열**이다:

- `SecureRandom`에서 32바이트를 생성하고, 패딩 없는 URL-safe Base64로 인코딩한다.
- 사용자 ID, 만료 시각과 함께 SHA-256 해시만 저장한다. 원본 값은 클라이언트에 한 번만 전달된다.
- **refresh할 때마다 회전시켜라.** 같은 트랜잭션에서 제시된 토큰을 삭제하고 새 쌍을 발급하라. 알 수 없거나 만료된 토큰은 `401 INVALID_TOKEN`이다.
- 비밀번호 변경과 비밀번호 재설정 시 사용자의 refresh token을 모두 삭제하라.
- 로그아웃은 제시된 토큰을 삭제한다.
- 스케줄된 작업이 만료된 행을 삭제한다.

이메일 인증과 비밀번호 재설정을 위한 일회용 토큰도 같은 규칙을 따른다: 랜덤, 해시로 저장, 1회용(`usedAt`), 짧은 만료, 새 토큰이 발급되면 해당 사용자의 이전 토큰은 모두 무효화.

---

## 비밀번호

```kotlin
// domain
interface PasswordHasher {

    fun hash(rawPassword: String): String
    fun matches(rawPassword: String, hash: String): Boolean
}

// infra
@Component
class BCryptPasswordHasher : PasswordHasher {

    private val encoder = BCryptPasswordEncoder()

    override fun hash(rawPassword: String): String = requireNotNull(encoder.encode(rawPassword))
    override fun matches(rawPassword: String, hash: String): Boolean = encoder.matches(rawPassword, hash)
}
```

- 로그인 실패는 이메일을 모르는 경우든 비밀번호가 틀린 경우든 같은 `401 INVALID_CREDENTIALS`를 반환한다. 어느 쪽인지 절대 드러내지 마라.
- "Forgot password"는 이메일이 존재하든 않든 항상 성공으로 응답한다.
- Public 인증 엔드포인트(회원가입, 로그인, refresh, 비밀번호 찾기, 인증 메일 재전송)는 IP별로, 그리고 이메일이 관련된 경우 이메일별로 rate limit을 건다.

---

## 필터 체인 (`:app`)

```kotlin
@Configuration(proxyBeanMethods = false)
@EnableWebSecurity
class SecurityConfig {

    @Bean
    fun securityFilterChain(http: HttpSecurity): SecurityFilterChain {
        http {
            csrf { disable() }
            sessionManagement { sessionCreationPolicy = SessionCreationPolicy.STATELESS }
            authorizeHttpRequests {
                authorize("/api/auth/change-password", authenticated)
                authorize("/api/auth/**", permitAll)
                authorize("/actuator/health", permitAll)
                authorize("/error", permitAll)
                authorize(anyRequest, authenticated)
            }
            oauth2ResourceServer {
                jwt { }
            }
        }
        return http.build()
    }
}
```

- Kotlin DSL(`import org.springframework.security.config.annotation.web.invoke`)을 사용하라.
- **기본적으로 거부한다.** `anyRequest`는 `authenticated`다. 모든 public 라우트는 명시적으로 나열한다.
- 규칙은 순서대로 매칭되므로 더 구체적인 규칙이 먼저 온다(`/api/auth/**`보다 `/api/auth/change-password`가 먼저).
- 토큰이 없거나 유효하지 않으면 resource server의 entry point에서 `WWW-Authenticate` 헤더와 함께 `401`을 받는다. 이를 JSON을 손으로 작성하는 커스텀 entry point로 대체하지 마라.
- CSRF는 API가 stateless이고 bearer token을 쓰기 때문에만 비활성화된다. 언젠가 쿠키가 인증을 담게 되면 CSRF 보호를 반드시 되살려야 한다.
- CORS는 브라우저 클라이언트가 API를 호출할 때만, 설정에서 가져온 명시적 origin 목록으로 구성한다. credentials와 함께 `*`는 절대 쓰지 마라.

---

## 현재 사용자

```kotlin
// common.api
val requestUserId: UserId
    get() {
        val authentication = SecurityContextHolder.getContext().authentication as? JwtAuthenticationToken
            ?: throw UnauthorizedException()
        return UUID.fromString(authentication.token.subject)
    }
```

- Controller와 기타 `api` 코드만 `requestUserId`를 읽는다. 서비스는 사용자 ID를 파라미터로 받으므로 리스너와 작업에서도 똑같이 동작하고, 테스트에 security context가 필요 없다.
- "누가 행동하는가"에 대해 요청 본문이나 경로의 사용자 ID를 절대 신뢰하지 마라.

---

## 서비스에서의 리소스 인가

```kotlin
val chat = chatRepository.findByIdForParticipant(chatId, requestUserId)
    ?: throw ChatNotFoundException(chatId)
```

- 소유권과 멤버십 검사는 쿼리의 일부이거나, 어떤 변경보다도 먼저 서비스에서 명시적으로 하는 검사다.
- 리소스가 다른 사람의 것일 때는 ID를 탐색할 수 없도록 `403`보다 `404`를 선호하라(**spring-api-layer** 참고).
- 앱에 역할이 있다면 역할은 claim으로 토큰에 들어가고, `JwtAuthenticationConverter`로 authority에 매핑되며, 필터 체인에서 검사된다(`hasRole("ADMIN")`). 소유권 로직을 위해 `@PreAuthorize`를 여기저기 흩뿌리지 마라.

---

## 커스텀 인증 필터 (API key, 서비스 토큰)

클라이언트가 JWT를 사용할 수 없을 때(파트너 연동, 내부 서비스):

```kotlin
@Component
class ApiKeyAuthenticationFilter(
    private val apiKeyService: ApiKeyService,
) : OncePerRequestFilter() {

    override fun doFilterInternal(request: HttpServletRequest, response: HttpServletResponse, chain: FilterChain) {
        val apiKey = request.getHeader(API_KEY_HEADER)
        if (apiKey != null) {
            val client = apiKeyService.findActiveClient(apiKey)
            if (client != null) {
                SecurityContextHolder.getContext().authentication = ApiKeyAuthentication(client)
            }
        }
        chain.doFilter(request, response)
    }
}
```

- 필터는 **신원만 확립한다**. 에러 응답을 직접 작성하는 일은 절대 없다. 라우트에 인증이 필요한지는 필터 체인 규칙이 결정하고, `401`은 entry point가 작성한다.
- `addFilterBefore<BearerTokenAuthenticationFilter>(apiKeyAuthenticationFilter)`로 체인에 등록하라.
- `@Component` 필터는 Spring Boot에 의해 일반 servlet 필터로도 등록되므로 두 번 실행된다. `isEnabled = false`인 `FilterRegistrationBean`으로 이를 비활성화하거나, 필터를 `@Component`로 만들지 말고 `SecurityConfig`에서 생성하라.
- API key는 refresh token처럼 해시로 저장하고 해시로 비교한다.

---

## WebSocket 핸드셰이크

브라우저는 WebSocket 연결에 헤더를 설정할 수 없고, 모바일 클라이언트는 설정할 수 있다. 토큰을 전달할 방식을 하나 고르고, `HandshakeInterceptor`에서 같은 `JwtDecoder`로 **핸드셰이크 중에** 검증하라. 토큰이 없거나 유효하지 않으면 핸드셰이크를 거부하라. 먼저 연결을 수락하고 나중에 닫지 마라.

---

## 테스트

- E2E 테스트는 API(회원가입, 인증, 로그인)를 통해서나, 실제 `JwtEncoder`를 사용하는 작은 테스트 헬퍼로부터 실제 토큰을 얻는다. security context를 목(mock)으로 만들지 않는다(**spring-integration-testing** 참고).
- 보호된 모든 엔드포인트에는 토큰 없이 `401`로 응답하는지 확인하는 테스트가 있다.
- 모든 소유권 규칙에는 다른 사용자가 `404`/`403`을 받는 테스트가 있다.

---

## 네이밍 컨벤션

| 대상 | 컨벤션 | 예시 |
|---|---|---|
| 필터 체인 설정 | `SecurityConfig` | |
| 토큰 발급 인터페이스 / 구현체 | `AccessTokenIssuer` / `JwtAccessTokenIssuer` | |
| 비밀번호 해싱 인터페이스 / 구현체 | `PasswordHasher` / `BCryptPasswordHasher` | |
| 커스텀 필터 | `<Scheme>AuthenticationFilter` | `ApiKeyAuthenticationFilter` |
| Claim 이름 | `common`의 상수 | `TOKEN_TYPE_CLAIM`, `ACCESS_TOKEN_TYPE` |

---

## 체크리스트: 보호된 라우트 추가 또는 변경

- [ ] 라우트가 `anyRequest().authenticated()`에 포함되거나, 이유와 함께 명시적으로 public으로 나열됨
- [ ] Controller가 `requestUserId`에서 행동하는 사용자를 읽음
- [ ] 서비스가 리소스를 읽거나 변경하기 전에 소유권/멤버십을 검사함
- [ ] 민감한 것(토큰, 비밀번호, 이메일)은 아무것도 로그로 남기지 않음
- [ ] 토큰 없는 `401`과 다른 사용자의 접근에 대한 테스트
