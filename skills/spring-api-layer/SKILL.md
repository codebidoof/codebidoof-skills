---
name: spring-api-layer
description: |
  Spring Boot Kotlin 백엔드를 위한 API 레이어 - REST 컨트롤러, 요청 및 응답 DTO, Bean Validation, api mapper, 현재 사용자, 페이지네이션 파라미터, 그리고 오류 계약(모듈별 @RestControllerAdvice 클래스에서 안정적인 오류 코드와 함께 RFC 9457 ProblemDetail로 매핑되는 도메인 예외). 엔드포인트를 추가하거나 변경할 때, 컨트롤러를 작성할 때, 요청 또는 응답 DTO를 만들 때, 입력을 검증할 때, 도메인 모델을 DTO로 매핑할 때, 예외 핸들러를 추가할 때, 오류 코드를 정의할 때, 오류가 어떤 HTTP status를 받을지 결정할 때마다 이 스킬을 사용하라. "엔드포인트 추가해 줘", "컨트롤러", "REST API", "@RestController", "@GetMapping", "@PostMapping", "요청 본문", "DTO", "응답", "검증", "@Valid", "@NotBlank", "커스텀 제약 조건", "예외 핸들러", "@RestControllerAdvice", "ProblemDetail", "에러 응답", "에러 코드", "상태 코드", "404", "400", "페이지네이션" 같은 문구에서 트리거하라.
---

# Spring API 레이어

모듈의 `api` 패키지는 모듈 바깥에서 입력을 받는 모든 것이다: REST 컨트롤러, WebSocket 핸들러, 다른 모듈의 이벤트에 대한 리스너(**spring-service-layer** 참고). 이 스킬은 REST를 다룬다.

## 원칙

- **컨트롤러는 얇다.** 입력을 읽고, 서비스 메서드 하나를 호출하고, 결과를 DTO로 매핑한다. 비즈니스 규칙 없음, repository 접근 없음, `@Transactional` 없음.
- **DTO가 HTTP 계약을 정의한다.** 컨트롤러는 도메인 모델이나 엔티티를 절대 반환하지 않으므로, 도메인 모델을 바꿔도 API 응답이 조용히 바뀌는 일이 없다.
- **오류는 도메인 예외다.** 서비스가 그것을 throw한다. api 레이어는 모듈당 한 곳에서 그것을 HTTP로 매핑한다. 컨트롤러는 오류 응답을 손으로 만들지 않는다.

---

## 컨트롤러

```kotlin
@RestController
@RequestMapping("/api/chats")
class ChatController(
    private val chatService: ChatService,
) {

    @GetMapping("/{chatId}")
    fun getChat(@PathVariable chatId: ChatId): ChatDto {
        return chatService
            .getChat(chatId = chatId, requestUserId = requestUserId)
            .toChatDto()
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    fun createChat(@Valid @RequestBody body: CreateChatRequest): ChatDto {
        return chatService
            .createChat(
                creatorId = requestUserId,
                otherUserIds = body.otherUserIds.toSet(),
            )
            .toChatDto()
    }

    @DeleteMapping("/{chatId}/participants/me")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun leaveChat(@PathVariable chatId: ChatId) {
        chatService.removeParticipant(chatId = chatId, userId = requestUserId)
    }
}
```

- 기본 경로는 `/api/<plural-resource>`다. 하위 리소스는 중첩된다(`/api/chats/{chatId}/messages`). CRUD가 아닌 동작은 하위 리소스 명사로 하거나, 최후의 수단으로 동사 세그먼트로 한다(`/api/auth/refresh`).
- DTO를 직접 반환하라. 고정된 200 외 status에는 `@ResponseStatus`를 사용하라(생성 시 `201`, 삭제 시 `204`). 헤더나 status가 결과에 따라 달라질 때만 `ResponseEntity`를 사용하라.
- 요청 필드는 named argument로 서비스에 전달하라. 서비스가 정말로 그 모델을 받는 경우가 아니라면, 컨트롤러에서 요청 DTO를 도메인 모델로 매핑하지 마라.
- 컨트롤러의 어떤 것도 "찾을 수 없음"을 뜻하기 위해 `null`을 반환하지 않는다. 서비스가 도메인 예외(`ChatNotFoundException`)를 throw하고, 모듈의 예외 핸들러가 그것을 `404`로 바꾼다. `ResponseStatusException`을 절대 throw하지 마라.
- 인증된 사용자는 `requestUserId`에서 온다(**spring-security** 참고). 동작을 수행하는 사용자의 ID를 요청 본문이나 path variable에서 절대 받지 마라.

---

## 요청 및 응답 DTO

```kotlin
data class CreateChatRequest(
    @field:Size(min = 1, max = 50, message = "A chat needs between 1 and 50 other participants")
    val otherUserIds: List<UserId>,
)

data class ChatDto(
    val id: ChatId,
    val participants: List<ChatParticipantDto>,
    val lastMessage: ChatMessageDto?,
    val lastActivityAt: Instant,
)
```

- 들어오는 본문: `<Action><Resource>Request`(`CreateChatRequest`, `ChangePasswordRequest`). 나가는 본문: `<Resource>Dto`(`ChatDto`). DTO는 절대 양방향으로 사용되지 않는다.
- `val`로 된 단순 `data class`. 필수 필드는 기본값 없이 non-null이다. 그러면 필수 필드가 누락되면 역직렬화가 실패하고 자동으로 `400`이 된다.
- API enum은 자체 DTO enum(`PlatformDto`)이며, 도메인 enum으로 매핑된다. 도메인 enum 상수의 이름을 바꿔도 클라이언트가 깨져서는 안 된다.
- `Instant`는 ISO-8601 UTC 문자열로 전송된다(Jackson 3의 기본값). ID는 UUID 문자열이다.
- DTO는 `api/dto`에 두며, DTO당 파일 하나다. 한 DTO만 사용하는 작은 enum은 그 파일을 공유할 수 있다.

---

## 검증

```kotlin
@PostMapping("/register")
fun register(@Valid @RequestBody body: RegisterRequest): UserDto { ... }

data class RegisterRequest(
    @field:Email(message = "Must be a valid email address")
    val email: String,
    @field:Size(min = 3, max = 20, message = "Username must be between 3 and 20 characters")
    val username: String,
    @field:Password
    val password: String,
)
```

- 타입에 제약이 있는 모든 `@RequestBody`에는 `@Valid`를 붙인다. 그것이 없으면 제약은 컴파일되지만 아무 일도 하지 않는다.
- 생성자 프로퍼티의 제약 어노테이션은 **항상** `@field:` use-site target을 사용한다. 컴파일러 기본값이 무엇이든, Hibernate Validator가 보는 곳이 거기다.
- 중첩 객체와 객체 리스트에는 `@field:Valid`를 붙여서 그것들의 제약도 실행되게 한다.
- `@RequestParam`과 `@PathVariable`의 제약(`@Max(100) pageSize: Int`)은 Spring MVC의 내장 메서드 검증으로 검증된다. 위반은 `HandlerMethodValidationException`을 발생시키며, common 핸들러가 이를 `400`으로 매핑한다.
- 검증은 **형태**를 위한 것이다: 형식, 길이, 범위, 필수 여부. 데이터가 필요한 규칙(이미 사용 중인 이메일, 사용자가 채팅 멤버인지)은 서비스에 속하며 도메인 예외를 throw한다.
- 재사용 가능한 규칙은 `api/validation`의 커스텀 제약이 된다:

```kotlin
@Target(AnnotationTarget.FIELD, AnnotationTarget.VALUE_PARAMETER)
@Retention(AnnotationRetention.RUNTIME)
@Constraint(validatedBy = [])
@Pattern(regexp = "^(?=.*[\\d\\W]).{8,}$")
@ReportAsSingleViolation
annotation class Password(
    val message: String = "Password must be at least 8 characters and contain a digit or special character",
    val groups: Array<KClass<*>> = [],
    val payload: Array<KClass<out Payload>> = [],
)
```

---

## Mapper

`api/mapper`의 확장 함수이며, 도메인 영역당 파일 하나다:

```kotlin
fun Chat.toChatDto(): ChatDto {
    return ChatDto(
        id = id,
        participants = participants.map { it.toChatParticipantDto() },
        lastMessage = lastMessage?.toChatMessageDto(),
        lastActivityAt = lastActivityAt,
    )
}

fun PlatformDto.toPlatform(): DeviceToken.Platform {
    return when (this) {
        PlatformDto.ANDROID -> DeviceToken.Platform.ANDROID
        PlatformDto.IOS -> DeviceToken.Platform.IOS
    }
}
```

- 함수 이름은 **대상** 타입을 따서 지어라: `toChatDto()`, `toPlatform()`.
- enum mapper는 `else` 없는 exhaustive `when`을 사용하므로, 새 상수가 생기면 모든 mapper에서 컴파일이 실패한다.
- mapper는 순수하다. 서비스 호출 없음, 시계 없음, I/O 없음.

---

## 페이지네이션

끝없이 늘어나는 목록(메시지, 알림)은 **keyset 페이지네이션**을 사용하며, offset 페이지네이션은 절대 사용하지 않는다:

```kotlin
@GetMapping("/{chatId}/messages")
fun getMessages(
    @PathVariable chatId: ChatId,
    @RequestParam before: Instant?,
    @RequestParam(defaultValue = "20") @Min(1) @Max(100) pageSize: Int,
): List<ChatMessageDto> { ... }
```

- 커서는 클라이언트가 가진 마지막 항목의 정렬 key다(`before`). 커서가 없으면 "가장 최신 페이지"를 뜻한다.
- 모든 페이지 크기에는 엄격한 최댓값이 있다.
- 작고 범위가 제한된 목록(사용자의 채팅들)은 페이징 없이 전부 반환한다.

---

## 오류 계약 — ProblemDetail

모든 오류 응답은 추가 프로퍼티 `code` 하나를 가진 RFC 9457 `application/problem+json` 본문이다. 클라이언트는 `detail` 텍스트가 아니라 항상 `code`로 분기한다.

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Chat not found",
  "instance": "/api/chats/3f2a...",
  "code": "CHAT_NOT_FOUND"
}
```

검증 실패는 `errors` 리스트를 추가한다:

```json
{
  "status": 400,
  "title": "Bad Request",
  "detail": "Request validation failed",
  "code": "VALIDATION_FAILED",
  "errors": [{ "field": "email", "message": "Must be a valid email address" }]
}
```

### 공유 헬퍼 (`common.api`)

```kotlin
fun problemDetail(status: HttpStatus, code: String, detail: String?): ProblemDetail {
    return ProblemDetail.forStatusAndDetail(status, detail).apply {
        setProperty("code", code)
    }
}
```

### 모듈 예외 핸들러

각 모듈은 `api/exception/<Module>ExceptionHandler`에서 **자신의** 도메인 예외를 매핑한다:

```kotlin
@RestControllerAdvice
@Order(Ordered.HIGHEST_PRECEDENCE)
class ChatExceptionHandler {

    @ExceptionHandler(ChatNotFoundException::class)
    fun onChatNotFound(e: ChatNotFoundException) =
        problemDetail(HttpStatus.NOT_FOUND, "CHAT_NOT_FOUND", e.message)

    @ExceptionHandler(InvalidChatSizeException::class)
    fun onInvalidChatSize(e: InvalidChatSizeException) =
        problemDetail(HttpStatus.BAD_REQUEST, "INVALID_CHAT_SIZE", e.message)
}
```

- `@RestControllerAdvice`는 필수다. 그것이 없는 핸들러 클래스는 컴파일되지만 절대 호출되지 않는다.
- `ProblemDetail`을 반환하면 그것으로부터 응답 status가 설정되므로, `@ResponseStatus`가 필요 없다.
- 예외 타입당 `@ExceptionHandler` 하나를 두어, 모든 예외가 자신만의 `code`를 갖게 한다.

### Common 예외 핸들러 (`common.api`)

Spring MVC 자체 예외, 검증, `common.domain.exception`의 공유 예외, 그리고 다른 누구도 처리하지 않은 모든 것을 처리한다:

```kotlin
@RestControllerAdvice
@Order(Ordered.LOWEST_PRECEDENCE)
class CommonExceptionHandler : ResponseEntityExceptionHandler() {

    override fun handleMethodArgumentNotValid(
        ex: MethodArgumentNotValidException,
        headers: HttpHeaders,
        status: HttpStatusCode,
        request: WebRequest,
    ): ResponseEntity<Any>? {
        val body = problemDetail(HttpStatus.BAD_REQUEST, "VALIDATION_FAILED", "Request validation failed").apply {
            setProperty(
                "errors",
                ex.bindingResult.fieldErrors.map { mapOf("field" to it.field, "message" to it.defaultMessage) }
            )
        }
        return ResponseEntity.badRequest().body(body)
    }

    @ExceptionHandler(ForbiddenException::class)
    fun onForbidden(e: ForbiddenException) =
        problemDetail(HttpStatus.FORBIDDEN, "FORBIDDEN", e.message)

    @ExceptionHandler(AccessDeniedException::class)
    fun onAccessDenied(e: AccessDeniedException) =
        problemDetail(HttpStatus.FORBIDDEN, "FORBIDDEN", "You are not allowed to do that")

    @ExceptionHandler(Exception::class)
    fun onUnexpected(e: Exception): ProblemDetail {
        logger.error("Unhandled exception", e)
        return problemDetail(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_ERROR", "Something went wrong")
    }
}
```

- `ResponseEntityExceptionHandler`를 상속하면 모든 Spring MVC 예외(잘못된 형식의 JSON, 누락된 파라미터, 잘못된 메서드, 메서드 검증)가 `ProblemDetail`로 바뀐다. 이 bean이 존재하면 Spring Boot 자체의 problem-details 핸들러는 물러나므로, `spring.mvc.problemdetails.enabled`를 추가로 설정하지 마라.
- `@Order` 값이 중요하다. Spring은 예외를 처리할 수 있는 첫 번째 advice를 고르며, 모든 것을 잡는 `Exception` 핸들러는 모든 것을 처리할 수 있다. 모듈 핸들러가 반드시 먼저 와야 한다.
- `logger`는 `ResponseEntityExceptionHandler`에서 상속된다. 자체 `logger` 프로퍼티를 선언하면 그것과 충돌한다.
- 모든 것을 잡는 핸들러는 `e.message`를 응답에 절대 넣지 않는다. 내부 메시지는 구현 세부 사항을 누출한다.
- `AccessDeniedException`은 반드시 명시적으로 매핑해야 한다. 그렇지 않으면 모든 것을 잡는 핸들러가 메서드 보안의 `403`을 `500`으로 바꾼다.

### Status 코드 매핑

| 상황 | Status | 예시 코드 |
|---|---|---|
| 잘못된 형식의 입력, 검증 실패 | `400` | `VALIDATION_FAILED`, `INVALID_CHAT_SIZE` |
| 인증되지 않음, 잘못된 자격 증명, 잘못된 토큰 | `401` | `INVALID_CREDENTIALS`, `INVALID_TOKEN` |
| 인증되었지만 허용되지 않음 | `403` | `FORBIDDEN`, `EMAIL_NOT_VERIFIED` |
| 리소스가 존재하지 않음 **또는 호출자가 볼 수 없음** | `404` | `CHAT_NOT_FOUND` |
| 상태 충돌(중복, 같은 패스워드) | `409` | `USER_ALREADY_EXISTS` |
| Rate limit에 걸림 | `429` | `RATE_LIMIT_EXCEEDED` |
| 서드파티 의존성 실패 | `502` / `503` | `STORAGE_UNAVAILABLE` |
| 버그 | `500` | `INTERNAL_ERROR` |

리소스가 존재한다는 사실을 드러내는 것이 정보를 누출하게 될 때는(다른 사용자의 채팅) `403` 대신 `404`를 반환하라.

오류 코드는 `SCREAMING_SNAKE_CASE`이고, 실패에 특정적이며, 한 번 출시되면 절대 이름을 바꾸지 않는다: 클라이언트가 그것에 의존한다.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 컨트롤러 | `<Resource>Controller` | `ChatController` |
| 요청 본문 | `<Action><Resource>Request` | `CreateChatRequest` |
| 응답 본문 | `<Resource>Dto` | `ChatDto` |
| API enum | `<Name>Dto` | `PlatformDto` |
| Mapper | 대상 이름을 딴 확장 함수 | `fun Chat.toChatDto()` |
| 예외 핸들러 | `<Module>ExceptionHandler` | `ChatExceptionHandler` |
| 오류 코드 | `SCREAMING_SNAKE_CASE` | `CHAT_NOT_FOUND` |

---

## 체크리스트: 엔드포인트 추가

- [ ] 컨트롤러 메서드는 정확히 하나의 서비스 메서드를 호출하고 DTO를 반환한다
- [ ] 요청 DTO는 `<Action><Resource>Request`로 이름 짓고, 제약에는 `@field:`를, 파라미터에는 `@Valid`를 붙인다
- [ ] 응답 DTO는 `<Resource>Dto`로 이름 짓고, `api/mapper`의 확장 함수로 매핑한다
- [ ] 동작을 수행하는 사용자는 `requestUserId`에서 가져오며, 요청에서 절대 가져오지 않는다
- [ ] 해당되는 곳에 `201` / `204`를 위한 `@ResponseStatus`
- [ ] 서비스가 throw할 수 있는 모든 새 도메인 예외는 모듈의 예외 핸들러에서 자신만의 `code`로 매핑된다
- [ ] 라우트는 보안 설정에서 의도대로 public이거나 인증 필요로 되어 있다(**spring-security** 참고)
- [ ] E2E 테스트가 성공 응답과 각 오류 `code`를 다룬다(**spring-integration-testing** 참고)
