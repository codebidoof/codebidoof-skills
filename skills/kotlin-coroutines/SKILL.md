---
name: kotlin-coroutines
description: |
  Android/KMP를 위한 Kotlin 코루틴 — suspend 함수, 취소 안전성, 구조화된 동시성, 병렬 실행, 동기화, 스코프, 블로킹 코드 감싸기, 협력적 취소. 코루틴, suspend 함수, 코루틴 스코프, 또는 주로 Flow에 관한 것이 아닌 모든 비동기 Kotlin 코드를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "코루틴", "suspend", "async", "launch", "withContext", "Dispatchers", "ensureActive", "NonCancellable", "Mutex", "limitedParallelism", "coroutineScope", "supervisorScope", "viewModelScope", "애플리케이션 스코프", "병렬 실행", "블로킹 코드", "runBlocking", "취소", "yield" 같은 문구에 트리거하라.
---

# Kotlin Coroutines (Android / KMP)

> Flow 타입, 연산자, stateIn/shareIn, 백프레셔, 생명주기 인식 수집에 대해서는 **kotlin-flows**를 참고하라.

## 취소 안전성: ensureActive()

여러 개의 순차적인 suspend 호출을 포함하는 suspend 컨텍스트에서 `Exception`이나 `Throwable`을 catch할 때는, **항상** catch 블록의 **첫 줄**에서 `coroutineContext.ensureActive()`를 호출하라. 이렇게 하면 `CancellationException`을 조용히 삼키는 것을 막을 수 있다. 그것을 삼키면 취소 후에도 코루틴이 계속 실행되어 일관되지 않은 상태를 초래한다.

**올바른 예:**
```kotlin
suspend fun syncData() {
    try {
        val data = remoteDataSource.fetch()   // suspend call 1
        localDataSource.insert(data)          // suspend call 2
    } catch (e: Exception) {
        coroutineContext.ensureActive()        // ← FIRST LINE — rethrows if cancelled
        // Handle the actual error (network, DB, etc.)
        logger.error("Sync failed", e)
    }
}
```

**잘못된 예 — CancellationException을 삼킨다:**
```kotlin
suspend fun syncData() {
    try {
        val data = remoteDataSource.fetch()
        localDataSource.insert(data)
    } catch (e: Exception) {
        // BUG: If cancellation happened between fetch() and insert(),
        // CancellationException is caught here and silently swallowed.
        logger.error("Sync failed", e)
    }
}
```

catch 블록이 suspend 호출을 하나만 포함하거나 전혀 포함하지 않는다면, `ensureActive()`는 여전히 좋은 관행이지만 덜 중요하다.

---

## NonCancellable과 원자적 작업

| 시나리오 | 접근 방식 |
|---|---|
| 정리 작업 (리소스 닫기, 로그 flush) | `withContext(NonCancellable) { ... }` |
| 모두 완료되어야 하는 여러 단계의 suspend 호출 | `applicationScope`를 주입하고, 그 안에서 launch |
| 원자적이어야 하는 여러 데이터베이스 쓰기 | Room `withTransaction { }` |

**정리 — NonCancellable:**
```kotlin
suspend fun disconnect() {
    withContext(NonCancellable) {
        socket.sendCloseFrame()
        socket.awaitClose()
    }
}
```

**여러 단계의 원자적 작업 — application scope:**
```kotlin
class SyncRepository(
    private val applicationScope: CoroutineScope,
    private val remoteDataSource: RemoteDataSource,
    private val localDataSource: LocalDataSource
) {
    suspend fun syncAndNotify() {
        // Runs independently of the caller's lifecycle.
        // If the ViewModel is cleared mid-sync, this still completes.
        applicationScope.launch {
            val data = remoteDataSource.fetch()
            localDataSource.insert(data)
            notificationService.notifyComplete()
        }.join() // optional: suspend until done
    }
}
```

**데이터베이스 트랜잭션 — DB에 대해서는 application scope보다 선호된다:**
```kotlin
suspend fun moveNote(noteId: String, targetFolderId: String) {
    db.withTransaction {
        noteDao.removeFromCurrentFolder(noteId)
        noteDao.insertIntoFolder(noteId, targetFolderId)
    }
}
```

비즈니스 로직이나 여러 단계의 작업에 `withContext(NonCancellable)`을 **절대** 사용하지 마라 — 그 블록 동안 코루틴이 취소되는 것을 막는데, 이는 짧은 정리 작업에만 적절하다.

---

## 블로킹 코드와 Main 안전성

**규칙:** suspend 함수나 코루틴에서 블로킹 코드를 직접 호출하지 마라. 항상 올바른 디스패처로 suspend 함수를 노출하는 전용 클래스로 감싸라.

| 작업 유형 | 디스패처 |
|---|---|
| 파일 I/O, 네트워크, 데이터베이스, 스트림 읽기/쓰기 | `Dispatchers.IO` |
| CPU 집약적 작업 (이미지 압축, JSON 파싱, 큰 목록 정렬) | `Dispatchers.Default` |

```kotlin
class FileReader(private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun readFile(path: Path): ByteArray = withContext(ioDispatcher) {
        path.toFile().readBytes()   // blocking call — safe inside withContext(IO)
    }
}
```

```kotlin
class ImageCompressor(private val defaultDispatcher: CoroutineDispatcher = Dispatchers.Default) {
    suspend fun compress(bitmap: Bitmap, quality: Int): ByteArray = withContext(defaultDispatcher) {
        val stream = ByteArrayOutputStream()
        bitmap.compress(Bitmap.CompressFormat.JPEG, quality, stream)
        stream.toByteArray()
    }
}
```

**코루틴에서 `Thread.sleep()`을 절대 사용하지 마라.** 대신 `delay()`를 사용하라 — 스레드를 블로킹하지 않고 일시 중단한다.

---

## 병렬 실행

**규칙:** 서로 독립적인 두 suspend 함수를 절대 순차적으로 실행하지 마라. `async`나 별도의 `launch` 블록을 사용하라.

### Fail-fast — `coroutineScope + async`

하나가 실패하면 모든 형제가 취소된다:

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val userDeferred = async { userRepository.getUser() }
    val statsDeferred = async { statsRepository.getStats() }
    val notificationsDeferred = async { notificationRepository.getRecent() }

    Dashboard(
        user = userDeferred.await(),
        stats = statsDeferred.await(),
        notifications = notificationsDeferred.await()
    )
}
```

### 독립적 — `supervisorScope + async`

하나가 실패해도 나머지는 계속된다:

```kotlin
suspend fun loadDashboard(): Dashboard = supervisorScope {
    val userDeferred = async { userRepository.getUser() }
    val statsDeferred = async {
        try {
            statsRepository.getStats()
        } catch (e: Exception) {
            coroutineContext.ensureActive()
            null  // stats are optional
        }
    }

    Dashboard(
        user = userDeferred.await(),
        stats = statsDeferred.await()
    )
}
```

### 결과 수집을 위한 awaitAll

```kotlin
suspend fun fetchAllPages(urls: List<String>): List<Page> = coroutineScope {
    urls.map { url ->
        async { api.fetchPage(url) }
    }.awaitAll()
}
```

### 별도의 launch 블록 — 반환값이 필요 없을 때

```kotlin
viewModelScope.launch {
    launch { analyticsTracker.trackScreenView("profile") }
    launch { prefetchService.prefetchRelatedData(userId) }
    // Both run in parallel, neither blocks the other
}
```

---

## 동기화

| 필요 | 도구 |
|---|---|
| **suspend** 코드의 임계 영역 보호 | `Mutex` |
| (non-suspend를 포함한) **모든** 실행을 하나의 스레드로 제한 | `limitedParallelism(1)` |

### Mutex — suspend 전용 임계 영역용

```kotlin
class InMemoryCache<K, V> {
    private val mutex = Mutex()
    private val map = mutableMapOf<K, V>()

    suspend fun getOrPut(key: K, compute: suspend () -> V): V {
        mutex.withLock {
            map[key]?.let { return it }
            val value = compute()
            map[key] = value
            return value
        }
    }
}
```

### limitedParallelism(1) — 스레드 제한용

```kotlin
class TokenStorage(
    private val prefs: SharedPreferences
) {
    // Single-thread dispatcher — safe for non-suspend SharedPreferences calls
    private val dispatcher = Dispatchers.IO.limitedParallelism(1)

    suspend fun saveToken(token: String) = withContext(dispatcher) {
        prefs.edit().putString("token", token).commit()
    }

    suspend fun getToken(): String? = withContext(dispatcher) {
        prefs.getString("token", null)
    }
}
```

I/O 중심의 제한된 작업에는 `Dispatchers.IO.limitedParallelism(1)`을, CPU 중심의 제한된 작업에는 `Dispatchers.Default.limitedParallelism(1)`을 사용하라.

---

## 커스텀 스코프와 Application Scope

커스텀 코루틴 스코프는 하나의 자식 실패가 전체 스코프를 취소하지 않도록 `SupervisorJob()`을 사용해야 한다:

```kotlin
val myScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
```

### Application scope — Android / KMP

`Application` 클래스에서 생성하고 Koin으로 주입하라:

```kotlin
class MyApp : Application() {
    val applicationScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
}
```

```kotlin
// Koin module
val appModule = module {
    single<CoroutineScope>(named("applicationScope")) {
        (androidApplication() as MyApp).applicationScope
    }
}
```

```kotlin
// Inject where needed
class SyncRepository(
    @Named("applicationScope") private val applicationScope: CoroutineScope,
    private val api: Api,
    private val dao: NoteDao
) {
    suspend fun syncNotes() {
        applicationScope.launch {
            val notes = api.fetchNotes()
            dao.upsertAll(notes)
        }.join()
    }
}
```

**application scope를 사용할 때:** ViewModel이나 화면 생명주기보다 오래 살아야 하는 여러 단계의 작업(예: 화면에서 시작되었지만 사용자가 다른 곳으로 이동해도 끝나야 하는 동기화). 여러 단계의 작업이 순전히 데이터베이스 작업이라면 대신 Room 트랜잭션을 선호하라.

---

## 협력적 취소

### ensureActive() — 루프에서의 저렴한 확인

```kotlin
suspend fun processItems(items: List<Item>) {
    for (item in items) {
        ensureActive()  // throws CancellationException if cancelled — cheap, no thread yield
        processItem(item)
    }
}
```

### yield() — 블로킹 코드를 suspend로 변환할 때

```kotlin
suspend fun processLargeFile(file: File) = withContext(Dispatchers.IO) {
    file.bufferedReader().useLines { lines ->
        lines.forEach { line ->
            yield()  // checks cancellation AND yields the thread to other coroutines
            parseLine(line)
        }
    }
}
```

**루프에는 `ensureActive()`를 골라라** (더 저렴하다 — 플래그만 확인한다). **블로킹 코드를 감쌀 때는 `yield()`를 골라라** (스레드를 양보하여 같은 디스패처의 다른 코루틴이 실행될 수 있게 한다).

---

## runBlocking

`runBlocking`은 다음에서**만** 허용된다:

1. **테스트** — `runTest`가 선호되지만, 단순한 경우에는 `runBlocking`도 동작한다
2. **일반 Kotlin `main()` 함수** — suspend 세계로 연결하는 진입점
3. **코루틴을 launch할 수 없으면서 백그라운드 스레드임이 확실한 컨텍스트** — 예: Retrofit `Interceptor` (OkHttp가 이것이 자체 스레드 풀에서 실행됨을 보장한다)

```kotlin
// Retrofit interceptor — OK because OkHttp runs interceptors on background threads
class AuthInterceptor(private val tokenProvider: TokenProvider) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = runBlocking { tokenProvider.getToken() }
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()
        return chain.proceed(request)
    }
}
```

다음에서는 `runBlocking`을 **절대** 사용하지 마라:
- Android 메인 스레드에서 — UI를 블로킹한다
- 기존 코루틴 안에서 — 스레드를 블로킹하고 교착 상태를 일으킬 수 있다
- 코루틴 스코프를 사용할 수 있는 모든 Android 프로덕션 코드에서

---

## 테스트

`runTest`, Turbine, `UnconfinedTestDispatcher`, `Dispatchers.setMain()`을 포함한 전체 코루틴 테스트 패턴은 **android-testing** 스킬을 참고하라.

**테스트 용이성 규칙:** non-Main 디스패처로 디스패치하면서 **동시에** 단위 테스트되는 모든 클래스에는 `CoroutineDispatcher`를 주입하라. 이렇게 하면 테스트가 `Dispatchers.IO` / `Dispatchers.Default`를 테스트 디스패처로 교체할 수 있다:

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun refreshNotes() = withContext(ioDispatcher) {
        val notes = api.fetchNotes()
        dao.upsertAll(notes)
    }
}
```

---

## 흔한 실수

| 실수 | 해결 |
|---|---|
| `ensureActive()` 없이 `Exception`을 catch | catch의 첫 줄로 `coroutineContext.ensureActive()`를 추가 |
| 독립적인 suspend 호출을 순차 실행 | `async` + `awaitAll` 또는 병렬 `launch` |
| 코루틴에서 `Thread.sleep()` | `delay()` |
| 비즈니스 로직에 `withContext(NonCancellable)` | application scope 또는 DB 트랜잭션 사용 |
| 메인 스레드에서 `runBlocking` | `viewModelScope.launch` 또는 적절한 스코프 |
| `GlobalScope.launch` | DI로 application scope 주입 |

---

## 체크리스트: 코루틴 코드 작성

- [ ] 순차적인 suspend 호출이 있는 suspend 컨텍스트의 모든 `catch(e: Exception)` / `catch(e: Throwable)`에서 `ensureActive()`가 첫 줄이다
- [ ] `withContext(Dispatchers.IO)`나 `withContext(Dispatchers.Default)` 없는 블로킹 호출이 없다
- [ ] 독립적인 suspend 호출은 병렬로 실행된다 (`async` / `launch`), 절대 순차적이지 않다
- [ ] `NonCancellable`은 정리 작업에만 사용된다 — 비즈니스 로직에는 사용되지 않는다
- [ ] 여러 단계의 DB 작업은 application scope가 아니라 트랜잭션을 사용한다
- [ ] 메인 스레드나 코루틴 안에서 `runBlocking`이 없다
- [ ] 모든 코루틴 컨텍스트에서 `Thread.sleep()` 대신 `delay()`를 사용한다
- [ ] 동기화는 올바른 도구를 사용한다 (suspend 전용에는 Mutex, 스레드 제한에는 `limitedParallelism(1)`)
- [ ] 커스텀 스코프는 `SupervisorJob()` + 적절한 디스패처를 사용한다
- [ ] `GlobalScope`가 없다 — 주입된 application scope를 사용한다
- [ ] 루프는 협력적 취소를 위해 `ensureActive()`를 호출한다
- [ ] 블로킹에서 suspend로의 변환은 협력적 취소를 위해 `yield()`를 사용한다
