---
name: android-module-structure
description: Android 및 Kotlin Multiplatform(KMP) 프로젝트의 모듈 레이아웃, 의존성 규칙, Gradle 컨벤션 플러그인. 새 Android/KMP 프로젝트를 설정하거나, 새 모듈을 어디에 둘지 결정하거나, "이거 어떻게 구조화해야 해"라고 묻거나, 새 feature 모듈을 만들거나, core 서브모듈을 추가하거나, Gradle 컨벤션 플러그인을 구성하거나, 버전 카탈로그를 다루거나, 프로젝트 수준 아키텍처에 관한 어떤 결정을 내릴 때마다 이 스킬을 사용하라. "프로젝트 설정해 줘", "모듈 추가해 줘", "feature 만들어 줘", "어떻게 구조화해야 해", "프로젝트 구조", "컨벤션 플러그인", "build-logic", "X는 어디에 둬야 해" 같은 문구에 트리거된다.
---
 
# Android / KMP 모듈 구조
 
## 핵심 철학
 
- **기능-레이어 모듈화**: 먼저 기능(feature)별로 나누고, 그다음 각 기능 안에서 레이어별로 나눈다.
- **클린 아키텍처 레이어**: `presentation` → `domain` ← `data`. 도메인은 가장 안쪽에 있으며 아무것에도 의존하지 않는다.
- **코드는 둘 이상의 기능에서 필요하지 않는 한 feature 모듈에 둔다** — 필요해지면 적절한 `core` 서브모듈로 옮긴다.
- 기능들은 **절대 서로 의존하지 않는다**. 기능 간 공유 데이터는 소유한 기능이 아니라 `core:domain`(도메인 모델) 또는 `core:presentation`(공유 Composable/UI 로직)에 속한다.
 
---
 
## 모듈 레이아웃
 
```
:app
:build-logic                    ← Gradle convention plugins
:core:domain                    ← Shared domain models, repository interfaces, error types, Result
:core:data                      ← Shared data logic, Ktor HttpClient factory, shared DB schemas/DAOs
:core:presentation              ← Shared UI utilities (ObserveAsEvents, UiText, etc.)
:core:design-system             ← Reusable Compose components, colors, theme, typography
:feature:<name>:domain          ← Feature-specific domain models, repo interfaces, error types
:feature:<name>:data            ← Repo implementations, DTOs, mappers, Room DAOs
:feature:<name>:presentation    ← ViewModel, screen composables, state, actions, events
```
 
상당한 복잡성(여러 클래스, 설정, 또는 사소하지 않은 API 표면)을 수반하는 독립적이고 자기 완결적인 관심사라면, `:core` 아래에 전용 모듈을 만들어라(예: `:core:location`, `:core:analytics`). 단일 클래스나 사소한 유틸리티를 위해 별도 모듈을 만들지 마라 — 그런 것은 대신 기존 `core` 모듈에 속한다.

공유 Room 데이터베이스는 전용 `:core:database` 모듈의 좋은 후보다. 이 모듈은 `@Database` 클래스, 모든 엔티티 정의, 모든 DAO, 마이그레이션을 포함한다. DB 접근이 필요한 feature 모듈은 `:core:database`에 직접 의존하고, 필요 없는 기능은 분리된 상태로 남는다.
 
---
 
## 의존성 규칙
 
| 레이어 | 의존할 수 있는 대상 |
|---|---|
| `presentation` | `domain` (자기 기능), `core:domain`, `core:presentation`, `core:design-system` |
| `data` | `domain` (자기 기능), `core:domain`, `core:data` |
| `domain` | `core:domain`만 — `data`나 `presentation`에는 절대 의존하지 않는다 |
| `:app` | 모든 것 (모든 모듈을 연결한다) |

**모든** 레이어와 모듈은 `core:domain`에 접근할 수 있다.
 
---
 
## 컨벤션 플러그인 (`:build-logic`)
 
사소하지 않은 모든 Gradle 설정에 대해 컨벤션 플러그인을 정의하라:
 
| 플러그인 | 목적 |
|---|---|
| `android-application` | 앱 모듈 설정 (applicationId, versionCode 등) |
| `android-library` | 기본 Android 라이브러리 설정 |
| `android-feature` | Android 라이브러리 + Compose + Koin + 공유 기능 의존성 묶음 |
| `domain-module` | 순수 Kotlin/KMP 모듈, Android 의존성 없음 |
| `compose` | Compose 컴파일러 + BOM |
| `koin` | Koin 의존성 블록 |
| `ktor` | Ktor 클라이언트 + 직렬화 |
| `room` | Room + KSP 설정 |
| `kotlinx-serialization` | KotlinX Serialization 플러그인 + 의존성 |
 
모든 의존성과 버전 관리에 **버전 카탈로그**(`libs.versions.toml`)를 사용하라. 빌드 파일에 버전을 하드코딩하지 마라.
 
---
 
## 주요 라이브러리
 
| 관심사 | 라이브러리 |
|---|---|
| DI | Koin |
| 네트워킹 | Ktor Client |
| 로컬 DB | Room |
| 환경설정 | DataStore |
| 내비게이션 | Compose Navigation (type-safe) |
| 직렬화 | KotlinX Serialization (Ktor + Nav 라우트) |
| 이미지 로딩 | Coil |
| 로깅 | Kermit |
| 비동기 | Coroutines + Flow |
| 백그라운드 작업 | WorkManager — **android-background** 스킬 참고 |
| 시크릿 | `local.properties` + `BuildConfig` (Android); `BuildKonfig` (KMP) |
| 테스트 | JUnit5, Turbine, AssertK, `kotlinx-coroutines-test` |
| UI 테스트 | `ComposeTestRule` |
 
---
 
## 체크리스트: 새 feature 모듈 추가
 
- [ ] `:feature:<name>:domain`, `:feature:<name>:data`, `:feature:<name>:presentation` 모듈을 만든다
- [ ] 각 모듈에 적절한 컨벤션 플러그인을 적용한다 (`domain-module`, `android-library`/`android-feature`)
- [ ] 기능 간 의존성이 생기지 않았는지 검증한다
- [ ] 로직이 2개 이상의 기능에서 공유된다면, 적절한 `core` 서브모듈로 추출한다