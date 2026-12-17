---
name: kmp-data-layer
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 데이터 레이어 패턴 - DataSource, Repository, DTO, 매퍼, Room 엔티티, Ktor HttpClient, 안전한 호출 헬퍼, 토큰 저장, 오프라인 우선. DataSource나 Repository를 작성하거나 리뷰할 때, DTO나 Room 엔티티를 만들 때, 매퍼를 작성할 때, Ktor HttpClient를 설정할 때, 네트워크 에러를 처리할 때, 토큰 갱신을 구현할 때마다 이 스킬을 사용하라. "Repository 만들어 줘", "DataSource 만들어 줘", "DAO 추가해 줘", "Ktor 클라이언트", "매퍼 작성해 줘", "DTO", "Room 엔티티", "네트워크 호출", "토큰 저장소", "오프라인 우선" 같은 문구에서 트리거된다.
---

# KMP 데이터 레이어

모든 데이터 레이어 코드는 플랫폼 API가 필요하지 않은 한 `commonMain`에 둔다. 플랫폼별 부분은 Ktor 엔진, Room 데이터베이스 빌더, DataStore 파일 경로뿐이며 — 각각 `androidMain` / `iosMain`에서 몇 줄이면 된다.

## 에러 처리

이 스킬은 **kmp-error-handling** 스킬에 정의된 `Result<T, E>`, `DataError`, 확장 헬퍼를 사용한다. 전체 `Result` 래퍼, `DataError` sealed interface, `map`/`onSuccess`/`onFailure`/`asEmptyResult` 확장은 그 스킬을 참고하라.

---

## DataSource와 Repository

- **DataSource** — 단일 데이터 소스(로컬 DB, 원격 API, 파일 시스템)에 접근한다. 데이터 레이어의 대부분의 클래스는 DataSource다.
- **Repository** — 여러 DataSource를 결합한다(예: 오프라인 우선을 위한 원격 API + 로컬 DB). 클래스가 실제로 여러 소스를 조율할 때만 "repository"라는 용어를 사용하라.

```kotlin
// Single source → data source
interface NoteLocalDataSource {
    suspend fun getNotes(): Result<List<Note>, DataError.Local>
    suspend fun insertNote(note: Note): EmptyResult<DataError.Local>
}

interface NoteRemoteDataSource {
    suspend fun fetchNotes(): Result<List<Note>, DataError.Network>
}

// Multiple sources → repository
interface NoteRepository {
    suspend fun getNotes(): Result<List<Note>, DataError>
    suspend fun sync(): EmptyResult<DataError>
}
```

## 도메인 레이어 계약

- `commonMain`의 순수 Kotlin — Android/프레임워크 import도, `java.*` import도 없다(`java.time` 대신 `kotlin.time` / `kotlinx-datetime`을, `java.util.UUID` 대신 `kotlin.uuid.Uuid`를 사용하라).
- 포함하는 것: 도메인 모델, DataSource/Repository **인터페이스**, 에러 타입.
- **ViewModel이 사용하는 모든 DataSource나 Repository는 `domain`에 인터페이스가 있어야 한다** — `presentation`이 절대 `data`에 의존하지 않도록 강제하고, 테스트를 가능하게 한다.

---

## DTO와 도메인 모델

- 항상 분리하라: DTO(데이터 레이어) ↔ 도메인 모델(도메인 레이어).
- 도메인 모델은 절대 Room 엔티티나 Ktor 요청/응답 본문에 직접 들어가지 않는다.
- 매퍼는 데이터 레이어에서 DTO 옆에 있는 간단한 확장 함수다:

```kotlin
fun NoteDto.toNote(): Note = Note(id = id, title = title, ...)
fun Note.toNoteDto(): NoteDto = NoteDto(id = id, title = title, ...)
fun NoteEntity.toNote(): Note = ...
fun Note.toNoteEntity(): NoteEntity = ...
```

---

## 구현체

구현체의 이름은 그것을 고유하게 만드는 것을 따라 지어라 — 절대 `Impl` 접미사를 붙이지 마라.

### DataSource (단일 소스)

```kotlin
class RoomNoteDataSource(private val dao: NoteDao) : NoteLocalDataSource {
    override suspend fun getNotes(): Result<List<Note>, DataError.Local> {
        return try {
            Result.Success(dao.getAllNotes().map { it.toNote() })
        } catch (e: Exception) {
            Result.Error(DataError.Local.UNKNOWN)
        }
    }
}
```

### Repository (여러 소스)

```kotlin
class OfflineFirstNoteRepository(
    private val localDataSource: NoteLocalDataSource,
    private val remoteDataSource: NoteRemoteDataSource
) : NoteRepository {
    override suspend fun getNotes(): Result<List<Note>, DataError> {
        return remoteDataSource.fetchNotes()
            .onSuccess { notes -> localDataSource.insertAll(notes) }
            .onFailure { localDataSource.getNotes() }
    }
}
```

`RoomNoteDataSource`, `KtorNoteDataSource`, `OfflineFirstNoteRepository` 같은 이름을 사용하라. 이름은 클래스가 무엇을 감싸는지 또는 어떻게 동작하는지를 알려 줘야 한다.

---

## Ktor — HttpClient 팩토리 (`core:data`)

클라이언트는 한 번만 구성하라. 테스트에서 목(mock) 엔진으로 교체할 수 있도록 엔진을 외부에서 받아라:

```kotlin
object HttpClientFactory {
    fun create(engine: HttpClientEngine): HttpClient = HttpClient(engine) {
        install(ContentNegotiation) { json() }
        install(Auth) {
            bearer {
                loadTokens { /* load from DataStore */ }
                refreshTokens { /* call refresh endpoint, save new tokens */ }
            }
        }
        install(Logging) { logger = Logger.DEFAULT; level = LogLevel.ALL }
        defaultRequest { contentType(ContentType.Application.Json) }
    }
}
```

`HttpClient`는 Koin으로 주입하라. 엔진만이 플랫폼별 부분이며 — 플랫폼 Koin 모듈이 제공한다(**kmp-di-koin** 참고):

| 소스 세트 | 아티팩트 | 엔진 |
|---|---|---|
| `commonMain` | `io.ktor:ktor-client-core`, `ktor-client-content-negotiation`, `ktor-serialization-kotlinx-json`, `ktor-client-auth`, `ktor-client-logging` | — |
| `androidMain` | `io.ktor:ktor-client-okhttp` | `OkHttp.create()` |
| `iosMain` | `io.ktor:ktor-client-darwin` | `Darwin.create()` |

```kotlin
// androidMain
actual val coreDataPlatformModule = module {
    single<HttpClientEngine> { OkHttp.create() }
}

// iosMain
actual val coreDataPlatformModule = module {
    single<HttpClientEngine> { Darwin.create() }
}
```

---

## Ktor — 안전한 호출 헬퍼 (`core:data`)

`safeCall` / `responseToResult` 헬퍼와 타입이 지정된 확장 함수(`HttpClient.get`, `HttpClient.post`, `HttpClient.delete`)를 사용해 DataSource 호출 지점을 깔끔하고 일관되게 유지하라. 이 헬퍼들의 전체 구현은 **kmp-error-handling** 스킬을 참고하라.

```kotlin
suspend fun getNotes(): Result<List<NoteDto>, DataError.Network> {
    return httpClient.get(route = "/notes")
}
```

---

## 토큰 저장

토큰은 DataStore에 저장하라(`core:data` 또는 전용 `:core:auth` / `:feature:auth:data` 모듈에서). Ktor `Auth` 플러그인이 토큰을 읽고 쓰며 401 갱신을 자동으로 처리한다.

DataStore는 멀티플랫폼이다: `androidx.datastore:datastore-preferences-core`는 `commonMain`에 들어간다. 플랫폼마다 다른 것은 파일 경로뿐이다:

```kotlin
// commonMain
internal const val DATA_STORE_FILE_NAME = "prefs.preferences_pb"

fun createDataStore(producePath: () -> String): DataStore<Preferences> =
    PreferenceDataStoreFactory.createWithPath(
        produceFile = { producePath().toPath() }   // okio.Path.Companion.toPath
    )

// androidMain
fun createDataStore(context: Context): DataStore<Preferences> = createDataStore {
    context.filesDir.resolve(DATA_STORE_FILE_NAME).absolutePath
}

// iosMain
@OptIn(ExperimentalForeignApi::class)
fun createDataStore(): DataStore<Preferences> = createDataStore {
    val directory = NSFileManager.defaultManager.URLForDirectory(
        directory = NSDocumentDirectory,
        inDomain = NSUserDomainMask,
        appropriateForURL = null,
        create = false,
        error = null
    )
    requireNotNull(directory).path + "/$DATA_STORE_FILE_NAME"
}
```

파일마다 정확히 하나의 `DataStore` 인스턴스를 만들어라(Koin `single`).

---

## Room (KMP 설정)

Room은 멀티플랫폼이다. Entity, DAO, `@Database` 클래스는 `room` 컨벤션 플러그인을 적용한 데이터베이스 모듈(`:core:database` 또는 `:feature:<name>:database`)의 `commonMain`에 둔다 — 이 플러그인은 `room-runtime`, `sqlite-bundled`, Room Gradle 플러그인, 타깃별 KSP 구성(`kspAndroid`, `kspIosArm64`, `kspIosSimulatorArm64`, `kspIosX64`)을 추가한다.

```kotlin
// commonMain
@Database(entities = [NoteEntity::class], version = 1)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}

// Room's KSP processor generates the actual implementations
@Suppress("NO_ACTUAL_FOR_EXPECT")
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase> {
    override fun initialize(): AppDatabase
}

fun createDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase = builder
    .setDriver(BundledSQLiteDriver())
    .setQueryCoroutineContext(Dispatchers.IO)   // import kotlinx.coroutines.IO
    .build()

// androidMain
fun databaseBuilder(context: Context): RoomDatabase.Builder<AppDatabase> {
    val dbFile = context.applicationContext.getDatabasePath("app.db")
    return Room.databaseBuilder<AppDatabase>(context.applicationContext, dbFile.absolutePath)
}

// iosMain
fun databaseBuilder(): RoomDatabase.Builder<AppDatabase> {
    val dbFile = documentDirectory() + "/app.db"   // NSDocumentDirectory, same lookup as DataStore
    return Room.databaseBuilder<AppDatabase>(name = dbFile)
}
```

KMP 전용 규칙:
- **모든 DAO 함수는 `suspend`이거나 `Flow`를 반환해야 한다** — 블로킹 DAO 함수는 iOS에서 컴파일되지 않는다.
- `LiveData`, `Cursor`, `SupportSQLiteDatabase`, `SupportSQLiteQuery`를 사용하지 마라. `SQLiteConnection` / `SQLiteDriver` API를 사용하라.
- `allowMainThreadQueries()`를 사용하지 마라 — 번들 드라이버에는 존재하지 않는다.

---

## Room 마이그레이션

`@Database(autoMigrations = [AutoMigration(from = 1, to = 2)])`를 선호하라. 스키마 변경이 자동 마이그레이션으로 처리하기에 너무 복잡하면 수동 `Migration` 객체를 사용하라. KMP에서는 (`SupportSQLiteDatabase` 오버로드가 아니라) `migrate(connection: SQLiteConnection)`을 오버라이드하고 `connection.execSQL(...)`로 구문을 실행하라.

---

## 오프라인 우선 (해당하는 경우)

**Room을 단일 진실 공급원으로** 삼아라: 네트워크에서 가져오기 → Room에 저장 → DB `Flow`를 ViewModel에 노출. ViewModel은 절대 네트워크 응답을 직접 관찰하지 않는다.

이 패턴은 선택 사항이다 — 프로젝트에 오프라인 지원이 필요할 때 적용하라.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| DataSource 인터페이스 | `<Entity><Local/Remote>DataSource` | `NoteLocalDataSource`, `NoteRemoteDataSource` |
| DataSource 구현체 | 고유하게 만드는 것을 설명 | `RoomNoteDataSource`, `KtorNoteDataSource` |
| Repository 인터페이스 | `<Entity>Repository`(여러 소스일 때만) | `NoteRepository` |
| Repository 구현체 | 고유하게 만드는 것을 설명 | `OfflineFirstNoteRepository` |
| DTO | `<Model>Dto` | `NoteDto` |
| Room 엔티티 | `<Model>Entity` | `NoteEntity` |
| 매퍼 | 소스 타입에 대한 확장 함수 | `fun NoteDto.toNote()` |

---

## 체크리스트: 새 DataSource나 Repository 추가하기

- [ ] `feature:domain`에 도메인 모델을 정의한다
- [ ] `feature:domain`에 DataSource 또는 Repository 인터페이스를 정의한다
- [ ] `feature:domain`에 feature 전용 에러 타입을 정의한다(`Error` 구현) — **kmp-error-handling** 스킬 참고
- [ ] `feature:data`에 DTO와 Room 엔티티를 정의한다
- [ ] `feature:data`에 매퍼를 확장 함수로 작성한다
- [ ] `feature:data`(`commonMain`)에 DataSource(단일 소스) 또는 Repository(여러 소스)를 구현하고, 고유하게 만드는 것을 따라 이름을 짓는다
- [ ] 플랫폼 API가 필요한 것은 모두 인터페이스나 `expect`/`actual` 뒤에 두고, 구현은 `androidMain` **과** `iosMain`에 둔다
