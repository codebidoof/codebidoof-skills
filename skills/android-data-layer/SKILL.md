---
name: android-data-layer
description: |
  Android/KMP용 데이터 레이어 패턴 - data source, repository, DTO, mapper, Room entity, Ktor HttpClient, safe call 헬퍼, 토큰 저장소, offline-first. data source나 repository를 작성하거나 리뷰할 때, DTO나 Room entity를 만들 때, mapper를 작성할 때, Ktor HttpClient를 설정할 때, 네트워크 오류를 처리할 때, 토큰 갱신을 구현할 때마다 이 스킬을 사용하라. "Repository 만들어 줘", "DataSource 만들어 줘", "DAO 추가해 줘", "Ktor 클라이언트", "매퍼 작성해 줘", "DTO", "Room 엔티티", "네트워크 호출", "토큰 저장소", "오프라인 우선" 같은 문구에 트리거된다.
---
 
# Android / KMP 데이터 레이어
 
## 오류 처리

이 스킬은 **android-error-handling** 스킬에 정의된 `Result<T, E>`, `DataError`, 확장 헬퍼를 사용한다. 전체 `Result` 래퍼, `DataError` sealed interface, `map`/`onSuccess`/`onFailure`/`asEmptyResult` 확장은 해당 스킬을 참고하라.

---

## Data Source vs Repository

- **Data source** — 단일 데이터 소스(로컬 DB, 원격 API, 파일 시스템)에 접근한다. 데이터 레이어의 클래스 대부분은 data source다.
- **Repository** — 여러 data source를 결합한다(예: offline-first를 위한 원격 API + 로컬 DB). 클래스가 실제로 여러 소스를 조율할 때만 "repository"라는 용어를 사용하라.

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

- 순수 Kotlin — Android/프레임워크 import 없음.
- 포함하는 것: 도메인 모델, data source/repository **인터페이스**, 오류 타입.
- **ViewModel이 사용하는 모든 data source 또는 repository는 `domain`에 인터페이스가 있어야 한다** — `presentation`이 `data`에 절대 의존하지 않도록 강제하고, 테스트를 가능하게 한다.
 
---
 
## DTO와 도메인 모델
 
- **항상** 분리하라: DTO(데이터 레이어) ↔ 도메인 모델(도메인 레이어).
- 도메인 모델은 Room entity나 Ktor 요청/응답 본문에 절대 직접 들어가지 않는다.
- Mapper는 데이터 레이어에서 DTO 옆에 위치하는 단순한 확장 함수다:
 
```kotlin
fun NoteDto.toNote(): Note = Note(id = id, title = title, ...)
fun Note.toNoteDto(): NoteDto = NoteDto(id = id, title = title, ...)
fun NoteEntity.toNote(): Note = ...
fun Note.toNoteEntity(): NoteEntity = ...
```
 
---
 
## 구현

구현체는 그것을 고유하게 만드는 특성으로 이름을 지어라 — `Impl` 접미사는 **절대** 붙이지 마라.

### Data source (단일 소스)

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

`RoomNoteDataSource`, `KtorNoteDataSource`, `OfflineFirstNoteRepository` 같은 이름을 사용하라. 이름은 클래스가 무엇을 감싸는지 또는 어떻게 동작하는지 알려 줘야 한다.
 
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
 
`HttpClient`는 Koin을 통해 주입하라. KMP에서는 플랫폼 기본 엔진을 사용하라.
 
---
 
## Ktor — Safe Call 헬퍼 (`core:data`)

data source 호출부를 깔끔하고 일관되게 유지하려면 `safeCall` / `responseToResult` 헬퍼와 타입이 지정된 확장 함수(`HttpClient.get`, `HttpClient.post`, `HttpClient.delete`)를 사용하라. 이 헬퍼들의 전체 구현은 **android-error-handling** 스킬을 참고하라.

```kotlin
suspend fun getNotes(): Result<List<NoteDto>, DataError.Network> {
    return httpClient.get(route = "/notes")
}
```
 
---
 
## 토큰 저장소
 
토큰은 DataStore에 저장하라(`core:data` 또는 전용 `:core:auth` / `:feature:auth:data` 모듈에). Ktor `Auth` 플러그인이 토큰을 읽고 쓰며 401 갱신을 자동으로 처리한다.
 
---
 
## Room 마이그레이션
 
`@Database(autoMigrations = [AutoMigration(from = 1, to = 2)])`를 선호하라. 스키마 변경이 자동 마이그레이션으로 처리하기에 너무 복잡하면 수동 `Migration` 객체를 사용하라.
 
---
 
## Offline-First (해당되는 경우)
 
**Room을 단일 진실 공급원으로** 따르라: 네트워크에서 가져오기 → Room에 영속화 → DB `Flow`를 ViewModel에 노출. ViewModel은 네트워크 응답을 절대 직접 관찰하지 않는다.
 
이 패턴은 선택 사항이다 — 프로젝트에 오프라인 지원이 필요할 때 적용하라.
 
---
 
## 명명 규칙
 
| 대상 | 규칙 | 예시 |
|---|---|---|
| Data source 인터페이스 | `<Entity><Local/Remote>DataSource` | `NoteLocalDataSource`, `NoteRemoteDataSource` |
| Data source 구현 | 고유하게 만드는 특성을 설명 | `RoomNoteDataSource`, `KtorNoteDataSource` |
| Repository 인터페이스 | `<Entity>Repository` (여러 소스일 때만) | `NoteRepository` |
| Repository 구현 | 고유하게 만드는 특성을 설명 | `OfflineFirstNoteRepository` |
| DTO | `<Model>Dto` | `NoteDto` |
| Room entity | `<Model>Entity` | `NoteEntity` |
| Mapper | 소스 타입에 대한 확장 함수 | `fun NoteDto.toNote()` |
 
---
 
## 체크리스트: 새 Data Source 또는 Repository 추가하기

- [ ] `feature:domain`에 도메인 모델을 정의한다
- [ ] `feature:domain`에 data source 또는 repository 인터페이스를 정의한다
- [ ] `feature:domain`에 기능별 오류 타입을 정의한다(`Error` 구현) — **android-error-handling** 스킬 참고
- [ ] `feature:data`에 DTO와 Room entity를 정의한다
- [ ] `feature:data`에 mapper를 확장 함수로 작성한다
- [ ] `feature:data`에 data source(단일 소스) 또는 repository(여러 소스)를 구현하고, 고유하게 만드는 특성으로 이름을 짓는다
 