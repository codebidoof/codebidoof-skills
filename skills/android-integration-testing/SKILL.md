---
name: android-integration-testing
description: |
  Android용 통합 테스트 - 실제 프로덕션 클래스들(실제 리포지토리, 실제 DAO, 실제 데이터 소스)을 서로 연결하고, 디바이스 밖으로 나가는 경계에서만 테스트 더블로 교체한다: HTTP에는 Ktor MockEngine, 저장소에는 인메모리 Room, 페이크(fake) Clock, 백그라운드 작업에는 WorkManagerTestInitHelper. 계측(instrumented) 테스트를 선호한다(Robolectric 사용 안 함). 통합 테스트는 최소 하나의 I/O / 프로세스 / 외부 상태 경계를 넘는다. 데이터베이스, 네트워크, 파일 시스템, 시스템 시계, 백그라운드 작업 스케줄러에 닿는 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "통합 테스트", "Room으로 Repository 테스트해 줘", "인메모리 Room", "Room.inMemoryDatabaseBuilder", "MockEngine", "MockWebServer", "동기화 테스트해 줘", "오프라인 우선 테스트해 줘", "데이터 레이어 테스트해 줘", "DAO 테스트해 줘", "실제 데이터베이스로 테스트해 줘" 같은 문구에 트리거된다.
---

# Android 통합 테스트

## 통합 테스트란 무엇인가 (명확한 정의)

통합 테스트는:

- **최소 하나의** I/O / 프로세스 / 외부 상태 경계를 넘는다.
- 디바이스 내부에서 **실제** 프로덕션 클래스들을 서로 연결한다 — 실제 리포지토리, 실제 DAO, 실제 데이터 소스, 실제 매퍼, 실제 도메인 로직.
- **디바이스 밖으로 나가는 경계에서만** 테스트 더블로 교체한다: HTTP에는 Ktor `MockEngine`, 저장소에는 인메모리 Room(실제 엔진이지만 영속성 경계로서 허용됨), 페이크 `Clock`, 백그라운드 스케줄링에는 `WorkManagerTestInitHelper`.

예시:

- ✅ `OfflineFirstNoteRepository` + 실제 `RemoteNoteDataSource` + 실제 `LocalNoteDataSource` + 인메모리 Room + `MockEngine` → 통합.
- ✅ `UserDao` + 인메모리 Room → 통합(데이터가 RAM에 있더라도 실제 SQLite 엔진).
- ✅ `LoginViewModel` + 실제 `AuthRepository` + `MockEngine` → 통합(네트워크 경계).
- ❌ `OfflineFirstNoteRepository` + 페이크 remote + 페이크 local → 단위(넘는 I/O 경계 없음).

### 다른 스킬로 전환해야 할 때

- 테스트가 I/O 없이 완전히 인메모리로 실행된다 → **android-unit-testing**을 사용하라.
- 테스트가 디바이스에서 Compose UI를 실행한다 → **android-ui-testing**을 사용하라.

---

## 스택

| 관심사 | 라이브러리 |
|---|---|
| 테스트 프레임워크 | JUnit5 (러너가 강제하면 JUnit4) |
| 단언 | AssertK |
| Flow / StateFlow | Turbine |
| 네트워크 경계 | Ktor `MockEngine` (OkHttp라면 `MockWebServer`) |
| 저장소 경계 | 인메모리 Room (`Room.inMemoryDatabaseBuilder`) |
| 시간 경계 | 생성자로 주입한 페이크 `Clock` |
| 백그라운드 작업 | `WorkManagerTestInitHelper` + `SynchronousExecutor` |
| 러너 | Android 계측 (`AndroidJUnitRunner`) |

---

## 테스트 이름 — 반드시 한국어로

**모든 `@Test` 메서드명은 예외 없이 한국어로 작성하라.** 프로젝트의 기존 테스트가 영어 이름이더라도 새로 작성하는 테스트는 한국어로 쓴다.

- 이 테스트들은 Android 기기에서 실행되므로 이름에 공백을 쓸 수 없다. 백틱 문장 대신 단어를 밑줄로 이어라: `노트를_추가하면_저장되고_Flow로_방출된다`.
- 코드 식별자와 고유 명칭(`Flow`, `Room`)은 번역하지 말고 원문 그대로 넣어라.
- 이 규칙은 테스트 메서드명에만 적용된다. 테스트 클래스, `setUp` / `tearDown`, 헬퍼, 페이크의 이름은 영어로 유지하라.

---

## "경계"의 의미 — 규칙

디바이스 내부에서는 **모든 것이 실제다**. 디바이스 경계에서는 **모든 것을 페이크로 만든다**.

| 경계 | 대체물 |
|---|---|
| 네트워크 (HTTP) | 테스트마다 설정한 Ktor `MockEngine`, 또는 OkHttp라면 `MockWebServer` |
| 저장소 (DB) | `Room.inMemoryDatabaseBuilder(context, MyDatabase::class.java).allowMainThreadQueries().build()` |
| 시간 | 페이크 `Clock` / `TimeProvider`를 주입하라. 프로덕션에서 `System.currentTimeMillis()`를 절대 직접 읽지 마라 |
| 백그라운드 작업 | `SynchronousExecutor`와 함께 `WorkManagerTestInitHelper.initializeTestWorkManager(context, config)` |
| 파일 시스템 | `@BeforeEach`에서 생성하고 `@AfterEach`에서 삭제하는 임시 디렉터리 |

통합 테스트에서 *리포지토리*를 페이크로 만들고 있다면, 그 테스트는 사실 단위 테스트다 — 옮겨라.

---

## 통합의 테스트 케이스를 열거하는 방법

단위 테스트와 같은 규율을, 협력 관점으로 적용한다:

> **"이 협력은 어떻게 깨질 수 있는가?"**

기본 체크리스트:

- 잘못된 형식의 네트워크 응답(필드 누락, 잘못된 타입, 불완전한 JSON).
- HTTP 오류 상태(4xx, 5xx)와 캐시가 어떻게 반응하는지.
- 네트워크 타임아웃 / `IOException`.
- 같은 DAO에 대한 동시 쓰기 + 읽기.
- 부분적인 DB 쓰기(예: 부모 삽입은 성공하고 자식 삽입은 실패 — 롤백이 동작하는가?).
- 일시적 실패 → 재시도 성공(프로덕션 코드가 재시도하는 경우).
- 캐시와 단일 진실 공급원(source of truth)의 불일치: 오래된 로컬 행과 새로운 원격 행 중 무엇이 이기는가?
- 페이크 `Clock`을 사용한 시간 기반 동작(토큰 만료, 디바운스 구간).
- 테스트가 DAO/Database 수준에 있다면 스키마 마이그레이션 경로.
- DTO의 알 수 없는 enum / 알 수 없는 판별자(discriminator).

계약을 바꾸지 않고는 더 이상 협력 실패 모드를 떠올릴 수 없을 때 멈춰라.

---

## 리포지토리 + 인메모리 Room

```kotlin
@RunWith(AndroidJUnit4::class)
class NoteRepositoryRoomTest {

    private lateinit var db: NoteDatabase
    private lateinit var repository: OfflineFirstNoteRepository

    @Before
    fun setUp() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        db = Room.inMemoryDatabaseBuilder(context, NoteDatabase::class.java)
            .allowMainThreadQueries()
            .build()
        repository = OfflineFirstNoteRepository(
            localDataSource = RoomNoteDataSource(db.noteDao()),
            remoteDataSource = FakeRemoteDataSource(),
            applicationScope = TestScope(UnconfinedTestDispatcher())
        )
    }

    @After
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

teardown에서 항상 `db.close()`하라. 인메모리라고 해서 누수가 없다는 뜻은 아니다.

---

## 리포지토리 + Ktor MockEngine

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

`MockEngine`을 사용하면 람다 안에서 요청(URL, 메서드, 헤더, 본문)을 단언할 수 있다. 그것을 활용하라 — 공짜 커버리지다.

---

## 다중 레이어 통합

전체 데이터 레이어를 연결하여 오프라인 우선 동작을 엔드투엔드로 테스트하라:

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

실제 `RemoteDataSource` + 실제 `LocalDataSource` + 실제 `Repository`. `MockEngine`과 인메모리 Room만 대역이다.

---

## 계측 vs JVM

대부분의 통합 테스트는 `androidTest/` 아래에 있다 — Room과 Android 런타임이 그것을 요구한다. 순수 JVM 통합은 두 가지 경우에 허용된다:

- 유일한 경계가 HTTP인 순수 KMP 모듈(`MockEngine` 사용, Room 없음).
- Android에 닿지 않고 `Clock`만이 경계인 클래스.

Room에 닿는 모든 것 → 계측.

---

## Robolectric 사용 안 함

이 프로젝트에서는 Robolectric을 사용하지 마라. 그것에 손이 간다면, 그 테스트는 다음 중 하나다:

- 단위 테스트(`android-unit-testing`으로 옮기고 Android 의존성을 페이크로 교체하라), 또는
- 실제 디바이스/에뮬레이터에서 계측으로 실행해야 하는 통합 테스트.

Robolectric은 오해를 불러일으킬 정도로만 프레임워크를 시뮬레이션한다 — 실패가 디바이스에서 재현되지 않고, 통과한 테스트가 실제 디바이스의 버그를 가릴 수 있다.

---

## 여기서 뮤테이션 테스트는 선택 사항이다

`kotlin-mutation-testing`은 통합 테스트에서도 동작하지만, 테스트당 비용이 높다(Room이 부팅되고, MockEngine이 구동된다). 단위 테스트 스킬처럼 자동으로 적용하지 마라.

다음 경우에 사용하라:

- 통합 스위트가 가치가 높은 흐름(인증, 결제, 동기화 정확성)을 다룬다.
- 특정 테스트가 계약을 실행하지 않고도 통과하고 있다고 의심된다.

기본 단계가 아니라 필요할 때 실행하라.

---

## 안티패턴

| 안티패턴 | 대신 해야 할 일 |
|---|---|
| 영어 테스트 메서드명 | [한국어로 작성하라](#테스트-이름--반드시-한국어로). |
| 실제 서버에 접속하는 실제 네트워크 | 항상 `MockEngine` / `MockWebServer`로 교체하라. |
| `close()` 없이 여러 테스트에서 같은 인메모리 DB를 재사용 | `@Before` / `@After`에서 테스트마다 빌드하고 닫아라. |
| 프로덕션 코드가 병렬화하는데 `MockEngine` 요청 순서를 단언 | 순서가 아니라 요청의 *집합*을 단언하라. |
| 프로덕션 코드가 `Dispatchers.IO`를 직접 사용하도록 둠 | 디스패처를 주입하고 테스트에서는 `UnconfinedTestDispatcher`를 사용하라. |
| 통합 테스트에서 리포지토리를 페이크로 만듦 | 그것은 단위 테스트다 — 옮겨라. |
| 프로덕션에서 `System.currentTimeMillis()`를 읽음 | `Clock`을 주입하고, 테스트에서는 페이크를 사용하라. |
| "속도를 높이려고" Robolectric에 손을 댐 | 단위(페이크 사용)로 옮기거나 계측으로 실행하라. |
