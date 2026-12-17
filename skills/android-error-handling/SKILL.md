---
name: android-error-handling
description: |
  Android/KMP용 제네릭 Result 래퍼, 오류 타입, 확장 헬퍼 - Result<T, E>, DataError, EmptyResult, map, onSuccess, onFailure. 오류 타입을 정의하거나, Result 래퍼를 만들거나, 성공/실패 흐름을 처리하거나, 오류를 매핑하거나, 앱 어디에서든(데이터 레이어뿐 아니라 검증, 인증, 도메인 로직에서도) 타입이 지정된 오류를 다룰 때마다 이 스킬을 사용하라. "Result 래퍼", "에러 처리", "DataError", "onSuccess", "onFailure", "EmptyResult", "결과 매핑", "에러 타입", "검증 에러", "타입이 지정된 에러" 같은 문구에 트리거된다.
---

# Android / KMP 오류 처리

## Result 래퍼 (`core:domain`)

모든 레이어 — 데이터, 도메인, 프레젠테이션, 검증 등 함수가 타입이 지정된 오류와 함께 성공하거나 실패할 수 있는 모든 곳 — 에서 동작하는 제네릭하고 타입이 지정된 Result.

```kotlin
interface Error

sealed interface Result<out D, out E : Error> {
    data class Success<out D>(val data: D) : Result<D, Nothing>
    data class Error<out E : com.example.Error>(val error: E) : Result<Nothing, E>
}

typealias EmptyResult<E> = Result<Unit, E>
```

---

## 확장 헬퍼 (`core:domain`)

이 헬퍼들은 `Result` 정의 옆에 위치한다:

```kotlin
inline fun <T, E : Error, R> Result<T, E>.map(
    map: (T) -> R
): Result<R, E> {
    return when (this) {
        is Result.Error -> Result.Error(error)
        is Result.Success -> Result.Success(map(this.data))
    }
}

inline fun <T, E : Error> Result<T, E>.onSuccess(
    action: (T) -> Unit
): Result<T, E> {
    return when (this) {
        is Result.Error -> this
        is Result.Success -> {
            action(this.data)
            this
        }
    }
}

inline fun <T, E : Error> Result<T, E>.onFailure(
    action: (E) -> Unit
): Result<T, E> {
    return when (this) {
        is Result.Error -> {
            action(error)
            this
        }
        is Result.Success -> this
    }
}

fun <T, E : Error> Result<T, E>.asEmptyResult(): EmptyResult<E> {
    return map { }
}
```

모든 헬퍼는 `Result`를 반환하므로 체이닝할 수 있다:
```kotlin
repository.saveNote(note)
    .onSuccess { /* update UI */ }
    .onFailure { /* show error */ }
    .asEmptyResult()
```

---

## 공유 오류 타입 (`core:domain`)

### DataError

```kotlin
sealed interface DataError : Error {
    enum class Network : DataError {
        BAD_REQUEST,
        REQUEST_TIMEOUT,
        UNAUTHORIZED,
        FORBIDDEN,
        NOT_FOUND,
        CONFLICT,
        TOO_MANY_REQUESTS,
        NO_INTERNET,
        PAYLOAD_TOO_LARGE,
        SERVER_ERROR,
        SERVICE_UNAVAILABLE,
        SERIALIZATION,
        UNKNOWN
    }

    enum class Local : DataError {
        DISK_FULL,
        NOT_FOUND,
        UNKNOWN
    }
}
```

### 기능별 오류

기능(feature)은 `Error`를 구현하여 자체 오류 타입을 정의한다:

```kotlin
enum class PasswordValidationError : Error {
    TOO_SHORT,
    NO_UPPERCASE,
    NO_DIGIT
}

// Used with Result — always a single error, not a list:
fun validatePassword(pw: String): EmptyResult<PasswordValidationError>
```

여러 검증 오류는 지원하지 않는다 — Result마다 **항상** 단일 오류 타입을 반환하라.

---

## 예외 처리 철학

예상된 실패에 대해 예외를 **절대** 던지지 마라 — **항상** `Result.Error`를 반환하라. 예외는 그 예외를 책임지는 레이어에서 잡아라:

| 예외 발생원 | 잡는 곳 | 예시 |
|---|---|---|
| HTTP / 네트워크 | 데이터 레이어 | `UnresolvedAddressException` → `DataError.Network.NO_INTERNET` |
| 데이터베이스 / 디스크 | 데이터 레이어 | `SQLiteFullException` → `DataError.Local.DISK_FULL` |
| 비즈니스 로직 | 도메인 레이어 | 잘못된 입력 → `Result.Error(ValidationError.TOO_SHORT)` |
| 프레젠테이션 | 프레젠테이션 레이어 | 해당 레이어에서 잡아 `Result.Error`로 매핑 |

예외를 소유한 레이어가 그 예외를 잡아 타입이 지정된 `Result.Error`로 변환한다. 상위 레이어는 예상된 실패에 대해 원시 예외를 절대 보지 않는다.

---

## 오류를 UiText로 매핑하기

사용자에게 표시되는 모든 오류 타입에는 `.toUiText()` 확장 함수가 있어야 한다. 다음 위치에 두라:

- **기능의 `presentation` 모듈** — 오류가 기능에 특화된 경우(예: `AuthError.toUiText()`)
- **`core:presentation`** — 오류가 여러 기능에서 공유되는 경우(예: `DataError.toUiText()`)

오류가 순수하게 내부적이고 사용자에게 절대 표시되지 않는다면(예: 재시도 신호, 내부 상태 마커) `.toUiText()` 매핑은 필요 없다.

```kotlin
// core:presentation
fun DataError.toUiText(): UiText {
    return when (this) {
        DataError.Network.NO_INTERNET -> UiText.StringResource(R.string.error_no_internet)
        DataError.Network.SERVER_ERROR -> UiText.StringResource(R.string.error_server)
        DataError.Network.UNAUTHORIZED -> UiText.StringResource(R.string.error_unauthorized)
        DataError.Local.DISK_FULL -> UiText.StringResource(R.string.error_disk_full)
        // ... map all user-facing cases
        else -> UiText.StringResource(R.string.error_unknown)
    }
}
```

---

## Safe Call 헬퍼 (`core:data`)

Ktor 호출을 감싸고 HTTP 응답을 `Result<T, DataError.Network>`로 매핑하는, `HttpClient`에 대한 타입이 지정된 확장 함수:

```kotlin
suspend inline fun <reified Response : Any> HttpClient.get(
    route: String,
    queryParameters: Map<String, Any?> = mapOf()
): Result<Response, DataError.Network> {
    return safeCall {
        get {
            url(constructRoute(route))
            queryParameters.forEach { (key, value) ->
                parameter(key, value)
            }
        }
    }
}

suspend inline fun <reified Request, reified Response : Any> HttpClient.post(
    route: String,
    body: Request
): Result<Response, DataError.Network> {
    return safeCall {
        post {
            url(constructRoute(route))
            setBody(body)
        }
    }
}

suspend inline fun <reified Response : Any> HttpClient.delete(
    route: String,
    queryParameters: Map<String, Any?> = mapOf()
): Result<Response, DataError.Network> {
    return safeCall {
        delete {
            url(constructRoute(route))
            queryParameters.forEach { (key, value) ->
                parameter(key, value)
            }
        }
    }
}

suspend inline fun <reified T> safeCall(
    execute: () -> HttpResponse
): Result<T, DataError.Network> {
    val response = try {
        execute()
    } catch (e: UnresolvedAddressException) {
        e.printStackTrace()
        return Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: SerializationException) {
        e.printStackTrace()
        return Result.Error(DataError.Network.SERIALIZATION)
    } catch (e: Exception) {
        if (e is CancellationException) throw e
        e.printStackTrace()
        return Result.Error(DataError.Network.UNKNOWN)
    }

    return responseToResult(response)
}

suspend inline fun <reified T> responseToResult(
    response: HttpResponse
): Result<T, DataError.Network> {
    return when (response.status.value) {
        in 200..299 -> Result.Success(response.body<T>())
        401 -> Result.Error(DataError.Network.UNAUTHORIZED)
        408 -> Result.Error(DataError.Network.REQUEST_TIMEOUT)
        409 -> Result.Error(DataError.Network.CONFLICT)
        413 -> Result.Error(DataError.Network.PAYLOAD_TOO_LARGE)
        429 -> Result.Error(DataError.Network.TOO_MANY_REQUESTS)
        in 500..599 -> Result.Error(DataError.Network.SERVER_ERROR)
        else -> Result.Error(DataError.Network.UNKNOWN)
    }
}

fun constructRoute(route: String): String {
    return when {
        route.contains(BuildConfig.BASE_URL) -> route
        route.startsWith("/") -> BuildConfig.BASE_URL + route
        else -> BuildConfig.BASE_URL + "/$route"
    }
}
```

data source에서의 사용은 깔끔하고 일관된다:
```kotlin
suspend fun getNotes(): Result<List<NoteDto>, DataError.Network> {
    return httpClient.get(route = "/notes")
}
```

---

## 언제 무엇을 사용하나

| 시나리오 | 오류 타입 | 반환 예시 |
|---|---|---|
| 네트워크 호출 | `DataError.Network` | `Result<List<NoteDto>, DataError.Network>` |
| 로컬 DB 접근 | `DataError.Local` | `Result<Note, DataError.Local>` |
| Repository (여러 소스) | `DataError` (상위 타입) | `Result<List<Note>, DataError>` |
| 도메인 검증 | 커스텀 `Error` enum | `EmptyResult<PasswordValidationError>` |
| 인증 로직 | 커스텀 `Error` enum | `Result<User, AuthError>` |

`Result` 래퍼는 데이터 레이어에 국한되지 않는다 — 함수가 타입이 지정된 성공 및 실패 결과를 가지는 곳이라면 어디서든 사용하라.
