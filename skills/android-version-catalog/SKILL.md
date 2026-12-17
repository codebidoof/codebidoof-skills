---
name: android-version-catalog
description: |
  Android/KMP를 위한 Gradle version catalog 관리와 convention plugin 작성 - libs.versions.toml에 라이브러리, 플러그인, 번들, 버전 참조를 추가하고, 간단하지 않은 Gradle 설정(KSP, 컴파일러 플러그인, 다중 아티팩트 설정)이 필요한 라이브러리를 위한 convention plugin을 작성한다. 의존성을 추가하거나, 번들을 만들거나, version catalog에 플러그인을 등록하거나, convention plugin을 작성하거나, 라이브러리의 최신 버전을 조회하거나, 의존성 버전을 업데이트할 때 언제든 이 스킬을 사용한다. 다음과 같은 문구에서 트리거한다: "라이브러리 추가해 줘", "의존성 추가해 줘", "버전 카탈로그", "libs.versions.toml", "번들", "플러그인 추가해 줘", "컨벤션 플러그인", "최신 버전", "의존성 업데이트해 줘", "컨벤션 플러그인 만들어 줘", "Ktor 추가해 줘", "Room 추가해 줘", "KSP 추가해 줘".
---

# Android / KMP Gradle Version Catalog & Convention Plugin

## 원칙

- **모든 버전은 이름 있는 참조다** — 모든 버전은 이름 있는 키로 `[versions]`에 존재한다. 라이브러리나 플러그인 정의에 버전 문자열을 **절대** 직접 인라인으로 넣지 마라.
- **모든 곳에서 kebab-case** — 버전, 라이브러리, 번들, 플러그인의 별칭은 모두 kebab-case를 사용한다.
- **단일 진실 공급원** — `gradle/libs.versions.toml`이 버전과 좌표를 선언하는 유일한 장소다. 빌드 파일에 하드코딩된 버전이 없어야 한다.
- **응집된 집합에는 번들** — 같은 라이브러리의 여러 아티팩트가 항상 함께 사용된다면 `[bundles]`로 묶어라.
- **모든 플러그인은 `[plugins]`에 둔다** — 외부 Gradle 플러그인(`version.ref` 사용)과 `:build-logic`의 convention plugin(`version = "unspecified"` 사용) 모두.
- **간단하지 않은 설정에는 convention plugin을 제안하라** — 라이브러리가 KSP, 컴파일러 플러그인, BOM, 플랫폼별 설정, 또는 여러 모듈에 복사-붙여넣기될 설정을 수반한다면 convention plugin 작성을 제안하라.
- **관련 버전을 동기화하라** — KSP, Kotlin 또는 기타 툴체인 의존성에 의존하는 라이브러리를 추가할 때는 그 버전들도 확인해 호환되는 최신 릴리스로 업데이트하라. 예를 들어 Room을 추가하려면 KSP 버전이 현재 Kotlin 버전과 맞는지 확인해야 한다.

---

## Version Catalog 구조

```toml
[versions]
ktor = "3.1.1"
koin = "4.0.4"
room = "2.7.2"
ksp = "2.1.20-1.0.32"
kotlin = "2.1.20"
compose-multiplatform = "1.7.3"

[libraries]
ktor-client-core = { module = "io.ktor:ktor-client-core", version.ref = "ktor" }
ktor-client-content-negotiation = { module = "io.ktor:ktor-client-content-negotiation", version.ref = "ktor" }
ktor-client-auth = { module = "io.ktor:ktor-client-auth", version.ref = "ktor" }
ktor-client-logging = { module = "io.ktor:ktor-client-logging", version.ref = "ktor" }
ktor-serialization-kotlinx-json = { module = "io.ktor:ktor-serialization-kotlinx-json", version.ref = "ktor" }
koin-core = { module = "io.insert-koin:koin-core", version.ref = "koin" }
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

[bundles]
ktor = [
    "ktor-client-core",
    "ktor-client-content-negotiation",
    "ktor-client-auth",
    "ktor-client-logging",
    "ktor-serialization-kotlinx-json",
]

[plugins]
# External plugins — real versions via version.ref
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
room = { id = "androidx.room", version.ref = "room" }

# Convention plugins — version is always "unspecified"
convention-android-application = { id = "com.plcoding.convention.android.application", version = "unspecified" }
convention-cmp-feature = { id = "com.plcoding.convention.cmp.feature", version = "unspecified" }
convention-kmp-library = { id = "com.plcoding.convention.kmp.library", version = "unspecified" }
convention-room = { id = "com.plcoding.convention.room", version = "unspecified" }
```

---

## 네이밍 규칙

### 라이브러리 별칭

Maven `artifactId`에서 도출하고 kebab-case를 그대로 유지하라:

| Maven 좌표 | 별칭 |
|---|---|
| `io.ktor:ktor-client-core` | `ktor-client-core` |
| `io.insert-koin:koin-core` | `koin-core` |
| `androidx.room:room-runtime` | `room-runtime` |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core` | `kotlinx-coroutines-core` |
| `io.coil-kt.coil3:coil-compose` | `coil-compose` |

두 라이브러리가 `artifactId`만으로 충돌한다면, 구분할 수 있을 만큼 group의 일부를 접두사로 붙여라.

### 버전 키

라이브러리 계열에 대해 모호하지 않은 가장 짧은 이름을 사용하라:

| 라이브러리 계열 | 버전 키 |
|---|---|
| Ktor | `ktor` |
| Koin | `koin` |
| AndroidX Room | `room` |
| Kotlin | `kotlin` |
| KSP | `ksp` |
| Compose BOM | `compose-bom` |
| Compose Multiplatform | `compose-multiplatform` |

### 전체 네이밍 요약

| 대상 | 형식 | 예 |
|---|---|---|
| 버전 키 | 모호하지 않은 가장 짧은 kebab-case | `ktor`, `room`, `compose-bom` |
| 라이브러리 별칭 | artifactId에서 도출한 kebab-case | `ktor-client-core`, `room-runtime` |
| 번들 별칭 | kebab-case 라이브러리 계열 이름 | `ktor`, `koin` |
| 외부 플러그인 별칭 | 플러그인 이름에서 도출한 kebab-case | `ksp`, `kotlin-serialization` |
| Convention plugin 별칭 | `convention-<short-name>` | `convention-room`, `convention-cmp-feature` |

---

## 번들

같은 라이브러리의 아티팩트 2개 이상이 항상 함께 추가될 때 번들을 만들어라:

```toml
[bundles]
ktor = ["ktor-client-core", "ktor-client-content-negotiation", "ktor-client-auth"]
koin = ["koin-core", "koin-android", "koin-androidx-compose"]
```

`build.gradle.kts`에서의 사용:

```kotlin
implementation(libs.bundles.ktor)
```

단일 아티팩트에 대해서는 번들을 만들지 마라.

---

## 외부 플러그인

외부 Gradle 플러그인은 `version.ref`로 실제 버전을 사용한다:

```toml
[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

```kotlin
plugins {
    alias(libs.plugins.ksp)
}
```

---

## Convention Plugin

라이브러리가 간단하지 않은 Gradle 설정 — KSP 처리, 컴파일러 플러그인, BOM 관리, 플랫폼별 설정, 또는 여러 모듈에 중복될 설정 — 을 수반한다면 convention plugin 작성을 제안하라. 이렇게 하면 feature 모듈의 빌드 파일이 깔끔하게 유지되고 일관된 설정이 보장된다.

### 디렉터리 구조

```
build-logic/
└── convention/
    ├── build.gradle.kts                          ← gradlePlugin { } registration
    └── src/main/kotlin/
        ├── RoomConventionPlugin.kt               ← plugin classes at package root
        └── com/plcoding/<project>/convention/
            ├── ProjectExt.kt                     ← val Project.libs accessor
            ├── KotlinAndroid.kt                  ← shared Android config
            ├── KotlinMultiplatform.kt            ← shared KMP config
            └── AndroidCompose.kt                 ← shared Compose config
```

### ProjectExt.kt(필수 유틸리티)

모든 convention plugin 프로젝트에는 version catalog를 읽기 위한 이 접근자가 필요하다:

```kotlin
import org.gradle.api.Project
import org.gradle.api.artifacts.VersionCatalog
import org.gradle.api.artifacts.VersionCatalogsExtension
import org.gradle.kotlin.dsl.getByType

val Project.libs: VersionCatalog
    get() = extensions.getByType<VersionCatalogsExtension>().named("libs")
```

### 플러그인 클래스 패턴

Convention plugin은 `Plugin<Project>`를 구현하고, 다른 플러그인을 적용하며, 프로젝트를 설정한다. 의존성은 version catalog에서 가져온다 — 좌표를 **절대** 하드코딩하지 마라.

**예 — Room (KMP):**

```kotlin
import com.plcoding.chirp.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies
import androidx.room.gradle.RoomExtension
import com.google.devtools.ksp.gradle.KspExtension

class RoomConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("com.google.devtools.ksp")
            pluginManager.apply("androidx.room")

            extensions.configure<RoomExtension> {
                schemaDirectory("$projectDir/schemas")
            }

            dependencies {
                "commonMainImplementation"(libs.findLibrary("room-runtime").get())
                "commonMainImplementation"(libs.findLibrary("sqlite-bundled").get())
                "kspAndroid"(libs.findLibrary("room-compiler").get())
                "kspIosSimulatorArm64"(libs.findLibrary("room-compiler").get())
                "kspIosArm64"(libs.findLibrary("room-compiler").get())
                "kspIosX64"(libs.findLibrary("room-compiler").get())
                "kspDesktop"(libs.findLibrary("room-compiler").get())
            }
        }
    }
}
```

**예 — Android 전용 라이브러리(Compose):**

```kotlin
class ComposeConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("org.jetbrains.kotlin.plugin.compose")

            extensions.configure<com.android.build.api.dsl.CommonExtension<*, *, *, *, *, *>> {
                buildFeatures {
                    compose = true
                }
            }

            dependencies {
                val bom = libs.findLibrary("compose-bom").get()
                "implementation"(platform(bom))
                "androidTestImplementation"(platform(bom))
            }
        }
    }
}
```

### 플러그인 레이어링

Convention plugin은 다른 convention plugin을 적용함으로써 조합될 수 있다. 각 레이어는 그 위에 자신만의 설정을 추가한다:

```
cmp-feature  →  applies cmp-library  →  applies kmp-library
   (Koin,          (Compose,              (KMP targets,
    Navigation,     Compose compiler)       Serialization)
    shared deps)
```

이렇게 하면 중복을 피할 수 있다 — feature 모듈은 플러그인 하나만 적용하고 모든 레이어를 상속한다.

### 등록

각 플러그인을 `build-logic/convention/build.gradle.kts`에 등록하라:

```kotlin
gradlePlugin {
    plugins {
        register("room") {
            id = "com.plcoding.convention.room"
            implementationClass = "RoomConventionPlugin"
        }
        register("cmpFeature") {
            id = "com.plcoding.convention.cmp.feature"
            implementationClass = "CmpFeatureConventionPlugin"
        }
    }
}
```

네임스페이스 접두사(예: `com.plcoding.convention`)는 프로젝트의 기존 convention plugin에서 파악하라.

### Version Catalog 항목

Convention plugin은 **항상** `version = "unspecified"`를 사용한다 — 저장소에서 가져오는 것이 아니라 로컬에서 빌드되기 때문이다:

```toml
[plugins]
convention-room = { id = "com.plcoding.convention.room", version = "unspecified" }
```

feature 모듈에서의 적용:

```kotlin
plugins {
    alias(libs.plugins.convention.room)
}
```

### Convention Plugin을 제안해야 할 때

라이브러리가 다음을 수반할 때 작성을 제안하라(강요하지는 마라):
- KSP 어노테이션 처리(Room, Moshi, Hilt)
- 컴파일러 플러그인(Compose, Serialization)
- BOM을 사용하는 복잡한 다중 아티팩트 설정
- 플랫폼별 설정(서로 다른 KSP 설정이 필요한 KMP 타깃)
- 2개 이상의 모듈에 복사-붙여넣기될 설정

라이브러리가 특별한 Gradle 설정이 없는 단순한 `implementation` 의존성이라면 convention plugin은 불필요하다 — version catalog에 추가하기만 하라.

---

## 워크플로: 새 라이브러리 추가

1. [mvnrepository.com](https://mvnrepository.com)에서 **최신 안정 버전을 조회하라**. 안정 릴리스를 우선하라. 사용자가 명시적으로 요청하거나 아직 안정 버전이 없을 때만 RC/beta를 사용하라.
2. **관련 툴체인 버전을 확인하라** — 라이브러리가 KSP에 의존한다면 KSP 버전이 프로젝트의 Kotlin 버전과 호환되는지 검증하라. 그렇지 않다면 둘 다 업데이트하라. KSP와 Kotlin이 관련될 때는 **항상** 최신 안정 버전을 조회하라. KSP 버전 형식은 `<kotlin-version>-<ksp-version>`(예: `2.1.20-1.0.32`)이므로, Kotlin이 업데이트되면 KSP도 업데이트해야 한다.
3. `[versions]`에 **버전 항목을 추가하거나 재사용하라**. 라이브러리 계열에 대해 모호하지 않은 가장 짧은 키를 사용하라.
4. `[libraries]`에 `module`과 `version.ref`로 **라이브러리 항목을 추가하라**. 별칭 = artifactId에서 도출한 kebab-case.
5. 이 라이브러리의 여러 아티팩트가 항상 함께 사용된다면 **번들을 만들어라**.
6. 라이브러리가 Gradle 플러그인을 제공한다면(KSP, Room, Serialization 등) `[plugins]`에 `version.ref`로 **Gradle 플러그인 항목을 추가하라**.
7. **라이브러리가 간단하지 않은 Gradle 설정을 수반한다면** convention plugin 작성을 제안하라:
   a. `build-logic/convention/src/main/kotlin/`에 플러그인 클래스를 만든다
   b. `gradlePlugin { plugins { register(...) } }`를 통해 `build-logic/convention/build.gradle.kts`에 등록한다
   c. `[plugins]`에 `version = "unspecified"`로 `convention-<name>` 항목을 추가한다
8. **`build.gradle.kts`에서 참조하라**:
   - 라이브러리: `implementation(libs.<alias>)` 또는 `implementation(libs.bundles.<bundle>)`
   - 플러그인: `alias(libs.plugins.<alias>)`
9. **Gradle을 동기화**해 해석이 되는지 검증하라.

**중요:** **항상** 모든 버전을 mvnrepository.com에서 조회하라 — 기억이나 이 스킬의 예제에 있는 버전 번호에 **절대** 의존하지 마라. 그런 버전은 금방 낡는다.

---

## 체크리스트

### 의존성 추가

- [ ] 모든 버전을 mvnrepository.com에서 조회했다 — 기억이나 스킬 예제에서 가져오지 않았다
- [ ] 관련 툴체인 버전(KSP, Kotlin)을 확인하고 필요하면 업데이트했다
- [ ] `[versions]`에 버전 항목이 존재한다 — 어디에도 인라인 버전이 없다
- [ ] 라이브러리 별칭이 artifactId에서 도출한 kebab-case를 사용한다
- [ ] 라이브러리 정의가 하드코딩된 버전 문자열이 아니라 `version.ref`를 사용한다
- [ ] 같은 라이브러리의 아티팩트 2개 이상이 항상 함께 사용된다면 번들을 만들었다
- [ ] 해당되는 경우 외부 Gradle 플러그인을 `version.ref`와 함께 `[plugins]`에 추가했다
- [ ] `build.gradle.kts`가 타입 안전 접근자(`libs.<alias>`, `libs.bundles.<alias>`, `libs.plugins.<alias>`)를 사용한다

### Convention Plugin 작성(해당되는 경우)

- [ ] 플러그인 클래스가 `Plugin<Project>`를 구현하고 관련 플러그인을 적용한다
- [ ] 의존성을 `libs.findLibrary(...)`를 통해 version catalog에서 가져온다 — 하드코딩된 좌표가 없다
- [ ] 플러그인을 `build-logic/convention/build.gradle.kts`에 등록했다
- [ ] `[plugins]`에 `version = "unspecified"`로 convention plugin 항목이 있다
- [ ] 네임스페이스가 프로젝트의 기존 convention plugin과 일치한다
