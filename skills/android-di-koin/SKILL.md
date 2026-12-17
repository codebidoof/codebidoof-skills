---
name: android-di-koin
description: |
  Android/KMP용 Koin 의존성 주입 설정 - 레이어별 모듈 정의, ViewModel 주입, :app에서의 모듈 조립, Composable에서의 koinViewModel(). Koin을 설정하거나, DI 모듈을 정의하거나, repository나 ViewModel을 제공하거나, 의존성을 주입하거나, Application 클래스에서 모듈을 연결할 때마다 이 스킬을 사용하라. "Koin 설정해 줘", "Koin 모듈 추가해 줘", "의존성 주입해 줘", "DI 모듈", "koinViewModel", "ViewModel 제공해 줘", "startKoin", "single/viewModel/factory" 같은 문구에 트리거된다.
---
 
# Android / KMP 의존성 주입 (Koin)
 
## 원칙
 
- feature 레이어마다 Koin 모듈 하나 — 제공할 의존성이 있을 때만 만든다.
- 모듈은 `:app`에서 조립하며, feature 모듈 자체에서는 **절대** 조립하지 않는다.
- Compose root Composable에서는 **항상** `koinViewModel()`을 통해 ViewModel을 주입하라.
 
---
 
## 모듈 정의

생성자 참조 오버로드(`singleOf`, `viewModelOf`, `factoryOf`)를 선호하라 — 더 간결하고 Koin이 파라미터를 자동으로 해석하게 해 준다. 생성자 주입만으로 충분하지 않을 때만 람다 오버로드(`single { ... }`, `viewModel { ... }`, `factory { ... }`)로 대체하라. 예를 들어 팩토리 메서드를 호출해야 하거나, named/qualified 의존성을 전달해야 하거나, 생성 후 설정을 해야 할 때다.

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
// core:data
val coreDataModule = module {
    // singleOf works when the class has a single injectable constructor
    singleOf(::SessionPreferences)

    // Lambda overload needed here — calling a factory method, not a constructor
    single { HttpClientFactory.create(get()) }
    single { createDataStore(get()) }
}
```
 
---
 
## `:app`에서의 조립
 
`Application` 클래스에서 모든 모듈을 등록하라:
 
```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@App)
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
}
```
 
---
 
## Composable에서 주입하기
 
Root Composable에서는 **항상** `koinViewModel()`을 사용하라:
 
```kotlin
@Composable
fun NoteListRoot(
    onNavigateToDetail: (String) -> Unit,
    viewModel: NoteListViewModel = koinViewModel()
) { ... }
```
 
ViewModel을 Composable 트리 아래로 **절대** 전달하지 마라 — Root 수준에서만 주입하라.
 
---
 
## 스코프 규칙

| 스코프 | 선호 형식 | 대체 형식 | 언제 사용하나 |
|---|---|---|---|
| Singleton | `singleOf(::Impl) { bind<Interface>() }` | `single { ... }` | 앱 수명 동안 인스턴스 하나(repository, HttpClient, DB) |
| ViewModel | `viewModelOf(::MyViewModel)` | `viewModel { ... }` | 라이프사이클에 스코프가 지정된 ViewModel 인스턴스 |
| Factory | `factoryOf(::Impl)` | `factory { ... }` | 주입할 때마다 새 인스턴스(드묾 — singleton이나 ViewModel을 선호하라) |

기본적으로 `*Of` 생성자 참조 형식을 사용하라. 생성자 참조로 바인딩을 표현할 수 없을 때(팩토리 메서드, named qualifier, 수동 설정)만 람다 형식을 사용하라.
 
---
 
## 명명 규칙
 
| 대상 | 규칙 | 예시 |
|---|---|---|
| Koin 모듈 | `<feature><Layer>Module` | `notesDataModule`, `notesPresentationModule` |
 
---
 
## Worker DI

WorkManager Worker 주입은 **android-background** 스킬을 참고하라 — `KoinWorkerFactory` 설정, 기본 initializer 비활성화, `worker { }` 스코프를 다룬다.

---

## 체크리스트: 새 기능(feature)에 DI 추가하기

- [ ] `feature:data`에 `val <feature>DataModule = module { ... }`을 정의한다
- [ ] `feature:presentation`에 `val <feature>PresentationModule = module { ... }`을 정의한다
- [ ] 두 모듈을 `:app`의 `startKoin { modules(...) }`에 등록한다
- [ ] 모든 Root Composable에서 `koinViewModel()`을 사용한다
 