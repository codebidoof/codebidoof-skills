---
name: kmp-error-handling
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 범용 Result 래퍼, 에러 타입, 확장 헬퍼 - Result<T, E>, DataError, EmptyResult, map, onSuccess, onFailure. 에러 타입을 정의할 때, Result 래퍼를 만들 때, 성공/실패 흐름을 처리할 때, 에러를 매핑할 때, 또는 앱의 어디에서든(데이터 레이어뿐 아니라 검증, 인증, 도메인 로직에서도) 타입이 지정된 에러를 다룰 때마다 이 스킬을 사용하라. "Result 래퍼", "에러 처리", "DataError", "onSuccess", "onFailure", "EmptyResult", "결과 매핑", "에러 타입", "검증 에러", "타입이 지정된 에러" 같은 문구에서 트리거된다.
---

# KMP 에러 처리

`Result`, `Error`, `DataError`, 확장 헬퍼는 순수 Kotlin이며 `core:domain`의 `commonMain`에 있다. HTTP 안전한 호출의 예외-에러 매핑만이 플랫폼별이다.

## Result 래퍼 (`core:domain`)

모든 레이어 — 데이터, 도메인, 프레젠테이션, 검증, 함수가 타입이 지정된 에러로 성공하거나 실패할 수 있는 모든 곳 — 에서 동작하는 범용의 타입 지정 Result.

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

이것들은 `Result` 정의 옆에 둔다:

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

## 공유 에러 타입 (`core:domain`)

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

### Feature 전용 에러

feature는 `Error`를 구현하여 자신만의 에러 타입을 정의한다:

```kotlin
enum class PasswordValidationError : Error {
    TOO_SHORT,
    NO_UPPERCASE,
    NO_DIGIT
}

// Used with Result — always a single error, not a list:
fun validatePassword(pw: String): EmptyResult<PasswordValidationError>
```

여러 개의 검증 에러는 지원하지 않는다 — Result마다 항상 단일 에러 타입을 반환하라.

---

## 예외 처리 철학

예상되는 실패에 대해 절대 예외를 던지지 마라 — 항상 `Result.Error`를 반환하라. 예외는 그 예외를 책임지는 레이어에서 잡아라:

| 예외 출처 | 잡는 곳 | 예시 |
|---|---|---|
| HTTP / 네트워크 | 데이터 레이어 | `UnresolvedAddressException` (Android) / `DarwinHttpRequestException` (iOS) → `DataError.Network.NO_INTERNET` |
| 데이터베이스 / 디스크 | 데이터 레이어 | `androidx.sqlite.SQLiteException` → `DataError.Local.DISK_FULL` / `UNKNOWN` |
| 비즈니스 로직 | 도메인 레이어 | 잘못된 입력 → `Result.Error(ValidationError.TOO_SHORT)` |
| 프레젠테이션 | 프레젠테이션 레이어 | 그 레이어에서 잡아 `Result.Error`로 매핑 |

예외를 소유한 레이어가 그것을 잡아 타입이 지정된 `Result.Error`로 변환한다. 상위 레이어는 예상되는 실패에 대해 원시 예외를 절대 보지 않는다.

`commonMain`에서는 공통 Kotlin에 존재하는 예외 타입만 잡을 수 있다. `java.net.*`, `java.io.*`, `android.database.sqlite.*` 예외(예: `SQLiteFullException`)는 iOS에서 컴파일되지 않는다 — Room의 번들 드라이버는 두 플랫폼 모두에서 멀티플랫폼 `androidx.sqlite.SQLiteException`을 던진다. 플랫폼마다 다른 예외는 `androidMain` / `iosMain`에서 잡는다([안전한 호출 헬퍼](#안전한-호출-헬퍼-coredata) 참고).

---

## 에러를 UiText로 매핑하기

사용자에게 표시되는 모든 에러 타입에는 `.toUiText()` 확장 함수가 있어야 한다. 다음 위치에 두어라:

- **Feature의 `presentation` 모듈** — 에러가 feature 전용인 경우(예: `AuthError.toUiText()`)
- **`core:presentation`** — 에러가 여러 feature에서 공유되는 경우(예: `DataError.toUiText()`)

에러가 순수하게 내부용이고 사용자에게 절대 표시되지 않는다면(예: 재시도 신호, 내부 상태 마커) `.toUiText()` 매핑이 필요 없다.

```kotlin
// core:presentation
fun DataError.toUiText(): UiText {
    return when (this) {
        DataError.Network.NO_INTERNET -> UiText.Resource(Res.string.error_no_internet)
        DataError.Network.SERVER_ERROR -> UiText.Resource(Res.string.error_server)
        DataError.Network.UNAUTHORIZED -> UiText.Resource(Res.string.error_unauthorized)
        DataError.Local.DISK_FULL -> UiText.Resource(Res.string.error_disk_full)
        // ... map all user-facing cases
        else -> UiText.Resource(Res.string.error_unknown)
    }
}
```

---

## 안전한 호출 헬퍼 (`core:data`)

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
    noinline execute: suspend () -> HttpResponse
): Result<T, DataError.Network> {
    return platformSafeCall(
        execute = execute,
        handleResponse = { response -> responseToResult(response) }
    )
}

// Network exceptions differ per platform, so the try/catch is expect/actual.
expect suspend fun <T> platformSafeCall(
    execute: suspend () -> HttpResponse,
    handleResponse: suspend (HttpResponse) -> Result<T, DataError.Network>
): Result<T, DataError.Network>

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
        route.contains(BuildKonfig.BASE_URL) -> route
        route.startsWith("/") -> BuildKonfig.BASE_URL + route
        else -> BuildKonfig.BASE_URL + "/$route"
    }
}
```

`BuildConfig`는 Android 전용이다. `BuildKonfig`는 `buildkonfig` 컨벤션 플러그인이 공통 코드용으로 생성한다(**kmp-module-structure** 참고).

### 플랫폼 actual

Android(OkHttp 엔진)에서는 연결 실패가 `java.net` 예외로 나타난다. iOS(Darwin 엔진)에서는 `NSError`를 감싼 `DarwinHttpRequestException`으로 나타난다 — `UnresolvedAddressException`만 잡으면 iOS에서 "인터넷 없음" 대신 "알 수 없는 에러"를 보고하게 된다.

```kotlin
// core:data — androidMain
actual suspend fun <T> platformSafeCall(
    execute: suspend () -> HttpResponse,
    handleResponse: suspend (HttpResponse) -> Result<T, DataError.Network>
): Result<T, DataError.Network> {
    return try {
        handleResponse(execute())
    } catch (e: UnknownHostException) {
        e.printStackTrace()
        Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: UnresolvedAddressException) {
        e.printStackTrace()
        Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: ConnectException) {
        e.printStackTrace()
        Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: SocketTimeoutException) {
        e.printStackTrace()
        Result.Error(DataError.Network.REQUEST_TIMEOUT)
    } catch (e: HttpRequestTimeoutException) {
        e.printStackTrace()
        Result.Error(DataError.Network.REQUEST_TIMEOUT)
    } catch (e: SerializationException) {
        e.printStackTrace()
        Result.Error(DataError.Network.SERIALIZATION)
    } catch (e: Exception) {
        if (e is CancellationException) throw e
        e.printStackTrace()
        Result.Error(DataError.Network.UNKNOWN)
    }
}
```

```kotlin
// core:data — iosMain
actual suspend fun <T> platformSafeCall(
    execute: suspend () -> HttpResponse,
    handleResponse: suspend (HttpResponse) -> Result<T, DataError.Network>
): Result<T, DataError.Network> {
    return try {
        handleResponse(execute())
    } catch (e: DarwinHttpRequestException) {
        e.printStackTrace()
        Result.Error(e.toNetworkError())
    } catch (e: UnresolvedAddressException) {
        e.printStackTrace()
        Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: HttpRequestTimeoutException) {
        e.printStackTrace()
        Result.Error(DataError.Network.REQUEST_TIMEOUT)
    } catch (e: SerializationException) {
        e.printStackTrace()
        Result.Error(DataError.Network.SERIALIZATION)
    } catch (e: Exception) {
        if (e is CancellationException) throw e
        e.printStackTrace()
        Result.Error(DataError.Network.UNKNOWN)
    }
}

private fun DarwinHttpRequestException.toNetworkError(): DataError.Network {
    val nsError = origin
    if (nsError.domain != NSURLErrorDomain) return DataError.Network.UNKNOWN
    return when (nsError.code) {
        NSURLErrorNotConnectedToInternet,
        NSURLErrorNetworkConnectionLost,
        NSURLErrorCannotFindHost,
        NSURLErrorDNSLookupFailed,
        NSURLErrorCannotConnectToHost -> DataError.Network.NO_INTERNET
        NSURLErrorTimedOut -> DataError.Network.REQUEST_TIMEOUT
        else -> DataError.Network.UNKNOWN
    }
}
```

DataSource에서의 사용은 깔끔하고 일관된다:
```kotlin
suspend fun getNotes(): Result<List<NoteDto>, DataError.Network> {
    return httpClient.get(route = "/notes")
}
```

---

## 언제 무엇을 사용할까

| 시나리오 | 에러 타입 | 반환 예시 |
|---|---|---|
| 네트워크 호출 | `DataError.Network` | `Result<List<NoteDto>, DataError.Network>` |
| 로컬 DB 접근 | `DataError.Local` | `Result<Note, DataError.Local>` |
| Repository (여러 소스) | `DataError` (상위 타입) | `Result<List<Note>, DataError>` |
| 도메인 검증 | 커스텀 `Error` enum | `EmptyResult<PasswordValidationError>` |
| 인증 로직 | 커스텀 `Error` enum | `Result<User, AuthError>` |

`Result` 래퍼는 데이터 레이어에 국한되지 않는다 — 함수가 타입이 지정된 성공과 실패 결과를 갖는 곳이라면 어디서든 사용하라.
