---
name: kmp-integration-testing
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 통합 테스트 - 실제 프로덕션 클래스(실제 Repository, 실제 DAO, 실제 DataSource)를 서로 연결하고, 기기를 벗어나는 경계에서만 테스트 대역으로 교체한다: HTTP에는 Ktor MockEngine, 저장소에는 인메모리 Room(번들 SQLite 드라이버), 페이크(fake) Clock. 테스트는 commonTest에 있으며 iOS 시뮬레이터와 Android 기기 테스트로 실행된다(Robolectric 없음). 통합 테스트는 최소 하나의 I/O / 프로세스 / 외부 상태 경계를 넘는다. 데이터베이스, 네트워크, 파일 시스템, 시스템 시계를 건드리는 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "통합 테스트", "Room으로 Repository 테스트해 줘", "인메모리 Room", "Room.inMemoryDatabaseBuilder", "MockEngine", "동기화 테스트해 줘", "오프라인 우선 테스트해 줘", "데이터 레이어 테스트해 줘", "DAO 테스트해 줘", "실제 데이터베이스로 테스트해 줘" 같은 문구에서 트리거된다.
---

# KMP 통합 테스트

## 통합 테스트란 무엇인가 (명확한 정의)

통합 테스트는:

- **최소 하나의** I/O / 프로세스 / 외부 상태 경계를 넘는다.
- 기기 안에서 **실제** 프로덕션 클래스를 서로 연결한다 — 실제 Repository, 실제 DAO, 실제 DataSource, 실제 매퍼, 실제 도메인 로직.
- **기기를 벗어나는 경계에서만** 테스트 대역으로 교체한다: HTTP에는 Ktor `MockEngine`, 저장소에는 인메모리 Room(실제 엔진이지만 영속성 경계로서 허용됨), 페이크 `Clock`.

예시:

- ✅ `OfflineFirstNoteRepository` + 실제 `RemoteNoteDataSource` + 실제 `LocalNoteDataSource` + 인메모리 Room + `MockEngine` → 통합.
- ✅ `UserDao` + 인메모리 Room → 통합(데이터가 RAM에 있더라도 실제 SQLite 엔진).
- ✅ `LoginViewModel` + 실제 `AuthRepository` + `MockEngine` → 통합(네트워크 경계).
- ❌ `OfflineFirstNoteRepository` + 페이크 remote + 페이크 local → 단위(넘는 I/O 경계 없음).

### 다른 스킬로 전환해야 할 때

- 테스트가 I/O 없이 전적으로 메모리 안에서 실행된다 → **kmp-unit-testing**을 사용하라.
- 테스트가 기기나 시뮬레이터에서 Compose UI를 실행한다 → **kmp-ui-testing**을 사용하라.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | `kotlin.test` (공유 테스트에 JUnit4/JUnit5 어노테이션 없음) |
| 단언 | AssertK |
| Flow / StateFlow | Turbine |
| 네트워크 경계 | Ktor `MockEngine` (`io.ktor:ktor-client-mock`, 멀티플랫폼) |
| 저장소 경계 | `BundledSQLiteDriver`를 사용하는 인메모리 Room(`Room.inMemoryDatabaseBuilder`) |
| 시간 경계 | 생성자로 주입하는 페이크 `kotlin.time.Clock` |
| 실행기 | iOS 시뮬레이터(`iosSimulatorArm64Test`) + Android 기기 테스트(`connectedAndroidDeviceTest`) |

백그라운드 작업에는 공유 테스트 하네스가 없다: WorkManager(`WorkManagerTestInitHelper`)와 `BGTaskScheduler`는 플랫폼 API다. 여기서는 worker가 위임하는 공통 로직을 테스트하고, Android worker 연결 자체는 Android 전용 기기 테스트에서 테스트하라(**android-background** 스킬 참고).

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 이 테스트들은 Android 기기에서 실행되므로 이름에 공백을 쓸 수 없다. 백틱 문장 대신 단어를 밑줄로 이어라: `노트를_추가하면_저장되고_Flow로_방출된다`.
- 코드 식별자와 고유 명칭(`Flow`, `Room`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

---

## "경계"의 의미 — 규칙

기기 안에서는 **모든 것이 실제다**. 기기 경계에서는 **모든 것이 페이크다**.

| 경계 | 대체물 |
|---|---|
| 네트워크 (HTTP) | 테스트마다 구성하여 `HttpClientFactory.create(engine)`에 전달하는 Ktor `MockEngine` |
| 저장소 (DB) | `createTestDatabase()` — 플랫폼별로 만드는 인메모리 Room 데이터베이스(아래 참고) |
| 시간 | 페이크 `kotlin.time.Clock`을 주입하고, 프로덕션에서 `Clock.System.now()`를 절대 직접 읽지 마라 |
| 파일 시스템 | okio의 `FileSystem.SYSTEM_TEMPORARY_DIRECTORY` 아래의 임시 디렉터리로, `@BeforeTest`에서 만들고 `@AfterTest`에서 삭제한다 |

통합 테스트에서 *Repository*를 페이크로 만들고 있다면, 그 테스트는 사실 단위 테스트다 — 옮겨라.

---

## 통합에 대한 테스트 케이스를 나열하는 방법

단위 테스트와 같은 원칙이지만, 협업의 관점에서 질문한다:

> **"이 협업은 어떻게 깨질 수 있는가?"**

기본 체크리스트:

- 잘못된 형식의 네트워크 응답(누락된 필드, 잘못된 타입, 부분적인 JSON).
- HTTP 에러 상태(4xx, 5xx)와 캐시가 반응하는 방식.
- 네트워크 타임아웃 / `IOException`.
- 같은 DAO에 대한 동시 writer + reader.
- 부분적인 DB 쓰기(예: 부모 insert는 성공하고 자식 insert는 실패 — 롤백이 동작하는가?).
- 일시적 실패 → 재시도 성공(프로덕션 코드가 재시도하는 경우).
- 캐시와 진실 공급원의 불일치: 오래된 로컬 행, 새로운 원격 행, 어느 쪽이 이기는가?
- 페이크 `Clock`을 사용한 시간 기반 동작(토큰 만료, 디바운스 윈도우).
- 테스트가 DAO/Database 수준에 있다면 스키마 마이그레이션 경로.
- DTO의 알 수 없는 enum / 알 수 없는 판별자.

계약을 바꾸지 않고는 다른 협업 실패 모드를 더 댈 수 없을 때 멈춰라.

---

## Repository + 인메모리 Room

인메모리 빌더만이 플랫폼별 부분이다: Android에는 `Context`가 필요하고 iOS에는 필요 없다. `commonTest`에서 하나의 `expect` 함수 뒤에 숨겨라:

```kotlin
// commonTest
expect fun testDatabaseBuilder(): RoomDatabase.Builder<NoteDatabase>

fun createTestDatabase(): NoteDatabase = testDatabaseBuilder()
    .setDriver(BundledSQLiteDriver())
    .setQueryCoroutineContext(UnconfinedTestDispatcher())
    .build()

// androidDeviceTest
actual fun testDatabaseBuilder(): RoomDatabase.Builder<NoteDatabase> {
    val context = ApplicationProvider.getApplicationContext<Context>()
    return Room.inMemoryDatabaseBuilder<NoteDatabase>(context)
}

// iosTest
actual fun testDatabaseBuilder(): RoomDatabase.Builder<NoteDatabase> =
    Room.inMemoryDatabaseBuilder<NoteDatabase>()
```

`allowMainThreadQueries()`는 번들 드라이버에 존재하지 않으며 필요하지도 않다 — 모든 DAO 함수는 `suspend`다.

```kotlin
class NoteRepositoryRoomIntegrationTest {

    private lateinit var db: NoteDatabase
    private lateinit var repository: OfflineFirstNoteRepository

    @BeforeTest
    fun setUp() {
        db = createTestDatabase()
        repository = OfflineFirstNoteRepository(
            localDataSource = RoomNoteDataSource(db.noteDao()),
            remoteDataSource = FakeRemoteDataSource(),
            applicationScope = TestScope(UnconfinedTestDispatcher())
        )
    }

    @AfterTest
    fun tearDown() {
        db.close()
    }

    @Test
    fun 노트를_추가하면_저장되고_Flow로_방출된다() = runTest {
        repository.notesFlow.test {
            assertThat(awaitItem()).isEmpty()
            repository.upsertNote(Note(id = "1", title = "Hello"))
            assertThat(awaitItem()).hasSize(1)
        }
    }
}
```

teardown에서 항상 `db.close()`를 호출하라. 인메모리라고 해서 누수가 없다는 뜻은 아니다.

---

## Repository + Ktor MockEngine

```kotlin
@Test
fun 노트를_가져오면_응답을_파싱해_로컬에_저장한다() = runTest {
    val mockEngine = MockEngine { request ->
        assertThat(request.url.encodedPath).isEqualTo("/notes")
        respond(
            content = """[{"id":"1","title":"Hello"}]""",
            status = HttpStatusCode.OK,
            headers = headersOf(HttpHeaders.ContentType, "application/json")
        )
    }
    val httpClient = HttpClient(mockEngine) {
        install(ContentNegotiation) { json() }
    }
    val remote = KtorNoteDataSource(httpClient)
    val repository = OfflineFirstNoteRepository(
        localDataSource = RoomNoteDataSource(db.noteDao()),
        remoteDataSource = remote,
        applicationScope = TestScope(UnconfinedTestDispatcher())
    )

    val result = repository.fetchNotes()

    assertThat(result).isEqualTo(Result.Success(Unit))
    assertThat(db.noteDao().getAll()).hasSize(1)
}
```

`MockEngine`을 사용하면 람다 안에서 요청(URL, 메서드, 헤더, 본문)에 대해 단언할 수 있다. 그것을 활용하라 — 공짜 커버리지다.

---

## 다중 레이어 통합

전체 데이터 레이어를 연결해 오프라인 우선 동작을 엔드투엔드로 테스트하라:

```kotlin
@Test
fun 로컬_데이터를_즉시_방출한_뒤_동기화된_원격_데이터를_방출한다() = runTest {
    db.noteDao().upsertAll(listOf(NoteEntity("1", "Local Hello")))
    mockEngine.respondWith("""[{"id":"1","title":"Remote Hello"}]""")

    repository.notesFlow.test {
        assertThat(awaitItem().single().title).isEqualTo("Local Hello")
        repository.fetchNotes()
        assertThat(awaitItem().single().title).isEqualTo("Remote Hello")
    }
}
```

실제 `RemoteDataSource` + 실제 `LocalDataSource` + 실제 `Repository`. `MockEngine`과 인메모리 Room만이 대역이다.

---

## 통합 테스트가 위치하고 실행되는 곳

통합 테스트는 **`commonTest`**에 한 번 작성하고 두 플랫폼에서 실행한다:

| 테스트가 건드리는 것 | Android | iOS |
|---|---|---|
| `MockEngine` 및/또는 페이크 `Clock`만 | 호스트 JVM — `testAndroidHostTest` | `iosSimulatorArm64Test` |
| Room (인메모리) | **기기 테스트** — `connectedAndroidDeviceTest` | `iosSimulatorArm64Test` |

Android 타깃의 Room에는 실제 `Context`가 필요하므로, Room을 건드리는 테스트는 Android 호스트 JVM에서 실행할 수 없다(그러려면 Robolectric이 필요하다). 두 가지 규칙으로 이런 테스트를 호스트 실행에서 제외한다:

1. **클래스 이름을 `*IntegrationTest`로 지어라.** `kmp.library` 컨벤션 플러그인이 그 패턴을 호스트 테스트 태스크에서 제외한다(**kmp-module-structure** 참고):
   ```kotlin
   tasks.withType<Test>().configureEach {
       filter {
           excludeTestsMatching("*IntegrationTest")
           isFailOnNoMatchingTests = false
       }
   }
   ```
   `Test` 태스크는 JVM 호스트 테스트뿐이다 — 기기 테스트와 iOS 테스트는 영향을 받지 않는다.
2. **모듈에 호스트 테스트도 활성화되어 있다면**, `commonTest`의 `expect fun testDatabaseBuilder()`에는 `androidHostTest`에도 `actual`이 필요하다. 동작하는 척하지 말고 요란하게 실패하게 만들어라:
   ```kotlin
   // androidHostTest
   actual fun testDatabaseBuilder(): RoomDatabase.Builder<NoteDatabase> =
       error("Room integration tests run on a device or the iOS simulator, not on the host JVM")
   ```
   순수 데이터베이스 모듈(`:core:database`, `:feature:<name>:database`)에는 보통 단위 테스트가 없다 — 그런 곳에서는 호스트 테스트를 비활성화한 채로 두고 이 스텁을 생략하라.

통합 테스트는 iOS 시뮬레이터 **와** Android 기기/에뮬레이터 모두에서 통과해야 완료된 것이다.

---

## Robolectric 금지

이 프로젝트에서는 Robolectric을 사용하지 마라. 그것에 손이 간다면, 그 테스트는 다음 중 하나다:

- 단위 테스트(`kmp-unit-testing`으로 옮기고 Android 의존성을 페이크로 대체하라), 또는
- 실제 기기/에뮬레이터(Android)와 시뮬레이터(iOS)에서 실행해야 하는 통합 테스트.

Robolectric은 오해를 불러일으킬 정도로만 프레임워크를 흉내 낸다 — 실패가 기기에서 재현되지 않고, 통과한 테스트가 실제 기기의 버그를 가릴 수 있다.

---

## 여기서 뮤테이션 테스트는 선택 사항이다

`kotlin-mutation-testing`은 통합 테스트에서도 동작하지만, 테스트당 비용이 크다(Room이 부팅되고, MockEngine이 구동된다). 단위 테스트 스킬처럼 자동으로 적용하지 마라.

다음과 같은 경우에 사용하라:

- 통합 테스트 스위트가 가치가 높은 흐름(인증, 결제, 동기화 정확성)을 다룰 때.
- 특정 테스트가 계약을 실제로 실행하지 않고 통과하고 있다고 의심될 때.

기본 단계가 아니라 필요할 때 실행하라.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 것 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| 실제 서버를 호출하는 실제 네트워크 | 항상 `MockEngine`으로 대체하라. |
| `commonTest`의 `MockWebServer`, `AndroidJUnit4`, `ApplicationProvider`, 또는 `java.*` | JVM/Android 전용이라 iOS에서 컴파일되지 않는다. 플랫폼 관련 부분은 `testDatabaseBuilder()`의 `actual`에 두어라. |
| `close()` 없이 여러 테스트에서 같은 인메모리 DB 재사용 | `@BeforeTest` / `@AfterTest`에서 테스트마다 만들고 닫아라. |
| 프로덕션 코드가 병렬화하는데 `MockEngine` 요청 순서를 단언 | 순서가 아니라 요청의 *집합*에 대해 단언하라. |
| 프로덕션 코드가 `Dispatchers.IO`를 직접 사용하게 둠 | 디스패처를 주입하고 테스트에서는 `UnconfinedTestDispatcher`를 사용하라. |
| 통합 테스트에서 Repository를 페이크로 만듦 | 그것은 단위 테스트다 — 옮겨라. |
| 프로덕션에서 `Clock.System.now()`(또는 `System.currentTimeMillis()`)를 읽음 | `kotlin.time.Clock`을 주입하고, 테스트에서는 페이크를 사용하라. |
| "속도를 높이려고" Robolectric에 손을 뻗음 | (페이크를 사용하는) 단위 테스트로 옮기거나 기기/시뮬레이터에서 실행하라. |
| 한 플랫폼에서만 스위트를 실행 | `connectedAndroidDeviceTest`와 `iosSimulatorArm64Test`를 모두 실행하라 — SQLite 드라이버, HTTP 엔진, 스레딩이 다르다. |
