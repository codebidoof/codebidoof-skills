---
name: kotlin-flows
description: |
  Android/KMP를 위한 Kotlin Flow — Flow 타입(StateFlow, SharedFlow, callbackFlow, Channel), stateIn/shareIn, 연산자, flowOn, 백프레셔, 생명주기 인식 수집, offline-first 패턴. Flow, 리액티브 체인, flow 연산자를 작성하거나 리뷰할 때, 또는 콜백을 flow로 변환할 때마다 이 스킬을 사용하라. "Flow", "StateFlow", "SharedFlow", "MutableStateFlow", "MutableSharedFlow", "Channel", "callbackFlow", "stateIn", "shareIn", "flowOn", "collectLatest", "flatMapLatest", "flatMapConcat", "combine", "zip", "merge", "debounce", "distinctUntilChanged", "conflate", "buffer", "백프레셔", "receiveAsFlow", "awaitClose", "리액티브", "오프라인 우선 Flow", "onStart", "onCompletion", "collectAsStateWithLifecycle", "repeatOnLifecycle" 같은 문구에 트리거하라.
---

# Kotlin Flows (Android / KMP)

> 취소 안전성, 병렬 실행, 동기화, 스코프, 블로킹 코드 패턴에 대해서는 **kotlin-coroutines**를 참고하라.

## Flow 타입 선택

| 필요 | Flow 타입 |
|---|---|
| 항상 값을 보유 (UI 상태) | `MutableStateFlow` / `StateFlow` |
| 다중 구독자 이벤트 (Bluetooth, WebSocket) | `MutableSharedFlow` / `SharedFlow` |
| 시스템 콜백 변환 (센서, 위치, BLE) | `callbackFlow` — 반드시 `awaitClose` 포함 |
| 단일 구독자 일회성 이벤트 (내비게이션, 스낵바) | `Channel` + `receiveAsFlow()` |
| 라이브러리의 리액티브 스트림 (Room, DataStore) | 라이브러리의 내장 `Flow`를 직접 반환 |
| 진정으로 리액티브한 커스텀 스트림 | `flow { }` 빌더 — 더 나은 선택지가 없을 때**만** |

### 보유 상태를 위한 StateFlow

```kotlin
private val _state = MutableStateFlow(ProfileState())
val state = _state.asStateFlow()

// Always update with .update { } — never replace the flow
_state.update { it.copy(isLoading = true) }
```

### 다중 구독자 이벤트를 위한 SharedFlow

```kotlin
private val _bluetoothMessages = MutableSharedFlow<BluetoothMessage>(
    replay = 0,
    extraBufferCapacity = 64,
    onBufferOverflow = BufferOverflow.DROP_OLDEST
)
val bluetoothMessages = _bluetoothMessages.asSharedFlow()
```

- `replay = 0` — 새 구독자는 이전 이벤트를 받지 않는다
- `extraBufferCapacity` — 수집자가 느릴 때 방출을 버퍼링한다
- `onBufferOverflow` — 버퍼가 가득 찼을 때 할 일

### 콜백 변환을 위한 callbackFlow

```kotlin
fun observeLocationUpdates(
    locationClient: FusedLocationProviderClient,
    request: LocationRequest
): Flow<Location> = callbackFlow {
    val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            result.lastLocation?.let { trySend(it) }
        }
    }
    locationClient.requestLocationUpdates(request, callback, Looper.getMainLooper())

    awaitClose {                              // ← MANDATORY
        locationClient.removeLocationUpdates(callback)
    }
}
```

**모든 `callbackFlow`에서 `awaitClose`는 필수다.** 그것이 없으면 flow는 즉시 완료된다.

### 단일 구독자 이벤트를 위한 Channel

```kotlin
private val _events = Channel<ProfileEvent>()
val events = _events.receiveAsFlow()
```

### 안티패턴: flow 빌더 안의 일회성 fetch

```kotlin
// WRONG — this is just a suspend function pretending to be a flow
fun getNotes(): Flow<List<Note>> = flow {
    val notes = repository.fetchNotes()
    emit(notes)
}

// CORRECT — just make it a suspend function
suspend fun getNotes(): List<Note> = repository.fetchNotes()
```

### Offline-first 패턴

Room의 리액티브 `Flow`를 단일 진실 공급원으로 반환하라. 업데이트는 다른 곳에서 `insert()`로 트리거하라 — fetch-and-insert를 `flow { }` 빌더로 절대 감싸지 마라:

```kotlin
// Repository
fun observeNotes(): Flow<List<Note>> = noteDao.observeAll()  // Room's reactive Flow

suspend fun refreshNotes() {
    val remote = api.fetchNotes()
    noteDao.upsertAll(remote.map { it.toEntity() })
    // Room's Flow automatically emits the new data
}
```

---

## stateIn과 shareIn

### ViewModel 레이어 — 항상 WhileSubscribed

```kotlin
val state: StateFlow<ProfileState> = combine(
    userRepository.observeUser(userId),
    settingsRepository.observeSettings()
) { user, settings ->
    ProfileState(user = user.toUi(), settings = settings.toUi())
}
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000L),
        initialValue = ProfileState()
    )
```

`WhileSubscribed(5_000L)`은 마지막 구독자가 사라진 지 5초 후에 업스트림 flow를 중지한다. 이렇게 하면 구성 변경(화면 회전)을 flow 재시작 없이 견디면서도, 화면이 정말로 사라졌을 때는 정리된다.

### ViewModel 밖 — Lazily를 선호하라

```kotlin
class BluetoothRepository(
    private val applicationScope: CoroutineScope,
    private val bluetoothAdapter: BluetoothAdapter
) {
    val connectionState: StateFlow<ConnectionState> = observeConnectionState()
        .stateIn(
            scope = applicationScope,
            started = SharingStarted.Lazily,      // starts on first collector, stays hot
            initialValue = ConnectionState.Disconnected
        )
}
```

ViewModel 밖에서는 `Lazily`를 사용하라 — 첫 수집 시 시작하고, 스코프의 수명 동안 hot 상태로 유지된다. 수집자와 무관하게 flow가 즉시 시작**되어야만** 하는 경우(드물다)에만 `Eagerly`를 사용하라.

### 단일 구독자? shareIn을 사용하지 마라

구독자가 하나뿐일 것을 안다면, `shareIn` 대신 `Channel` + `receiveAsFlow()`를 사용하라:

```kotlin
// WRONG — shareIn with a single subscriber wastes resources
val events = eventFlow.shareIn(scope, SharingStarted.Lazily)

// CORRECT — Channel for single subscriber
private val _events = Channel<Event>()
val events = _events.receiveAsFlow()
```

### SharedFlow 설정

```kotlin
val messages: SharedFlow<Message> = messageFlow.shareIn(
    scope = applicationScope,
    started = SharingStarted.Lazily,
    replay = 1                                   // new subscribers get the last emission
)
```

- `replay = 0` — replay 없음, 이후의 방출만 (기본값)
- `replay = 1` — 새 구독자가 가장 최근 값을 즉시 받는다
- `replay > 0`이 너의 사용 사례에 맞는지 신중히 생각하라

---

## Flow 연산자

| 필요 | 연산자 |
|---|---|
| N개 flow의 최신 값 결합 | `combine` |
| 두 flow의 방출을 1:1로 짝짓기 | `zip` |
| 모든 방출을 하나의 스트림으로 병합 | `merge` |
| 각 방출마다 새 flow로 전환 (검색) | `flatMapLatest` |
| 각 방출의 flow를 순차적으로 처리 | `flatMapConcat` |
| 빠른 방출 디바운스 (타이핑) | `debounce` |
| 연속된 중복 방출 건너뛰기 | `distinctUntilChanged` |

### 검색 파이프라인 예시

```kotlin
val searchResults: StateFlow<List<Result>> = searchQuery
    .debounce(300L)                               // wait for typing to pause
    .distinctUntilChanged()                        // skip if query didn't change
    .flatMapLatest { query ->                      // cancel previous search on new query
        if (query.isBlank()) flowOf(emptyList())
        else searchRepository.search(query)
    }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000L),
        initialValue = emptyList()
    )
```

### combine — 여러 flow의 최신 값 병합

```kotlin
val dashboardState: StateFlow<DashboardState> = combine(
    userRepository.observeUser(),
    notificationRepository.observeUnreadCount(),
    settingsRepository.observeTheme()
) { user, unreadCount, theme ->
    DashboardState(user = user, unreadCount = unreadCount, theme = theme)
}
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000L), DashboardState())
```

### onStart / onCompletion — 부수 효과용

```kotlin
repository.observeNotes()
    .onStart { _state.update { it.copy(isLoading = true) } }
    .onCompletion { _state.update { it.copy(isLoading = false) } }
    .collect { notes -> _state.update { it.copy(notes = notes) } }
```

---

## flowOn 배치

**`flowOn`은 업스트림 연산자에만 영향을 준다.** 디스패처 변경이 필요한 연산자 바로 뒤에 배치하라.

```kotlin
// CORRECT — map runs on IO, collect runs on the caller's dispatcher
flow { emit(readFromDisk()) }
    .map { parse(it) }
    .flowOn(Dispatchers.IO)       // ← affects flow{} and map{} above
    .collect { updateUi(it) }     // runs on caller's dispatcher (Main)

// WRONG — flowOn at the end does NOT affect collect
flow { emit(readFromDisk()) }
    .collect { updateUi(it) }
    .flowOn(Dispatchers.IO)       // ← does nothing useful here
```

---

## 백프레셔

| 전략 | 사용 사례 | 동작 |
|---|---|---|
| `collectLatest` | 검색 / UI 업데이트 | 새 값이 도착하면 이전 수집을 취소 |
| `conflate` | 센서 데이터, 잦은 업데이트 | 중간 값을 버리고 최신 값을 유지 |
| `buffer()` | 생산자-소비자 파이프라인 | 방출 속도와 수집 속도를 분리 |

```kotlin
// Search — cancel stale processing
searchResults.collectLatest { results ->
    // If a new emission arrives while this is running, this block is cancelled
    renderResults(results)
}

// Sensor — only care about latest reading
sensorFlow
    .conflate()
    .collect { reading -> updateDisplay(reading) }

// Producer-consumer — don't slow down the producer
dataStream
    .buffer(capacity = 64)
    .collect { item -> slowProcess(item) }
```

---

## 생명주기 인식 수집

### Activity / Fragment — repeatOnLifecycle

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { state ->
            // Only collects when lifecycle is at least STARTED.
            // Automatically cancels collection in onStop, restarts in onStart.
            updateUi(state)
        }
    }
}
```

### Compose — collectAsStateWithLifecycle

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel = koinViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    // Automatically lifecycle-aware — stops collecting when the composable leaves composition
    ProfileContent(state = state)
}
```

---

## 테스트

Turbine(`.test { awaitItem() }`), `runTest`, `UnconfinedTestDispatcher`를 포함한 전체 Flow 테스트 패턴은 **android-testing** 스킬을 참고하라.

---

## 흔한 실수

| 실수 | 해결 |
|---|---|
| `flow { emit(oneShot()) }` | 그냥 `suspend fun`을 사용 |
| `callbackFlow`에서 `awaitClose` 누락 | 항상 `awaitClose { cleanup() }`를 추가 |
| 체인 끝의 `flowOn` | 영향을 줘야 하는 연산자의 업스트림으로 이동 |
| 단일 구독자에 `shareIn` | `Channel` + `receiveAsFlow()` |
| ViewModel에서 `stateIn(SharingStarted.Eagerly)` | `WhileSubscribed(5_000L)` |
| 잘못된 생명주기에서 flow 수집 | `repeatOnLifecycle` 또는 `collectAsStateWithLifecycle` 사용 |

---

## 체크리스트: Flow 코드 작성

- [ ] Flow 타입이 사용 사례에 맞는다 (상태에는 StateFlow, 단일 구독자 이벤트에는 Channel, 콜백에는 callbackFlow)
- [ ] 모든 `callbackFlow`에 `awaitClose`가 있다
- [ ] ViewModel에서 `stateIn`은 `WhileSubscribed(5_000L)`을 사용한다
- [ ] ViewModel 밖의 `stateIn` / `shareIn`은 `Eagerly`에 대한 강한 이유가 없는 한 `Lazily`를 사용한다
- [ ] `flowOn`은 영향을 줘야 하는 연산자의 업스트림에 배치되어 있다
- [ ] 단일 구독자 flow는 `shareIn`이 아니라 `Channel` + `receiveAsFlow()`를 사용한다
- [ ] 일회성 `flow { emit(singleCall()) }`이 없다 — 대신 `suspend fun`을 사용한다
- [ ] 생산자가 소비자보다 빠를 때 백프레셔 전략이 선택되어 있다
- [ ] UI에서 생명주기 인식 수집을 사용한다 (`repeatOnLifecycle` 또는 `collectAsStateWithLifecycle`)
- [ ] SharedFlow의 `replay`와 `extraBufferCapacity`가 의도적으로 설정되어 있다
