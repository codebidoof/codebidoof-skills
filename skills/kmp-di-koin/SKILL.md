---
name: kmp-di-koin
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 Koin 의존성 주입 설정 - 레이어별 모듈 정의, ViewModel 주입, :composeApp에서의 모듈 조립, Android/iOS용 플랫폼 모듈, composable에서의 koinViewModel(). Koin을 설정할 때, DI 모듈을 정의할 때, Repository나 ViewModel을 제공할 때, 의존성을 주입할 때, Android Application 클래스와 iOS 진입점에서 Koin을 시작할 때마다 이 스킬을 사용하라. "Koin 설정해 줘", "Koin 모듈 추가해 줘", "의존성 주입해 줘", "DI 모듈", "koinViewModel", "ViewModel 제공해 줘", "startKoin", "single/viewModel/factory" 같은 문구에서 트리거된다.
---

# KMP 의존성 주입 (Koin)

## 원칙

- feature 레이어마다 하나의 Koin 모듈 — 제공할 의존성이 있을 때만 만든다.
- 모듈은 `:composeApp`(공유 umbrella 모듈)에서 조립하며, feature 모듈 자체에서는 절대 조립하지 않는다.
- 모듈은 `commonMain`에 정의한다. 플랫폼별로만 존재하는 의존성(Ktor 엔진, Room 빌더, DataStore 경로, `Context`가 필요한 모든 것)은 `expect`/`actual` 플랫폼 모듈에 넣는다.
- Compose root composable에서는 항상 `koinViewModel()`로 ViewModel을 주입한다.

---

## 의존성

| 소스 세트 | 아티팩트 | 제공하는 것 |
|---|---|---|
| `commonMain` | `io.insert-koin:koin-core` | `module`, `singleOf`, `factoryOf`, `bind`, `startKoin` |
| `commonMain` (presentation) | `io.insert-koin:koin-compose` | `koinInject()` |
| `commonMain` (presentation) | `io.insert-koin:koin-compose-viewmodel` | `viewModelOf`, `koinViewModel()` |
| `androidMain` | `io.insert-koin:koin-android` | `androidContext()`, `androidLogger()` |

공통 코드의 import — `org.koin.androidx.*` 변형은 절대 사용하지 마라:

```kotlin
import org.koin.core.module.dsl.singleOf
import org.koin.core.module.dsl.factoryOf
import org.koin.core.module.dsl.bind
import org.koin.core.module.dsl.viewModelOf        // viewModelOf / viewModel { }
import org.koin.compose.viewmodel.koinViewModel    // koinViewModel()
```

---

## 모듈 정의

생성자 참조 오버로드(`singleOf`, `viewModelOf`, `factoryOf`)를 선호하라 — 더 간결하고 Koin이 파라미터를 자동으로 해결하게 해 준다. 생성자 주입만으로 충분하지 않을 때만 람다 오버로드(`single { ... }`, `viewModel { ... }`, `factory { ... }`)로 돌아가라. 예를 들어 팩토리 메서드를 호출해야 하거나, named/qualified 의존성을 전달해야 하거나, 생성 후 설정을 해야 할 때다.

### 데이터 레이어 모듈

```kotlin
// feature:notes:data
val notesDataModule = module {
    singleOf(::RoomNoteRepository) { bind<NoteRepository>() }
}
```

### 프레젠테이션 레이어 모듈

```kotlin
// feature:notes:presentation
val notesPresentationModule = module {
    viewModelOf(::NoteListViewModel)
    viewModelOf(::NoteDetailViewModel)
}
```

### Core 데이터 모듈 (예시)

```kotlin
// core:data — commonMain
val coreDataModule = module {
    includes(coreDataPlatformModule)

    // singleOf works when the class has a single injectable constructor
    singleOf(::SessionPreferences)

    // Lambda overload needed here — calling a factory method, not a constructor
    single { HttpClientFactory.create(get()) }
}
```

### 플랫폼 모듈 (`expect`/`actual`)

플랫폼마다 다르게 생성되는 모든 것은 공통 모듈이 포함하는 플랫폼 모듈이 제공한다:

```kotlin
// core:data — commonMain
expect val coreDataPlatformModule: Module

// core:data — androidMain
actual val coreDataPlatformModule = module {
    single<HttpClientEngine> { OkHttp.create() }
    single { createDataStore(androidContext()) }
}

// core:data — iosMain
actual val coreDataPlatformModule = module {
    single<HttpClientEngine> { Darwin.create() }
    single { createDataStore() }
}
```

모듈에 실제로 플랫폼별 의존성이 있을 때만 플랫폼 모듈을 만들어라.

---

## `:composeApp`에서의 조립

모든 모듈은 `:composeApp`의 `commonMain`에 있는 공유 `initKoin` 함수에 등록하라. 각 플랫폼은 시작 시 이를 정확히 한 번 호출한다:

```kotlin
// :composeApp — commonMain
fun initKoin(config: KoinAppDeclaration? = null) {
    startKoin {
        config?.invoke(this)
        modules(
            // core
            coreDataModule,
            // features
            notesDataModule,
            notesPresentationModule,
            authDataModule,
            authPresentationModule,
            // ...
        )
    }
}
```

### Android (`:androidApp`)

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        initKoin {
            androidContext(this@App)
        }
    }
}
```

### iOS (`iosApp/iOSApp.swift`)

SwiftUI `App` 구조체의 `init`에서 Koin을 시작하라. 그래야 어떤 뷰 컨트롤러도 존재하기 전, 앱 실행 시 한 번 실행된다:

```swift
import SwiftUI
import ComposeApp

@main
struct iOSApp: App {
    init() {
        InitKoinKt.doInitKoin(config: nil)
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

Kotlin/Native는 `InitKoin.kt`의 최상위 함수를 `InitKoinKt` 클래스에 내보내며, `init`으로 시작하는 이름 앞에 `do`를 붙이므로 `initKoin`은 `doInitKoin`이 된다. Swift는 Kotlin 기본 인자를 보지 못하므로 `config: nil`을 명시적으로 전달하라.

`iosMain`의 `MainViewController()`는 일반 `ComposeUIViewController { App() }`로 유지한다. 거기서 `configure`로 Koin을 시작하지 마라: 뷰 컨트롤러는 여러 번 생성될 수 있고, 두 번째 `startKoin`은 예외를 던진다. 플랫폼마다 정확히 한 곳에서 Koin을 시작하라.

---

## Composable에서 주입하기

Root composable에서는 항상 `koinViewModel()`을 사용하라:

```kotlin
@Composable
fun NoteListRoot(
    onNavigateToDetail: (String) -> Unit,
    viewModel: NoteListViewModel = koinViewModel()
) { ... }
```

ViewModel을 composable 트리 아래로 절대 전달하지 마라 — Root 수준에서만 주입하라.

`koinViewModel()`은 `org.koin.compose.viewmodel`에서 오며 두 플랫폼 모두에서 동작한다. `SavedStateHandle` 생성자 파라미터는 `viewModelOf`가 자동으로 해결한다.

---

## 스코프 규칙

| 스코프 | 선호하는 형태 | 대안 형태 | 사용 시점 |
|---|---|---|---|
| Singleton | `singleOf(::Impl) { bind<Interface>() }` | `single { ... }` | 앱 수명 동안 하나의 인스턴스(Repository, HttpClient, DB) |
| ViewModel | `viewModelOf(::MyViewModel)` | `viewModel { ... }` | 자신의 생명주기에 스코프된 ViewModel 인스턴스 |
| Factory | `factoryOf(::Impl)` | `factory { ... }` | 주입할 때마다 새 인스턴스(드묾 — singleton이나 ViewModel을 선호하라) |

기본적으로 `*Of` 생성자 참조 형태를 사용하라. 생성자 참조로 바인딩을 표현할 수 없을 때(팩토리 메서드, named qualifier, 수동 설정)만 람다 형태를 사용하라.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| Koin 모듈 | `<feature><Layer>Module` | `notesDataModule`, `notesPresentationModule` |

---

## Worker DI

WorkManager는 Android 전용이다. Worker 바인딩(`worker { }` 스코프, `KoinWorkerFactory`)은 `androidMain` 플랫폼 모듈에 넣으며, 절대 공통 모듈에 넣지 않는다. iOS 대응물(예: `BGTaskScheduler`)은 같은 공통 인터페이스 뒤에서 `iosMain` 플랫폼 모듈에 연결한다. Android 측은 **android-background** 스킬을 참고하라.

---

## 체크리스트: 새 feature에 DI 추가하기

- [ ] `feature:data`에 `val <feature>DataModule = module { ... }`을 정의한다
- [ ] `feature:presentation`에 `val <feature>PresentationModule = module { ... }`을 정의한다
- [ ] feature에 플랫폼별 의존성이 있다면 `expect`/`actual` 플랫폼 모듈을 추가한다 — actual은 `androidMain` **과** `iosMain`에 둔다
- [ ] `:composeApp`의 `initKoin { modules(...) }`에 모듈을 등록한다
- [ ] 모든 Root composable에서 `koinViewModel()`을 사용한다
