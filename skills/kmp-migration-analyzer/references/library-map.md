# 라이브러리 & API 맵

Android 코드베이스에서 발견한 것을 분류하기 위한 단일 기준이다. 모든 의존성,
import, SDK 참조는 세 가지 카테고리 중 정확히 하나에 속한다:

1. **직접 마이그레이션** — KMP 대응 대체재가 있다. **Phase A**에서(아직
   Android인 동안) 수행하여, 구조적인 이동이 일어나기 전에 동작을 검증할 수 있게 하라.
2. **Android에 유지 + expect/actual로 iOS 추가** — 공통 대체재가 없다; Android 코드는 남고,
   iOS `actual`을 추가해야 한다.
3. **항상 사용자에게 확인** — 모호하다; 추측하지 마라. `clarify-cases.md`를 참고하라.

각 직접 마이그레이션 대상에 대해 아래의 **정확한 정식 대상 좌표**를 보고하라 — 이것들은
일반적인 추측이 아니라 사용자의 실제 버전 카탈로그 `module = "group:artifact"` 항목이다. 그런 다음
Maven Central에서 최신 **KMP 호환** 버전을 확인하라(맨 아래의 "Maven Central에서 버전 조회" 참고).

---

## 목차
- [카테고리 1 — 직접 마이그레이션 (Phase A)](#카테고리-1--직접-마이그레이션-phase-a)
- [카테고리 2 — Android에 유지 + expect/actual](#카테고리-2--android에-유지--expectactual로-ios-추가)
- [카테고리 3 — 항상 확인](#카테고리-3--항상-확인)
- [탐지 신호 (각각을 찾는 방법)](#탐지-신호-각각을-찾는-방법)
- [Maven Central에서 버전 조회](#maven-central에서-버전-조회)

---

## 카테고리 1 — 직접 마이그레이션 (Phase A)

| 탐지됨 (Android) | 조치 / 대상 | 정식 대상 좌표 |
|---|---|---|
| **Retrofit** (+ HTTP 레이어로서의 OkHttp) | → Ktor client | `io.ktor:ktor-client-core`, `io.ktor:ktor-client-okhttp` (Android 엔진), `io.ktor:ktor-client-darwin` (iOS 엔진), `io.ktor:ktor-client-content-negotiation`, `io.ktor:ktor-client-logging`, `io.ktor:ktor-client-auth`, `io.ktor:ktor-serialization-kotlinx-json` |
| **SharedPreferences** / `PreferenceManager` | → DataStore (Preferences) | `androidx.datastore:datastore-preferences-core` |
| **Moshi / Gson** (JSON 직렬화/역직렬화) | → kotlinx.serialization | `org.jetbrains.kotlinx:kotlinx-serialization-json` |
| **RxJava / RxAndroid / RxKotlin** (Java 비동기/리액티브) | → Kotlin coroutines + Flow | `org.jetbrains.kotlinx:kotlinx-coroutines-core` (Desktop 타깃이 있는 경우에만 `:kotlinx-coroutines-swing` 추가) |
| **Glide / Picasso / Fresco / Coil(2)** (이미지 로딩) | → Coil 3 | `io.coil-kt.coil3:coil-compose`, `io.coil-kt.coil3:coil-network-ktor3` |
| **Dagger / Dagger Hilt** (DI) | → Koin | `io.insert-koin:koin-core`, `io.insert-koin:koin-android`, `io.insert-koin:koin-compose`, `io.insert-koin:koin-compose-viewmodel`, `io.insert-koin:koin-androidx-compose`, `io.insert-koin:koin-androidx-navigation` |
| **`java.time.*`** (Java DateTime API) | → kotlinx-datetime | `org.jetbrains.kotlinx:kotlinx-datetime` |
| **`android.util.Log` / Timber** (로깅) | → Kermit | `co.touchlab:kermit` |
| **JUnit 4 / JUnit 5** (테스트 러너) | → kotlin.test | `kotlin-test` |
| **Mockito / Mockito-Kotlin / PowerMock** (Java 목킹) | → MockK | `mockk` |
| turbine 스타일 수집이 필요한 **Flow/StateFlow 테스트** | → Turbine | `turbine` |
| **Java assertion** (JUnit assert / Truth / Hamcrest / AssertJ) | → AssertK | `assertk` |
| **Room** (Android 전용 설정) | → KMP Room | `androidx.room:room-runtime`, `androidx.room:room-compiler` (KSP 사용), `androidx.sqlite:sqlite-bundled` |
| **Views / Fragments** (XML UI, Compose 없음) | → **먼저** Jetpack Compose, 그다음 Compose MP | (프로젝트에 이미 있는 Compose BOM / `androidx.compose` 아티팩트) |
| **Compose UI 테스트 / Espresso** (계측 및 E2E) | → 공유 Compose UI 테스트 | (Compose `ui-test` 아티팩트) |
| **`buildConfigField` 항목** | → BuildKonfig + convention plugin | `buildkonfig-gradle-plugin` |
| **WindowSizeClass** / 적응형 레이아웃 | → CMP adaptive | `org.jetbrains.compose.material3.adaptive:adaptive`, `:adaptive-layout`, `:adaptive-navigation` |
| **Jetpack Navigation / Navigation-Compose** | → CMP navigation | `org.jetbrains.androidx.navigation:navigation-compose`, `org.jetbrains.compose.ui:ui-backhandler` |
| **런타임 권한 요청** (`ActivityCompat.requestPermissions`, Accompanist permissions) | → Moko permissions | `dev.icerock.moko:permissions`, `:permissions-compose`, `:permissions-notifications` |
| **Groovy Gradle** (`build.gradle`, `settings.gradle`) | → Gradle Kotlin DSL (`.kts`) — **다른 어떤 Phase-A 작업보다 먼저 하라** | 해당 없음 (DSL 변환) |

보고서에 중요한 참고 사항:
- **Ktor 엔진은 플랫폼별이다**: Android는 `okhttp`, iOS는 `darwin`. 독자가 플랫폼별로 엔진을
  설정하도록 이를 언급하라(소스가 아니라 DI에서의 expect/actual 스타일 분리).
- **Coil 3** 네트워킹은 Ktor(`coil-network-ktor3`)를 거친다 — 버전 정렬을 언급하라.
- **Views → Compose는 그 자체로 Phase-A 하위 프로젝트다.** 모듈이 Views와 Compose를 섞어 쓴다면
  View 부분만 변환하면 된다; 화면이 순수 Views라면 화면 전체를 변환한다. 이것은 Phase-A 작업 중
  가장 큰 단일 작업일 수 있다 — 명시적으로 짚어내고 자체 배치(들)를 형성하게 하라.
- **Room**은 이미 KMP를 지원하므로, 이것은 라이브러리 교체가 아니라 *설정* 마이그레이션(KSP + `sqlite-bundled`)이다.
  DAO/엔티티/쿼리는 그대로 유지된다.

## 카테고리 2 — Android에 유지 + expect/actual로 iOS 추가

이것들은 공통 코드 대체재가 **없다**. Android 구현은 **그대로 유지되며**, 보고서에는
iOS `actual`을 작성해야 한다고 적는다(동작 동등성은 기계적인 교체가 아니라 사용자의 책임이다).

| 탐지됨 (Android) | 보고할 내용 |
|---|---|
| KMP 대응물이 없는 일반적인 Android 전용 SDK (예: 벤더 SDK, `WindowManager`, 플랫폼 전용 API) | Android 구현을 유지; 공통에서 `expect` 선언으로 노출하고 iOS `actual`을 추가. |
| **알림** (`NotificationManager`, `NotificationCompat`, WorkManager 기반 알림) | 알려진 대응물: **KMPNotifier** (`dev.icerock`). 이를 크로스 플랫폼 대상으로 보고하라. |
| **Android Splash Screen API** (`androidx.core:core-splashscreen`, `installSplashScreen()`) | Android `MainActivity` 스플래시 코드를 그대로 유지; iOS 실행 화면을 위해 **iOS storyboard를 추가**. 공통 코드 변경 없음. |
| **KMP가 이미 지원하는 Jetpack 의존성** (Compose, Lifecycle, ViewModel, Navigation-Compose, DataStore, Room 등) | **그대로 유지 — 조치 없음.** 이것들은 이미 멀티플랫폼이다. 블로커로 표시하지 마라. |

> KMPNotifier 좌표: 사용자가 이 라이브러리를 좌표가 아니라 의도("KMPNotifier")로 지칭했으므로,
> 하드코딩하지 말고 분석 중에 Maven Central에서 정확한 `group:artifact`를 확인하라.

## 카테고리 3 — 항상 확인

이것들은 추측하지 마라. 사실을 수집한 다음 `clarify-cases.md`에 따라 처리하라(블로킹인 것 → 일괄
`AskUserQuestion`; 나머지 → "Decisions to Resolve"):

- **NDK** (`jni/`, `cpp/`, `externalNativeBuild`, `.so` 파일, `System.loadLibrary`) → 네이티브 코드를
  어떻게 마이그레이션해야 하는가? 기본값 없음.
- 버전 카탈로그의 **alpha 버전** → 그 alpha의 기능이 KMP에서 지원되는지 조사하라.
  완전히 지원되지 않는다면, 순서를 확정하기 전에 드러내라.
- **KMP 공통에서 사용 가능하지만 명확한/직접적인 대응물이 없는 라이브러리** → 전략을 확인하라.
- **iOS 동작이 다르거나 자명하지 않은 시스템 API** (AlarmManager 스케줄링, 센서,
  GPS/위치, 생체 인증, 백그라운드 실행) → 보통 expect/actual이지만, 안전하게 계획하기 전에
  iOS 메커니즘을 탐색해야 한다.

---

## 탐지 신호 (각각을 찾는 방법)

**의존성**(버전 카탈로그 + `build.gradle(.kts)`)과 소스의 **import/사용처**를 모두 검색하라 —
라이브러리는 전이적으로 존재하거나 직접적인 카탈로그 항목 없이 사용될 수 있다.

| 대상 | 의존성 신호 | 소스 신호 (import / 심볼) |
|---|---|---|
| Retrofit | `com.squareup.retrofit2` | `retrofit2.`, `@GET`, `@POST`, `Retrofit.Builder` |
| OkHttp (HTTP로서) | `com.squareup.okhttp3` | `okhttp3.`, `OkHttpClient` |
| Moshi / Gson | `com.squareup.moshi`, `com.google.code.gson` | `com.squareup.moshi.`, `com.google.gson.`, `@Json`, `Gson()` |
| RxJava | `io.reactivex.rxjava2/3`, `io.reactivex.rxjava2:rxandroid` | `io.reactivex.`, `Observable<`, `Single<`, `.subscribeOn(` |
| Glide / Picasso / Fresco | `com.github.bumptech.glide`, `com.squareup.picasso`, `com.facebook.fresco` | `Glide.with(`, `Picasso.get(` |
| Dagger / Hilt | `com.google.dagger`, `dagger.hilt` | `@Inject`, `@Module`, `@HiltAndroidApp`, `@AndroidEntryPoint` |
| Java DateTime | (JDK) | `java.time.` (`LocalDate`, `Instant`, `ZonedDateTime`, `Duration`) |
| 로깅 | (JDK / Timber) | `android.util.Log`, `timber.log.Timber` |
| SharedPreferences | (Android SDK) | `getSharedPreferences(`, `SharedPreferences`, `PreferenceManager` |
| JUnit | `junit:junit`, `org.junit.jupiter` | `org.junit.`, `@Test` (JUnit) |
| Mockito | `org.mockito`, `org.mockito.kotlin` | `org.mockito.`, `mock(`, `whenever(`, `@Mock` |
| Truth/Hamcrest/AssertJ | `com.google.truth`, `org.hamcrest`, `org.assertj` | 해당 패키지의 `assertThat(` |
| Views/Fragments | `androidx.fragment`, `androidx.appcompat`, `res/layout/`의 레이아웃 XML | `setContentView(`, `Fragment`, `findViewById`, `ViewBinding`, `DataBinding` |
| BuildConfig 필드 | `build.gradle(.kts)`의 `buildConfigField(` | 소스의 `BuildConfig.` 사용처 |
| WindowSizeClass | `androidx.compose.material3:material3-window-size-class` | `calculateWindowSizeClass(`, `WindowSizeClass` |
| 권한 | `com.google.accompanist:accompanist-permissions` | `requestPermissions(`, `ActivityResultContracts.RequestPermission` |
| 알림 | (Android SDK) | `NotificationManager`, `NotificationCompat`, `createNotificationChannel(` |
| Splash Screen | `androidx.core:core-splashscreen` | `installSplashScreen(`, `@style/Theme.App.Starting` |
| NDK | `externalNativeBuild`, `ndkVersion`, `jni/`, `cpp/`, `CMakeLists.txt` | `System.loadLibrary(`, `external fun` |
| Groovy Gradle | `build.gradle` / `settings.gradle`라는 이름의 파일 (`.kts` 없음) | Groovy 문법 (`apply plugin:`, DSL에 `()` 없음) |

## Maven Central에서 버전 조회

각 대상 좌표에 대해 최신 **KMP 호환** 버전을 확인하라(Android 버전이 그대로 적용된다고
가정하지 마라):

1. 아티팩트에 대해 Maven Central 검색 API를 조회하라. 예:
   `https://search.maven.org/solrsearch/select?q=g:"io.ktor"+AND+a:"ktor-client-core"&core=gav&rows=5&wt=json`
   (그룹 `g`와 아티팩트 `a`를 바꿔 넣어라). 최근 버전을 최신순으로 반환한다.
2. 사용자가 의도적으로 프리릴리스 라인에 있는 것이 아니라면 최신 **안정** 버전을 우선하라.
3. 의심스러울 때는 아티팩트가 실제로 KMP 타깃을 배포하는지 확인하라 — KMP 아티팩트는
   `*-kotlin-multiplatform` 또는 타깃별(`*-jvm`, `*-iosarm64`, `*-iossimulatorarm64`) 모듈을 가진다.
   `*-android`만 존재한다면 공통 코드 준비가 **되지 않은** 것이다 → 카테고리 3(확인)으로 취급하라.
4. 라이브러리가 이 맵에 **아예 없다면**, Maven Central / 웹을 검색해 카테고리를 결정하라;
   KMP 지원이 모호하다면 추측하지 말고 Decision으로 제기하라.

사용자가 버전 카탈로그에 바로 넣을 수 있도록 확인한 버전을 각 좌표 옆에 보고하라.
