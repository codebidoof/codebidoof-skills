---
name: kmp-migration-analyzer
description: >
  네이티브 Android(Kotlin) 코드베이스를 분석해 Kotlin Multiplatform(KMP)으로의 마이그레이션을
  계획하고, 배치와 "여전히 컴파일되고 실행됨" 체크포인트를 포함한 순차적이고 순서가 정해진
  마이그레이션 보고서를 만든다. 이 스킬은 순수하게 분석만 한다 — 소스를 편집하거나 마이그레이션을
  수행하지 않으며, 코드를 재설계하지도 않는다(목표는 동작이 동일한 1:1 변환이다). 사용자가
  Android→KMP / Android→Kotlin Multiplatform / Android→Compose Multiplatform 마이그레이션을
  계획, 범위 산정, 순서화, 평가하려 할 때, "뭐부터 마이그레이션해야 해",
  "어떤 순서로", "이 마이그레이션을 어떻게 배치로 나눠", "이 모듈 KMP 준비됐어?", "멀티플랫폼 전환을 막는 게 뭐야", "이 코드 commonMain / 공유 코드에 넣을 수 있어?"라고 물을 때, 또는
  Android 앱(또는 그 일부)을 KMP로 옮기기 위한 마이그레이션 로드맵, 준비도 평가, 체크포인트 계획을
  원할 때 항상 이 스킬을 사용하라. "KMP로 마이그레이션해 줘", "Kotlin Multiplatform으로 마이그레이션해 줘",
  "멀티플랫폼으로 전환", "Compose Multiplatform 마이그레이션", "KMP 마이그레이션 계획", "뭐가 KMP 준비됐어",
  "멀티플랫폼 관점에서 분석해 줘", "마이그레이션 순서/로드맵/배치" 같은 문구에 트리거하라. 실제로
  마이그레이션을 수행하거나, 프로덕션 코드를 작성하거나, 코딩 스타일 리팩터링을 적용하는 데는
  사용하지 마라 — 이 스킬은 분석하고 보고만 한다.
---

# KMP Migration Analyzer

이 스킬은 **네이티브 Android Kotlin** 코드베이스(또는 그 일부)를 **Kotlin Multiplatform**으로
마이그레이션하는 계획을 돕는다. 마이그레이션을 수행하지는 않는다. 유일한 산출물은
**순차적 마이그레이션 보고서**로, 사용자에게 *무엇을* 바꿔야 하는지, *어떤 순서로* 할지, *어떻게
배치로 묶을지*, 그리고 *안전한 체크포인트가 어디인지* — 즉 마이그레이션이 끝나지 않았더라도 앱이
여전히 컴파일되고 실행되는 지점 — 를 알려준다.

## 모든 것이 따르는 단 하나의 원칙: 동작 동일, 1:1

마이그레이션은 앱의 동작에 관해 **아무것도** 바꾸지 않아야 한다. 핵심은 모든 문제를 "우리가 코드를
바꿔서 생긴 것"이 아니라 "마이그레이션 때문에 생긴 것"으로 격리하는 데 있다. 따라서:

- **리팩터링, 재설계, "개선"을 절대 제안하지 마라.** 존재하는 것을, 존재하는 그대로 변환하라.
- **사용자의 코딩 관행 스킬(data-layer, MVI, presentation 등)에 절대 넘기지 마라.**
  선호 패턴을 적용하면 코드가 재설계되어, 우리가 없애려는 바로 그 동작상 위험이 다시 생긴다.
  이 스킬이 참조하는 **유일한** 스킬은 `kmp-module-structure`이며, 그것도
  **KMP 측의 Gradle-9 특이사항과 convention plugin / 모듈 구조**에 대해서만이다.
- 사용자가 명시적으로 달리 말하지 않는 한, **UI 대상은 Compose Multiplatform이다** — SwiftUI나
  네이티브 iOS 뷰가 아니다.
- **대상 코드베이스에 대해 너는 읽기 전용이다.** 검사하고 보고할 뿐, 소스를 절대 편집하지 마라.
  네가 쓰는 파일은 `docs/migration/` 아래의 마이그레이션 보고서뿐이다.

## 2단계 마이그레이션 모델 (이것이 모든 순서를 결정한다)

모든 권고는 두 단계를 중심으로 순서가 정해진다. 이 순서가 왜 존재하는지 이해하는 것이 외우는 것보다
더 중요하다: 우리는 각 단계를 다음 단계 전에 *동작하는* 앱에서 검증할 수 있기를 원하며, 그래야 사람이
매 이동 후에 빌드하고 테스트하여 아무것도 조용히 깨지지 않았음을 알 수 있다.

- **Phase A — Android 내 준비 (프로젝트는 여전히 네이티브 Android이며, Android에서 완전히 검증 가능).**
  KMP 공통 코드에서 허용되지 않는 모든 것을 *프로젝트가 아직 일반 Android 프로젝트인 동안* 교체한다.
  앱이 여전히 Android로 빌드되고 실행되므로, 구조적인 변경이 일어나기 전에 각 교체를 기존 동작에
  대해 테스트할 수 있다. 예:
  Groovy Gradle → `.kts`, Retrofit → Ktor, RxJava → coroutines/Flow, Views/Fragments → Compose,
  Mockito → MockK, Moshi/Gson → kotlinx.serialization, SharedPreferences → DataStore,
  Glide → Coil, Hilt → Koin, JUnit → kotlin.test.
  각 Phase-A 단계 후에도 **Android 앱은 여전히 컴파일되고 실행된다** — 그것이 체크포인트다.

- **Phase B — KMP로의 구조적 이동.** 모듈을 KMP 모듈로 변환하고 코드를 `commonMain`으로 옮기며,
  *기존* 모듈 구조를 그대로 복제한다(`references/ordering-rules.md` 참고).
  모듈별 규칙: **해당 모듈의 테스트를 먼저 마이그레이션한 다음 모듈을 마이그레이션하라**. 그래야 코드가
  이동하는 동안 동작이 검증된다. 이동 후 컴파일되고 실행되는 각 모듈/배치가 체크포인트다.
  `:composeApp` / `:androidApp` 분리, Gradle-9 AGP 플러그인 변경, convention plugin에 대해서는
  `kmp-module-structure` 스킬을 참고하라.

## 분석 실행 방법: 이 스킬 안의 두 단계

이 스킬은 항상 비용이 적은 프로젝트 전체 **Survey(조사)**로 시작한 다음, 배치별로 **Deep analysis(심층 분석)**를
수행한다. 작은 프로젝트나 단일 모듈 프로젝트에서는 두 단계가 하나의 통합 보고서로 합쳐진다. 큰
프로젝트에서는 Survey가 로드맵을 만들고 Deep 단계가 배치별로 실행되며, 여러 세션에 걸칠 수도 있다.

### 1단계 — Survey (항상 먼저; 비용이 적음; 프로젝트 전체)

**구조적 표면**만 읽어라 — 여기서 모든 소스 파일을 읽지 *마라*. 그러지 않으면 큰 프로젝트는
한 번에 처리할 수 없다:

- `settings.gradle(.kts)` → 모듈 목록과 프로젝트 구조.
- 각 모듈의 `build.gradle(.kts)` → 적용된 플러그인과 의존성.
- 버전 카탈로그(`gradle/libs.versions.toml`) → 라이브러리, 버전, 그리고 **alpha 버전**.
- `gradle.properties`, `AndroidManifest.xml` 파일들, 그리고 소스 영역의 대략적인 목록
  (예: `*.kt` 파일 수, `res/`의 존재 여부, NDK를 위한 `jni/`/`cpp/`, `*.java` 파일).

그런 다음 다음 내용을 담은 로드맵(`docs/migration/00-roadmap.md`, 템플릿은
`references/report-templates.md`에 있음)을 만들어라:

1. **모듈 그래프** + 의존성 간선; 단일 모듈인지 다중 모듈인지 분류하라
   (기능별 / 레이어별). 순수 Kotlin/JVM 모듈을 표시하라 — 이들은 명시적인 KMP 모듈이 되어야 한다.
2. 모듈별 **준비도 히트맵**: 이미 KMP-clean인지 블로커를 가지고 있는지, 블로커 태그와 함께
   (Groovy, Retrofit, Views, RxJava, Mockito, Hilt, Java `java.time`, Moshi/Gson 등). 의존성과 import를
   `references/library-map.md`와 대조하여 블로커를 탐지하라.
3. `references/ordering-rules.md`에 따른 **전역 마이그레이션 순서** (Phase-A 항목 먼저; Groovy→kts는
   모든 것보다 먼저; 리프/독립 모듈은 그것에 의존하는 모듈보다 먼저; 테스트는 해당 모듈보다 먼저).
4. **제안 배치** — 한 작업 세션에서 함께 마이그레이션할 모듈들로, 각 배치가 체크포인트에 도달하도록
   크기를 제한한다. 이것이 사용자의 "how do we batch this" 결정을 지원한다.
5. **체크포인트 계획** — 앱이 컴파일되고 실행될 것으로 예상되는 지점(`references/checkpoints.md`).
6. **Decisions to Resolve (global)** — 프로젝트 전체에 걸친 확인 사항(NDK가 있는가? alpha 버전?
   알 수 없는 라이브러리?). 아래의 모호성 처리를 참고하라.

프로젝트가 단일 모듈이라면(또는 한 번에 완전히 분석할 수 있을 만큼 작다면), 멈추지 말고 그 하나의
배치에 대해 곧바로 2단계로 이어가 하나의 통합 보고서를 내라.

### 2단계 — Deep analysis (배치별 / 사용자가 지정한 범위별)

하나의 배치(또는 사용자가 넘겨준 범위)에 대해 관련 소스를 읽고
`docs/migration/batch-NN-<name>.md`(템플릿은 `references/report-templates.md`에 있음)를 만들되,
로드맵으로 다시 링크하라. 배치의 각 모듈에 대해 다음을 열거하라:

- **모든 블로커 발생 지점**을 `references/library-map.md`를 통해 카테고리 + 조치
  + 정확한 대상 좌표에 매핑하라. 사용자가 각각을 찾을 수 있도록 `file_path:line`을 인용하라.
- **라이브러리 버전 조회.** 각 마이그레이션 대상에 대해 Maven Central에서 최신 **KMP 호환**
  버전을 조회하라(방법은 `references/library-map.md` 참고). 맵에 없는 라이브러리는
  Maven Central / 웹을 검색해 KMP 빌드가 존재하는지 판단하라. 모호하다면 추측하지 말고
  Decision으로 제기하라.
- **expect/actual 후보.** 공통 대응물이 없는 Android SDK / 시스템 API는 Android에 남고
  iOS `actual`이 필요하다. iOS 동작이 자명하지 않은 경우(AlarmManager 스케줄링, 센서,
  GPS/위치)에는 Decision으로 표시하고 iOS 메커니즘을 탐색해야 한다고 적어라.
- **리소스.** Android `res/` → Compose Multiplatform 리소스(같은 구조, 다른
  폴더). 무엇이 이동하는지 나열하라; 동작 변경은 없다.
- **빌드 설정 필드.** 모든 `buildConfigField` → BuildKonfig + convention plugin.
- **테스트.** 각 테스트의 프레임워크를 분류하라. KMP에서 동작하지 않는 Java 기반 테스트**만**
  마이그레이션하라(Mockito → MockK, JUnit → kotlin.test, Compose/Espresso UI 및 E2E → 공유 Compose UI
  테스트, Java assertion → AssertK, flow 테스트 → Turbine). **이미 KMP에서 실행되는 Kotlin 친화적인
  테스트는 그대로 두어라.** 모듈의 테스트를 모듈*보다 먼저* 마이그레이션하라. **테스트 로직은 절대
  바꾸지 마라** — 프레임워크 어댑터만 교체하여, 테스트가 여전히 같은 동작을 검증하게 하라.
- 배치에 대한 **체크포인트를 포함한 순서가 정해진 작업 목록** (Phase-A 항목 → 테스트 → 구조적 이동),
  각 체크포인트에는 구체적인 검증 명령을 명시한다.
- **Decisions to Resolve (batch-local).**

## 탐지: 무엇을 찾고 그것이 무엇을 의미하는가

전체 매핑은 `references/library-map.md`에 있다(어떤 것이든 분류하기 전에 읽어라). 여기에는
세 가지 카테고리가 있다:

1. **직접 마이그레이션** (Phase A): KMP 대응 대체재가 존재한다 — 예: Retrofit→Ktor,
   SharedPreferences→DataStore, Moshi/Gson→kotlinx.serialization, RxJava→coroutines/Flow,
   Glide→Coil, Hilt→Koin, JUnit→kotlin.test, Mockito→MockK, `java.time`→kotlinx-datetime,
   permissions→Moko, WindowSizeClass→CMP adaptive, BuildConfig→BuildKonfig, Groovy→`.kts`,
   Views→Compose. 사용자가 쓰는 정확한 대상 좌표를 보고하라.
2. **Android에 유지 + expect/actual로 iOS 추가**: 공통 대응물이 없는 Android 전용 SDK는
   Android에서 그대로 유지된다; iOS `actual`이 필요하다고 적어라. 알려진 대응물:
   notifications → **KMPNotifier**; Splash Screen API → Android `MainActivity`를 유지하고 **iOS
   storyboard**를 추가. KMP가 이미 지원하는 Jetpack 의존성은 **그대로 유지하며, 조치 없음**.
3. **항상 사용자에게 확인**: NDK 사용; 카탈로그의 alpha 버전; KMP 공통에서 사용 가능하지만
   명확한 대응물이 없는 라이브러리; iOS 동작이 다른 시스템 API.
   `references/clarify-cases.md`를 참고하라.

## 모호성 처리 (하이브리드: 수집한 다음 일괄 질문)

가능한 한 자율적으로 실행하라. 먼저 **모든** 발견 사항을 수집하고, 웹/Maven 조사를 활용해 불확실성을
해소하여 질문을 최소화하라. 그런 다음:

- **블로킹** 결정의 부분집합 — 순서나 배치를 바꾸는 결정 — 을 식별하라
  (보통: NDK 전략, KMP를 지원하지 않는 것으로 드러난 alpha 버전, 또는 대응물이 없는 라이브러리를
  어떻게 처리할지). **그것들만** 하나의 일괄 `AskUserQuestion`으로 물어 순서를 확정할 수 있게 하라.
- **나머지 모든 것**은 보고서의 **Decisions to Resolve** 섹션에 넣되, 각각 선택지와
  권고안을 달아, 사용자가 방해받지 않고 읽으면서 해결할 수 있게 하라.

## 보고서 규칙

- 보고서는 분석 대상 프로젝트의 `docs/migration/` 폴더에 들어간다(`00-roadmap.md` +
  `batch-NN-<name>.md`). 보고서는 **순차적**이다 — 위에서 아래로 읽고 순서대로 진행한다.
- 모든 안전 지점을 `✅ CHECKPOINT — Android app should compile & run here`(Phase A) 또는
  `✅ CHECKPOINT — <module/batch> migrated; app compiles & runs`(Phase B)로 표시하고, 구체적인
  검증 명령을 포함하라. 예: `./gradlew :app:assembleDebug`와 기존 테스트 스위트 실행.
- 사용자가 바로 조치할 수 있도록 모든 구체적 발견 사항에 `file_path:line`을 인용하라.
- 각 보고서의 정확한 섹션 순서는 `references/report-templates.md`를 읽어라.

## 참조 파일 (필요할 때 읽어라)

- `references/library-map.md` — 탐지 신호 → 카테고리 → 조치 → 정확한 대상 좌표 +
  Maven Central 조회. **어떤 의존성이든 분류하기 전에 읽어라.**
- `references/ordering-rules.md` — 2단계 모델 세부사항, 모듈/Gradle 구조 규칙,
  의존성 순서, 배치 휴리스틱.
- `references/checkpoints.md` — "compiles & runs" 게이트 목록과 각각에 대한
  검증 단계를 표현하는 방법.
- `references/clarify-cases.md` — 항상 사용자에게 물어야 하는 목록(NDK, alpha 버전, 알 수 없는
  라이브러리, 다르게 동작하는 시스템 API)과 각 질문을 구성하는 방법.
- `references/report-templates.md` — `00-roadmap.md`와 `batch-NN-*.md`의 정확한 골격.
