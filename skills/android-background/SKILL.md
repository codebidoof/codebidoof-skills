---
name: android-background
description: |
  Android/KMP용 백그라운드 작업 패턴 - WorkManager(일회성, 주기적, expedited, 포그라운드 승격), 포그라운드 서비스, 작업 관찰, Koin WorkerFactory, SyncScheduler 추상화. 백그라운드 동기화를 구현하거나, 주기적 작업을 예약하거나, 포그라운드 서비스를 만들거나, 작업 진행 상황을 관찰하거나, Koin으로 WorkManager를 설정하거나, WorkManager와 포그라운드 서비스 중 하나를 결정할 때마다 이 스킬을 사용하라. "WorkManager", "백그라운드 작업", "동기화 워커", "주기적 동기화", "포그라운드 서비스", "동기화 예약", "SyncScheduler", "CoroutineWorker", "작업 관찰", "긴급 작업", "백그라운드 동기화" 같은 문구에 트리거된다.
---

# Android / KMP 백그라운드 작업

## 올바른 접근 방식 선택

선택이 맥락상 이미 명확하지 않을 때만 이 결정 트리를 참고하라.

| 질문 | 예 | 아니오 |
|---|---|---|
| 프로세스 종료 후에도 살아남아야 하는가? | 아래로 계속 | `viewModelScope`를 사용하라 — 이 스킬의 대상이 아니다 |
| 즉시, 그리고 지속적으로 실행되어야 하는가? | **Foreground Service** | **WorkManager** |
| 지연 가능한가 / 제약 조건을 기다릴 수 있는가? | **WorkManager** (일회성 또는 주기적) | **Foreground Service** |

**WorkManager** — 지연 가능한 영속적 작업: 데이터 동기화, 로그 업로드, 주기적 정리. 프로세스 종료 후에도 살아남으며, 배터리/네트워크 제약 조건을 준수한다.

**Foreground Service** — 사용자에게 보이는 장시간 실행 작업: 음악 재생, 내비게이션, 활성 위치 추적. 지속적인 알림이 필요하다.

---

## WorkManager 아키텍처

책임이 명확히 분리된 세 가지 구성 요소:

- **Worker** (`CoroutineWorker`) — 얇다(~15줄). 실제 작업을 수행하도록 **repository**를 호출하고, 결과를 `WorkerResult`로 매핑한다. 여기에는 비즈니스 로직이 없다.
- **SyncScheduler** (도메인 인터페이스 + 데이터 구현) — 예약만 담당한다. WorkManager 요청을 enqueue/cancel한다. 동기화 로직에 대해서는 아무것도 모른다.
- **Repository** — **android-data-layer** 패턴에 따라 실제 동기화/비즈니스 로직(원격에서 가져오기, Room에 쓰기 등)을 소유한다.

### 모듈 배치

| 구성 요소 | 모듈 |
|---|---|
| Worker | `feature:data` |
| SyncScheduler 인터페이스 | `feature:domain` |
| SyncScheduler 구현 | `feature:data` |
| Repository (동기화 로직) | `feature:data` (인터페이스는 `feature:domain`) |

---

## WorkerResult Typealias

도메인의 `Result<D, E>`와 WorkManager의 `ListenableWorker.Result` 간의 혼동을 피하라:

```kotlin
// core:data
typealias WorkerResult = androidx.work.ListenableWorker.Result
```

Worker 내부에서는 **항상** `WorkerResult`를 사용하라. `ListenableWorker.Result`를 직접 import하지 **마라**.

---

## Worker 패턴

Worker는 얇다 — repository에 위임하고, 결과를 매핑한다:

```kotlin
class NoteSyncWorker(
    context: Context,
    workerParams: WorkerParameters,
    private val noteRepository: NoteRepository,
) : CoroutineWorker(context, workerParams) {

    override suspend fun doWork(): WorkerResult {
        if (runAttemptCount >= 3) {
            return WorkerResult.failure()
        }
        noteRepository.syncNotes()
            .onError { error ->
                if (error == DataError.Network.UNAUTHORIZED) {
                    return WorkerResult.failure()
                }
                return WorkerResult.retry()
            }
            .onSuccess {
                return WorkerResult.success()
            }
        return WorkerResult.failure()
    }
}
```

핵심 규칙:
- `runAttemptCount`로 가드하라 — 적절한 횟수만큼 재시도한 후에는 실패 처리하라.
- 도메인 오류를 Worker별로 `WorkerResult`에 매핑하라. 각 Worker가 자체 재시도/실패 전략을 결정한다.
- 재시도할 수 없는 오류(예: UNAUTHORIZED)는 즉시 `failure()`를 반환한다.

---

## SyncScheduler 패턴

도메인 인터페이스 — 예약만 담당하며, 동기화 로직은 없다:

```kotlin
interface NoteSyncScheduler {
    fun scheduleSync()
    fun cancelSync()
}
```

데이터 구현 — 모든 WorkManager 세부 사항을 처리한다:

```kotlin
class WorkManagerNoteSyncScheduler(
    private val context: Context,
) : NoteSyncScheduler {

    override fun scheduleSync() {
        WorkManager.getInstance(context).enqueueUniquePeriodicWork(
            "sync_notes",
            ExistingPeriodicWorkPolicy.REPLACE,
            PeriodicWorkRequestBuilder<NoteSyncWorker>(30L, TimeUnit.MINUTES)
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 1000L, TimeUnit.MILLISECONDS)
                .setInitialDelay(30L, TimeUnit.MINUTES)
                .build()
        )
    }

    override fun cancelSync() {
        WorkManager.getInstance(context).cancelUniqueWork("sync_notes")
    }
}
```

---

## 일회성 작업

한 번만 실행되어야 하는 작업(예: 생성 후 파일 업로드)의 경우:

```kotlin
fun enqueueUpload(noteId: String) {
    val request = OneTimeWorkRequestBuilder<NoteUploadWorker>()
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .setInputData(workDataOf("NOTE_ID" to noteId))
        .build()

    WorkManager.getInstance(context)
        .enqueueUniqueWork("upload_$noteId", ExistingWorkPolicy.KEEP, request)
}
```

작업이 이미 대기 중일 때 다시 enqueue되는 것을 피하려면 `ExistingWorkPolicy.KEEP`을 사용하라.

---

## 작업 체이닝

순차 또는 병렬 작업을 체이닝한다:

```kotlin
WorkManager.getInstance(context)
    .beginWith(listOf(fetchNotesRequest, fetchTagsRequest))  // parallel
    .then(mergeAndCacheRequest)                               // sequential after both
    .enqueue()
```

---

## Expedited 작업과 포그라운드 승격

즉시 시작해야 하는 작업(예: 사용자가 시작한 업로드)의 경우:

```kotlin
val request = OneTimeWorkRequestBuilder<NoteUploadWorker>()
    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
    .build()
```

알림이 필요한 장시간 실행 expedited 작업(API 31+)의 경우, Worker에서 `getForegroundInfo()`를 override하라:

```kotlin
class NoteUploadWorker(
    context: Context,
    workerParams: WorkerParameters,
    private val noteRepository: NoteRepository,
) : CoroutineWorker(context, workerParams) {

    override suspend fun getForegroundInfo(): ForegroundInfo {
        return ForegroundInfo(
            NOTIFICATION_ID,
            createUploadNotification(),
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
        )
    }

    override suspend fun doWork(): WorkerResult {
        setForeground(getForegroundInfo())
        // ... do work
    }
}
```

---

## 작업 관찰

프레젠테이션 레이어를 위해 SyncScheduler 인터페이스를 통해 작업 상태를 노출하라:

```kotlin
// Domain interface
interface NoteSyncScheduler {
    fun scheduleSync()
    fun cancelSync()
    fun observeSyncStatus(): Flow<SyncStatus>
}

enum class SyncStatus { IDLE, SYNCING, SUCCEEDED, FAILED }
```

```kotlin
// Data implementation
override fun observeSyncStatus(): Flow<SyncStatus> {
    return WorkManager.getInstance(context)
        .getWorkInfosForUniqueWorkFlow("sync_notes")
        .map { workInfos ->
            val info = workInfos.firstOrNull()
            when (info?.state) {
                WorkInfo.State.RUNNING -> SyncStatus.SYNCING
                WorkInfo.State.SUCCEEDED -> SyncStatus.SUCCEEDED
                WorkInfo.State.FAILED -> SyncStatus.FAILED
                WorkInfo.State.ENQUEUED, WorkInfo.State.BLOCKED -> SyncStatus.IDLE
                else -> SyncStatus.IDLE
            }
        }
}
```

**android-compose-architecture** 패턴에 따라 ViewModel에서 `collectAsStateWithLifecycle()`로 수집하라.

---

## Koin을 이용한 DI

### 기본 WorkManager initializer 비활성화

`AndroidManifest.xml`에서:

```xml
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

### KoinWorkerFactory로 WorkManager 초기화

```kotlin
// :app Application class
class App : Application(), KoinComponent {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@App)
            workManagerFactory()
            modules(
                coreDataModule,
                notesDataModule,
                notesPresentationModule,
                // ...
            )
        }

        WorkManager.initialize(
            this,
            Configuration.Builder()
                .setWorkerFactory(get<WorkerFactory>())
                .build()
        )
    }
}
```

### Worker용 Koin 모듈

```kotlin
// feature:notes:data
val notesDataModule = module {
    singleOf(::WorkManagerNoteSyncScheduler) { bind<NoteSyncScheduler>() }
    worker { NoteSyncWorker(get(), get(), get()) }
}
```

Worker 정의에는 `worker { }`를 사용하라(`singleOf`나 `factoryOf`가 아니다) — Koin의 worker 스코프는 WorkManager의 라이프사이클과 일치한다.

---

## 포그라운드 서비스

작업이 즉시, 지속적으로, 사용자에게 보이는 상태로 실행되어야 하고 WorkManager에 적합하지 않을 때(예: 음악 재생, 활성 내비게이션, 지속적인 위치 추적) 독립형 포그라운드 서비스를 사용하라.

### 서비스 라이프사이클

```kotlin
class MusicPlaybackService : Service() {

    override fun onCreate() {
        super.onCreate()
        // Initialize resources (media player, location client, etc.)
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = createNotification()
        ServiceCompat.startForeground(
            this,
            NOTIFICATION_ID,
            notification,
            ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK
        )
        // Start work
        return START_STICKY
    }

    override fun onDestroy() {
        super.onDestroy()
        // Release resources
    }

    override fun onBind(intent: Intent?): IBinder? = null

    companion object {
        private const val NOTIFICATION_ID = 1
    }
}
```

### Manifest 선언

```xml
<service
    android:name=".MusicPlaybackService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="false" />
```

### 포그라운드 서비스 타입 (Android 14+)

모든 포그라운드 서비스는 타입을 선언해야 한다. 각 타입에는 특정 권한 요구 사항이 있다:

| 타입 | 사용 사례 | 주요 권한 |
|---|---|---|
| `camera` | 백그라운드 상태에서의 카메라 접근 | `FOREGROUND_SERVICE_CAMERA`, `CAMERA` |
| `connectedDevice` | 블루투스, USB, 컴패니언 기기 | `FOREGROUND_SERVICE_CONNECTED_DEVICE` |
| `dataSync` | 데이터 전송(동기화, 업로드, 다운로드) | `FOREGROUND_SERVICE_DATA_SYNC` |
| `health` | 피트니스/건강 추적 | `FOREGROUND_SERVICE_HEALTH` |
| `location` | 지속적인 위치 접근 | `FOREGROUND_SERVICE_LOCATION`, `ACCESS_FINE/COARSE_LOCATION` |
| `mediaPlayback` | 오디오/비디오 재생 | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` |
| `mediaProjection` | 화면 캡처/공유 | `FOREGROUND_SERVICE_MEDIA_PROJECTION` |
| `microphone` | 오디오 녹음 | `FOREGROUND_SERVICE_MICROPHONE`, `RECORD_AUDIO` |
| `phoneCall` | 진행 중인 통화 | `FOREGROUND_SERVICE_PHONE_CALL`, `MANAGE_OWN_CALLS` |
| `remoteMessaging` | 컴패니언/웨어러블 기기용 메시징 | `FOREGROUND_SERVICE_REMOTE_MESSAGING` |
| `shortService` | 빨리 끝나는 짧은 작업 | 추가 권한 없음(약 3분으로 제한) |
| `specialUse` | 다른 카테고리에 맞지 않음 | `FOREGROUND_SERVICE_SPECIAL_USE` + Play Store 사유 설명 |

**Android 15+ 제한 사항**: `dataSync` 포그라운드 서비스에는 6시간 시간 제한이 있다. 데이터 동기화에는 독립형 포그라운드 서비스 대신 포그라운드 승격을 사용하는 WorkManager를 선호하라.

### 포그라운드 서비스 vs. WorkManager 포그라운드 승격, 언제 무엇을 쓸 것인가

| 시나리오 | 접근 방식 |
|---|---|
| 사용자에게 보이는 지속적인 작업(음악, 내비게이션) | 독립형 포그라운드 서비스 |
| 사용자가 시작한 데이터 전송(업로드/다운로드) | WorkManager + `setExpedited()` + `setForeground()` |
| 백그라운드 주기적 동기화 | 제약 조건을 사용하는 WorkManager |
| 빠른 일회성 백그라운드 작업 | WorkManager 일회성 |

---

## 테스트

Worker는 얇다 — **android-testing** 패턴에 따라 페이크(fake)를 사용해 **repository** 로직을 직접 테스트하라. `TestListenableWorkerBuilder`는 필요 없다.

동기화를 트리거하는 ViewModel의 경우 페이크 `SyncScheduler`를 사용하라:

```kotlin
class FakeNoteSyncScheduler : NoteSyncScheduler {
    var scheduleSyncCalled = false
        private set
    var cancelSyncCalled = false
        private set

    override fun scheduleSync() { scheduleSyncCalled = true }
    override fun cancelSync() { cancelSyncCalled = true }
    override fun observeSyncStatus(): Flow<SyncStatus> = flowOf(SyncStatus.IDLE)
}
```

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| Worker | `<Feature>SyncWorker` | `NoteSyncWorker` |
| SyncScheduler 인터페이스 | `<Feature>SyncScheduler` | `NoteSyncScheduler` |
| SyncScheduler 구현 | `WorkManager<Feature>SyncScheduler` | `WorkManagerNoteSyncScheduler` |
| Koin 모듈 | `<feature>DataModule` (Worker는 여기에 둔다) | `notesDataModule` |
| 고유 작업 이름 | `snake_case` 문자열 | `"sync_notes"` |
| WorkerResult typealias | `core:data`의 `WorkerResult` | `typealias WorkerResult = ListenableWorker.Result` |
| 동기화 상태 enum | `SyncStatus` | `SyncStatus.SYNCING` |

---

## 체크리스트: 기능(feature)에 백그라운드 작업 추가하기

- [ ] `core:data`에 `WorkerResult` typealias를 정의한다(아직 없는 경우)
- [ ] `feature:domain`에 `<Feature>SyncScheduler` 인터페이스를 정의한다
- [ ] `feature:domain`의 repository 인터페이스에 동기화 메서드를 정의한다(예: `suspend fun syncNotes()`)
- [ ] `feature:data`의 repository에 동기화 로직을 구현한다 — **android-data-layer** 참고
- [ ] `feature:data`에 `CoroutineWorker`를 구현한다 — 얇게, repository를 호출하고 `WorkerResult`로 매핑한다
- [ ] `feature:data`에 `WorkManager<Feature>SyncScheduler`를 구현한다
- [ ] 기능의 Koin 데이터 모듈에 Worker와 SyncScheduler를 등록한다
- [ ] AndroidManifest에서 기본 WorkManager initializer를 비활성화한다
- [ ] `:app`에서 `KoinWorkerFactory`로 WorkManager를 초기화한다
- [ ] UI에 동기화 상태가 필요하면 작업 관찰을 추가한다
