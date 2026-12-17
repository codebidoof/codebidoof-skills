---
name: kmp-module-structure
description: Kotlin Multiplatform(KMP) 프로젝트의 모듈 구성, 의존성 규칙, Gradle 9 convention plugin, Compose Multiplatform 설정을 다룬다. 새 KMP 프로젝트를 설정할 때, 새 모듈을 어디에 둘지 결정할 때, "이거 어떻게 구조화해야 해"라고 물을 때, 새 feature 모듈을 만들 때, core 하위 모듈을 추가할 때, Gradle convention plugin을 구성할 때, version catalog를 다룰 때, build-logic을 설정할 때, Compose Multiplatform을 구성할 때, KMP에서 Android 프리뷰 문제를 고칠 때, 또는 프로젝트 수준 아키텍처에 관한 어떤 결정을 내릴 때든 이 스킬을 사용하라. "프로젝트 설정해 줘", "모듈 추가해 줘", "feature 만들어 줘", "어떻게 구조화해야 해", "프로젝트 구조", "컨벤션 플러그인", "build-logic", "X는 어디에 둬야 해", "Gradle 9", "KMP 모듈", "Compose Multiplatform 설정", "KMP에서 Android 프리뷰", "composeApp" 같은 문구에서 트리거된다.
---

# KMP 모듈 구조 (Gradle 9)

## 핵심 철학

- **기능-레이어 모듈화**: 먼저 기능(feature)별로 나누고, 그다음 각 기능 안에서 레이어별로 나눈다.
- **Clean Architecture 레이어**: `presentation` → `domain` ← `data`. 도메인은 가장 안쪽에 있으며 아무것에도 의존하지 않는다.
- **코드는 둘 이상의 기능에서 필요하지 않은 한 feature 모듈에 둔다** — 필요해지면 적절한 `core` 하위 모듈로 옮긴다.
- 기능들은 **절대 서로 의존하지 않는다**. 여러 기능이 공유하는 데이터는 소유 기능이 아니라 `core:domain`(도메인 모델) 또는 `core:presentation`(공유 Composable/UI 로직)에 둔다.
- **대상 플랫폼**: Android + iOS는 항상 포함된다. Desktop(JVM)은 선택 사항이다.

---

## Gradle 9의 호환성을 깨는 변경 사항

Gradle 9는 KMP 프로젝트에서 Android가 동작하는 방식을 근본적으로 바꾼다:

1. **새 AGP 플러그인**: KMP 라이브러리 모듈은 기존 `com.android.library` 대신 `com.android.kotlin.multiplatform.library`를 사용한다. 기존 플러그인은 Gradle 9에서 더 이상 KMP 모듈에 동작하지 않는다.

2. **필수적인 `:composeApp` + `:androidApp` 분리**: Android 전용 Gradle 플러그인(`com.android.application`, `com.google.gms.google-services` 등)은 Kotlin Multiplatform 모듈에 적용할 수 **없다**. 따라서:
   - `:composeApp`은 모든 공유 Compose UI, 내비게이션, DI 연결을 담는 **KMP 라이브러리 모듈**(애플리케이션 모듈이 아님)이다.
   - `:androidApp`은 `:composeApp`에 의존하는 **얇은 Android 애플리케이션 모듈**이다. `Activity`, Android 매니페스트, Android 전용 플러그인(Google Services, Firebase), 스플래시 화면 설정만 포함한다.

   이 분리는 **선택 사항이 아니다** — Gradle 9의 강제 요구 사항이다. 이렇게 분리된 프로젝트를 만나거나 새로 만들어야 할 때, 이것이 그 이유다.

3. **KMP 모듈의 Android 설정**은 `LibraryExtension` 대신 `KotlinMultiplatformAndroidLibraryExtension`을 사용한다:
   ```kotlin
   extensions.configure<KotlinMultiplatformExtension> {
       extensions.configure<KotlinMultiplatformAndroidLibraryExtension> {
           compileSdk = 36
           minSdk = 26
           namespace = "com.<company>.module.name"
       }
   }
   ```

---

## 모듈 구성

```
:composeApp                     ← Shared KMP Compose app (library module, NOT application)
:androidApp                     ← Thin Android shell (Activity, manifest, Google Services)
:build-logic                    ← Gradle convention plugins
:core:domain                    ← Shared domain models, repository interfaces, error types, Result
:core:data                      ← Shared data logic, Ktor HttpClient factory, DataStore
:core:presentation              ← Shared UI utilities (ObserveAsEvents, UiText, permissions, etc.)
:core:designsystem              ← Reusable Compose components, colors, theme, typography, Coil
:feature:<name>:domain          ← Feature-specific domain models, repo interfaces, error types
:feature:<name>:data            ← Repo implementations, DTOs, mappers
:feature:<name>:presentation    ← ViewModel, screen composables, state, actions, events
:feature:<name>:database        ← Feature-scoped Room DB (if only this feature needs it)
```

**데이터베이스 모듈**: 여러 기능이 접근하는 공유 데이터베이스에는 `:core:database`를 사용한다. 하나의 기능만 데이터베이스를 소유할 때는 `:feature:<name>:database`를 사용한다. 데이터베이스 모듈에는 `@Database` 클래스, Entity 정의, DAO, 마이그레이션이 들어간다.

의미 있는 복잡도(여러 클래스, 설정, 또는 단순하지 않은 API 표면)를 갖는 독립적이고 자기 완결적인 관심사는 `:core` 아래에 전용 모듈을 만든다(예: `:core:location`, `:core:analytics`). 클래스 하나나 사소한 유틸리티를 위해 별도 모듈을 만들지 마라 — 그런 것은 기존 `core` 모듈에 둔다.

---

## 의존성 규칙

| 레이어 | 의존할 수 있는 대상 |
|---|---|
| `presentation` | `domain`(자기 기능), `core:domain`, `core:presentation`, `core:designsystem` |
| `data` | `domain`(자기 기능), `core:domain`, `core:data` |
| `domain` | `core:domain`만 — `data`나 `presentation`에는 절대 의존하지 않는다 |
| `database` | `core:data`(공유 DB 유틸리티용), `core:domain` |
| `:composeApp` | 전부(모든 모듈, 내비게이션, DI를 연결한다) |
| `:androidApp` | `:composeApp`만(얇은 셸) |

**모든** 레이어와 모듈은 `core:domain`에 접근할 수 있다.

---

## Convention Plugin 아키텍처 (3단계)

Convention plugin은 모듈 빌드 파일에서 보일러플레이트를 없앤다. 다음과 같이 계층화되어 있다:

```
kmp.library          ← Base: KMP + Android target + iOS targets + Desktop target + serialization
    └── cmp.library  ← Adds: Compose Multiplatform + Compose deps + Android preview tooling
        └── cmp.feature  ← Adds: Koin + Navigation + Lifecycle + auto-depends core:presentation & core:designsystem
```

추가 독립 플러그인:
- `android.application` — Android 앱 모듈 설정(applicationId, SDK 버전, 빌드 타입)
- `android.application.compose` — Android 앱 + Compose(BOM, debugImplementation 툴링)
- `cmp.application` — `:composeApp` 모듈용 플러그인(KMP + Compose + 모든 플랫폼 타깃 + 직렬화)
- `room` — 모든 플랫폼용 Room + KSP
- `buildkonfig` — 모듈 경로에서 패키지 이름을 자동 도출하는 BuildKonfig

### 모듈 유형별로 적용할 플러그인

| 모듈 | Convention plugin |
|---|---|
| `core:domain` | `kmp.library` |
| `core:data` | `kmp.library` + `buildkonfig` |
| `core:presentation` | `cmp.library` |
| `core:designsystem` | `cmp.library` |
| `feature:<name>:domain` | `kmp.library` |
| `feature:<name>:data` | `kmp.library` + `buildkonfig`(API 키가 필요한 경우) |
| `feature:<name>:presentation` | `cmp.feature` |
| `feature:<name>:database` | `kmp.library` + `room` |
| `:composeApp` | `cmp.application` |
| `:androidApp` | `android.application` 또는 `android.application.compose` |

---

## Android에서의 Compose Multiplatform 프리뷰

**문제**: KMP 모듈은 `com.android.kotlin.multiplatform.library`를 사용하는데, 이 플러그인은 Android 빌드 타입을 인식하지 못한다(`debug`/`release` 변형이 없다). 따라서 KMP 소스 세트에서는 `debugImplementation`이 동작하지 않는다. Compose UI 툴링 의존성이 없으면 `@Preview` 어노테이션이 Android Studio에서 렌더링되지 않는다.

**해결책**: Compose를 활성화하는 convention plugin(`cmp.library`, `cmp.application`)에서 툴링 의존성을 `debugImplementation` 대신 `androidMainImplementation`에 추가한다:

```kotlin
dependencies {
    "androidMainImplementation"(libs.findLibrary("androidx-compose-ui-tooling").get())
}
```

`:androidApp` 모듈(KMP가 아닌 순수 Android 모듈)은 `android.application.compose` convention plugin을 통해 `debugImplementation`을 정상적으로 사용할 **수 있다**.

이것이 `CmpLibraryConventionPlugin`과 `CmpApplicationConventionPlugin` 모두가 툴링 라이브러리에 `androidMainImplementation`을 포함하는 이유다 — KMP 모듈에서 Compose 프리뷰를 활성화하는 유일한 방법이다.

---

## 테스트 소스 세트

모든 테스트는 `commonTest`에 작성하고 두 플랫폼 모두에서 실행한다(**kmp-unit-testing**, **kmp-integration-testing**, **kmp-ui-testing** 참고). `com.android.kotlin.multiplatform.library` 플러그인은 기본적으로 Android 테스트 컴파일을 만들지 않는다 — `configureKotlinMultiplatform()`에서 활성화하라:

```kotlin
extensions.configure<KotlinMultiplatformAndroidLibraryExtension> {
    // ...compileSdk, minSdk, namespace...

    // Host (JVM) tests: commonTest + androidHostTest → testAndroidHostTest
    withHostTestBuilder {}.configure {}

    // Device tests: commonTest + androidDeviceTest → connectedAndroidDeviceTest
    withDeviceTestBuilder {
        sourceSetTreeName = "test"
    }.configure {
        instrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
}

// UI tests and Room-touching integration tests must not run on the host JVM.
// Test tasks are JVM host tests only; device and iOS test tasks are unaffected.
tasks.withType<Test>().configureEach {
    filter {
        excludeTestsMatching("*UiTest")
        excludeTestsMatching("*IntegrationTest")
        isFailOnNoMatchingTests = false
    }
}
```

| 소스 세트 | 포함 내용 | 태스크 |
|---|---|---|
| `commonTest` | 모든 공유 테스트 | 아래의 모든 태스크를 통해 실행된다 |
| `androidHostTest` | Android 전용 JVM 테스트 | `testAndroidHostTest` |
| `androidDeviceTest` | Android 전용 기기 테스트, `Context`가 필요한 `actual` | `connectedAndroidDeviceTest` |
| `iosTest` | iOS 전용 테스트, iOS `actual` | `iosSimulatorArm64Test` |

---

## Build-Logic 인프라

`:build-logic` 모듈은 모든 convention plugin을 담고 있는 included build다.

### build-logic/settings.gradle.kts
```kotlin
rootProject.name = "build-logic"

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
    versionCatalogs {
        create("libs") {
            from(files("../gradle/libs.versions.toml"))
        }
    }
}

include(":convention")
```

### build-logic/gradle.properties
```properties
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true
```

### build-logic/convention/build.gradle.kts

Gradle 9에서 convention plugin은 컴파일 클래스패스에 (플러그인 자체가 아니라) Gradle 플러그인 아티팩트가 필요하다. 이들은 version catalog의 특별한 `-gradlePlugin` 라이브러리 별칭을 사용해 `compileOnly` 의존성으로 선언한다.

```kotlin
plugins {
    alias(libs.plugins.kotlin.gradlePlugin)
    alias(libs.plugins.android.gradlePlugin)
    alias(libs.plugins.compose.gradlePlugin)
    alias(libs.plugins.ksp.gradlePlugin)
    alias(libs.plugins.room)
    alias(libs.plugins.buildkonfig)
}

dependencies {
    compileOnly(libs.android.gradlePlugin)
    compileOnly(libs.kotlin.gradlePlugin)
    compileOnly(libs.compose.gradlePlugin)
    compileOnly(libs.ksp.gradlePlugin)
    compileOnly(libs.androidx.room.gradle.plugin)
    compileOnly(libs.buildkonfig.gradlePlugin)
}

gradlePlugin {
    plugins {
        register("androidApplication") {
            id = "com.<company>.convention.android.application"
            implementationClass = "AndroidApplicationConventionPlugin"
        }
        register("androidApplicationCompose") {
            id = "com.<company>.convention.android.application.compose"
            implementationClass = "AndroidApplicationComposeConventionPlugin"
        }
        register("cmpApplication") {
            id = "com.<company>.convention.cmp.application"
            implementationClass = "CmpApplicationConventionPlugin"
        }
        register("kmpLibrary") {
            id = "com.<company>.convention.kmp.library"
            implementationClass = "KmpLibraryConventionPlugin"
        }
        register("cmpLibrary") {
            id = "com.<company>.convention.cmp.library"
            implementationClass = "CmpLibraryConventionPlugin"
        }
        register("cmpFeature") {
            id = "com.<company>.convention.cmp.feature"
            implementationClass = "CmpFeatureConventionPlugin"
        }
        register("buildkonfig") {
            id = "com.<company>.convention.buildkonfig"
            implementationClass = "BuildKonfigConventionPlugin"
        }
        register("room") {
            id = "com.<company>.convention.room"
            implementationClass = "RoomConventionPlugin"
        }
    }
}

java {
    sourceCompatibility = JavaVersion.VERSION_17
    targetCompatibility = JavaVersion.VERSION_17
}

kotlin {
    jvmToolchain(17)
}

validatePlugins {
    enableStricterValidation = true
    failOnWarning = true
}
```

version catalog에는 Gradle 플러그인 아티팩트를 위한 다음 라이브러리 항목이 필요하다:

```toml
[libraries]
android-gradlePlugin = { group = "com.android.tools.build", name = "gradle", version.ref = "agp" }
kotlin-gradlePlugin = { module = "org.jetbrains.kotlin:kotlin-gradle-plugin", version.ref = "kotlin" }
compose-gradlePlugin = { group = "org.jetbrains.kotlin", name = "compose-compiler-gradle-plugin", version.ref = "kotlin" }
ksp-gradlePlugin = { group = "com.google.devtools.ksp", name = "com.google.devtools.ksp.gradle.plugin", version.ref = "ksp" }
androidx-room-gradle-plugin = { module = "androidx.room:room-gradle-plugin", version.ref = "room" }
buildkonfig-gradlePlugin = { group = "com.codingfeline.buildkonfig", name = "buildkonfig-gradle-plugin", version.ref = "buildkonfig" }
```

---

## Convention Plugin 소스 코드

### 헬퍼: ProjectExt.kt

```kotlin
package com.<company>.convention

import org.gradle.api.Project
import org.gradle.api.artifacts.VersionCatalog
import org.gradle.api.artifacts.VersionCatalogsExtension
import org.gradle.kotlin.dsl.getByType

val Project.libs: VersionCatalog
    get() = extensions.getByType<VersionCatalogsExtension>().named("libs")
```

### 헬퍼: PathUtil.kt

```kotlin
package com.<company>.convention

import org.gradle.api.Project
import java.util.Locale

fun Project.pathToPackageName(): String {
    val relativePackageName = path
        .replace(':', '.')
        .lowercase()
    return "com.<company>$relativePackageName"
}

fun Project.pathToResourcePrefix(): String {
    return path
        .replace(':', '_')
        .lowercase()
        .drop(1) + "_"
}

fun Project.pathToFrameworkName(): String {
    val parts = this.path.split(":", "-", "_", " ")
    return parts.joinToString("") { part ->
        part.replaceFirstChar { it.titlecase(Locale.ROOT) }
    }
}
```

### 헬퍼: KotlinAndroid.kt

```kotlin
package com.<company>.convention

import com.android.build.api.dsl.ApplicationExtension
import org.gradle.api.JavaVersion
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies
import org.gradle.kotlin.dsl.withType
import org.jetbrains.kotlin.gradle.dsl.JvmTarget
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

internal fun Project.configureKotlinAndroid(
    applicationExtension: ApplicationExtension
) {
    with(applicationExtension) {
        compileSdk = libs.findVersion("projectCompileSdkVersion").get().toString().toInt()
        defaultConfig.minSdk = libs.findVersion("projectMinSdkVersion").get().toString().toInt()

        compileOptions {
            sourceCompatibility = JavaVersion.VERSION_17
            targetCompatibility = JavaVersion.VERSION_17
            isCoreLibraryDesugaringEnabled = true
        }

        configureKotlin()

        dependencies {
            "coreLibraryDesugaring"(libs.findLibrary("android-desugarJdkLibs").get())
        }
    }
}

internal fun Project.configureKotlin() {
    tasks.withType<KotlinCompile>().configureEach {
        compilerOptions {
            jvmTarget.set(JvmTarget.JVM_17)
            freeCompilerArgs.add("-opt-in=kotlinx.coroutines.ExperimentalCoroutinesApi")
        }
    }
}
```

### 헬퍼: AndroidCompose.kt

```kotlin
package com.<company>.convention

import com.android.build.api.dsl.ApplicationExtension
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies

internal fun Project.configureAndroidCompose(
    applicationExtension: ApplicationExtension
) {
    with(applicationExtension) {
        buildFeatures {
            compose = true
        }

        dependencies {
            val bom = libs.findLibrary("androidx-compose-bom").get()
            "implementation"(platform(bom))
            "testImplementation"(platform(bom))
            "debugImplementation"(libs.findLibrary("androidx-compose-ui-tooling-preview").get())
            "debugImplementation"(libs.findLibrary("androidx-compose-ui-tooling").get())
        }
    }
}
```

### 헬퍼: KotlinMultiplatform.kt

```kotlin
package com.<company>.convention

import com.android.build.api.dsl.KotlinMultiplatformAndroidLibraryExtension
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.jetbrains.kotlin.gradle.dsl.KotlinMultiplatformExtension

internal fun Project.configureKotlinMultiplatform() {
    configureAndroidLibraryTarget()
    configureDesktopTarget()

    extensions.configure<KotlinMultiplatformExtension> {
        extensions.configure<KotlinMultiplatformAndroidLibraryExtension> {
            compileSdk = libs.findVersion("projectCompileSdkVersion").get().toString().toInt()
            minSdk = libs.findVersion("projectMinSdkVersion").get().toString().toInt()
            namespace = pathToPackageName()
            experimentalProperties["android.experimental.kmp.enableAndroidResources"] = true
        }

        listOf(
            iosX64(),
            iosArm64(),
            iosSimulatorArm64()
        ).forEach { iosTarget ->
            iosTarget.binaries.framework {
                baseName = this@configureKotlinMultiplatform.pathToFrameworkName()
            }
        }

        applyDefaultHierarchyTemplate()

        compilerOptions {
            freeCompilerArgs.add("-Xexpect-actual-classes")
            freeCompilerArgs.add("-opt-in=kotlin.RequiresOptIn")
            freeCompilerArgs.add("-opt-in=kotlin.time.ExperimentalTime")
        }
    }
}
```

### 헬퍼: KotlinAndroidTarget.kt

```kotlin
package com.<company>.convention

import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies

internal fun Project.configureAndroidLibraryTarget() {
    dependencies {
        "coreLibraryDesugaring"(libs.findLibrary("android-desugarJdkLibs").get())
    }
}
```

### 헬퍼: KotlinDesktopTarget.kt

```kotlin
package com.<company>.convention

import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.jetbrains.kotlin.gradle.dsl.JvmTarget
import org.jetbrains.kotlin.gradle.dsl.KotlinMultiplatformExtension

internal fun Project.configureDesktopTarget() {
    extensions.configure<KotlinMultiplatformExtension> {
        jvm("desktop") {
            compilations.all {
                compileTaskProvider.configure {
                    compilerOptions {
                        jvmTarget.set(JvmTarget.JVM_17)
                    }
                }
            }
        }
    }
}
```

### 헬퍼: KotlinIosTargets.kt

```kotlin
package com.<company>.convention

import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.jetbrains.kotlin.gradle.dsl.KotlinMultiplatformExtension

internal fun Project.configureIosTargets() {
    extensions.configure<KotlinMultiplatformExtension> {
        listOf(
            iosX64(),
            iosArm64(),
            iosSimulatorArm64()
        ).forEach { iosTarget ->
            iosTarget.binaries.framework {
                baseName = "ComposeApp"
                isStatic = true
            }
        }
    }
}
```

### 플러그인: AndroidApplicationConventionPlugin

```kotlin
import com.android.build.api.dsl.ApplicationExtension
import com.<company>.convention.configureKotlinAndroid
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class AndroidApplicationConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.application")
            }

            extensions.configure<ApplicationExtension> {
                namespace = "com.<company>.appname"

                defaultConfig {
                    applicationId = libs.findVersion("projectApplicationId").get().toString()
                    targetSdk = libs.findVersion("projectTargetSdkVersion").get().toString().toInt()
                    versionCode = libs.findVersion("projectVersionCode").get().toString().toInt()
                    versionName = libs.findVersion("projectVersionName").get().toString()
                }
                packaging {
                    resources {
                        excludes += "/META-INF/{AL2.0,LGPL2.1}"
                    }
                }
                buildTypes {
                    getByName("release") {
                        isMinifyEnabled = false
                    }
                }

                configureKotlinAndroid(this)
            }
        }
    }
}
```

### 플러그인: AndroidApplicationComposeConventionPlugin

```kotlin
import com.android.build.api.dsl.ApplicationExtension
import com.<company>.convention.configureAndroidCompose
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.getByType

class AndroidApplicationComposeConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.<company>.convention.android.application")
                apply("org.jetbrains.kotlin.plugin.compose")
            }

            val extension = extensions.getByType<ApplicationExtension>()
            configureAndroidCompose(extension)
        }
    }
}
```

### 플러그인: KmpLibraryConventionPlugin

Compose를 쓰지 않는 모든 KMP 모듈의 기본 플러그인이다. Gradle 9의 새 `com.android.kotlin.multiplatform.library` 플러그인을 사용한다.

```kotlin
import com.<company>.convention.configureKotlinMultiplatform
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies

class KmpLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.kotlin.multiplatform.library")
                apply("org.jetbrains.kotlin.multiplatform")
                apply("org.jetbrains.kotlin.plugin.serialization")
            }

            configureKotlinMultiplatform()

            dependencies {
                "commonMainImplementation"(libs.findLibrary("kotlinx-serialization-json").get())
                "commonTestImplementation"(libs.findLibrary("kotlin-test").get())
            }
        }
    }
}
```

### 플러그인: CmpLibraryConventionPlugin

`kmp.library`를 Compose Multiplatform으로 확장한다. 프리뷰를 활성화하기 위해 툴링용 `androidMainImplementation`을 추가한다.

```kotlin
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies

class CmpLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.<company>.convention.kmp.library")
                apply("org.jetbrains.kotlin.plugin.compose")
                apply("org.jetbrains.compose")
            }

            dependencies {
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-ui").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-foundation").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-material3").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-material-icons-core").get())

                // Android previews: KMP modules cannot use debugImplementation (no build type awareness).
                // Use androidMainImplementation instead.
                "androidMainImplementation"(libs.findLibrary("androidx-compose-ui-tooling").get())
            }
        }
    }
}
```

### 플러그인: CmpFeatureConventionPlugin

`cmp.library`를 프레젠테이션 레이어 의존성(Koin, Navigation, Lifecycle, SavedStateHandle)으로 확장한다. `:core:presentation`과 `:core:designsystem`에 자동으로 의존한다.

```kotlin
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies

class CmpFeatureConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.<company>.convention.cmp.library")
            }

            dependencies {
                "commonMainImplementation"(project(":core:presentation"))
                "commonMainImplementation"(project(":core:designsystem"))

                "commonMainImplementation"(platform(libs.findLibrary("koin-bom").get()))
                "androidMainImplementation"(platform(libs.findLibrary("koin-bom").get()))

                "commonMainImplementation"(libs.findLibrary("koin-compose").get())
                "commonMainImplementation"(libs.findLibrary("koin-compose-viewmodel").get())

                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-runtime").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-viewmodel").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-lifecycle-viewmodel").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-lifecycle-compose").get())

                "commonMainImplementation"(libs.findLibrary("jetbrains-lifecycle-viewmodel-savedstate").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-savedstate").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-bundle").get())
                "commonMainImplementation"(libs.findLibrary("jetbrains-compose-navigation").get())

                "androidMainImplementation"(libs.findLibrary("koin-android").get())
                "androidMainImplementation"(libs.findLibrary("koin-androidx-compose").get())
                "androidMainImplementation"(libs.findLibrary("koin-androidx-navigation").get())
                "androidMainImplementation"(libs.findLibrary("koin-core-viewmodel").get())
            }
        }
    }
}
```

### 플러그인: CmpApplicationConventionPlugin

`:composeApp` 모듈용이다. Compose, 모든 플랫폼 타깃, 직렬화를 포함해 KMP를 설정한다.

```kotlin
import com.<company>.convention.configureAndroidLibraryTarget
import com.<company>.convention.configureDesktopTarget
import com.<company>.convention.configureIosTargets
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.gradle.kotlin.dsl.dependencies
import org.jetbrains.kotlin.gradle.dsl.KotlinMultiplatformExtension

class CmpApplicationConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.kotlin.multiplatform.library")
                apply("org.jetbrains.kotlin.multiplatform")
                apply("org.jetbrains.compose")
                apply("org.jetbrains.kotlin.plugin.compose")
                apply("org.jetbrains.kotlin.plugin.serialization")
            }

            configureAndroidLibraryTarget()
            configureIosTargets()
            configureDesktopTarget()

            extensions.configure<KotlinMultiplatformExtension> {
                applyDefaultHierarchyTemplate()
            }

            dependencies {
                // Android previews workaround for KMP modules
                "androidMainImplementation"(libs.findLibrary("androidx-compose-ui-tooling").get())
            }
        }
    }
}
```

### 플러그인: RoomConventionPlugin

```kotlin
import androidx.room.gradle.RoomExtension
import com.<company>.convention.libs
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.gradle.kotlin.dsl.dependencies

class RoomConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.google.devtools.ksp")
                apply("androidx.room")
            }

            extensions.configure<RoomExtension> {
                schemaDirectory("$projectDir/schemas")
            }

            dependencies {
                "commonMainApi"(libs.findLibrary("androidx-room-runtime").get())
                "commonMainApi"(libs.findLibrary("sqlite-bundled").get())
                "kspAndroid"(libs.findLibrary("androidx-room-compiler").get())
                "kspIosSimulatorArm64"(libs.findLibrary("androidx-room-compiler").get())
                "kspIosArm64"(libs.findLibrary("androidx-room-compiler").get())
                "kspIosX64"(libs.findLibrary("androidx-room-compiler").get())
                "kspDesktop"(libs.findLibrary("androidx-room-compiler").get())
            }
        }
    }
}
```

### 플러그인: BuildKonfigConventionPlugin

```kotlin
import com.android.build.gradle.internal.cxx.configure.gradleLocalProperties
import com.codingfeline.buildkonfig.compiler.FieldSpec
import com.codingfeline.buildkonfig.gradle.BuildKonfigExtension
import com.<company>.convention.pathToPackageName
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class BuildKonfigConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.codingfeline.buildkonfig")
            }

            extensions.configure<BuildKonfigExtension> {
                packageName = target.pathToPackageName()
                defaultConfigs {
                    val apiKey = gradleLocalProperties(rootDir, rootProject.providers)
                        .getProperty("API_KEY")
                        ?: throw IllegalStateException(
                            "Missing API_KEY property in local.properties"
                        )
                    buildConfigField(FieldSpec.Type.STRING, "API_KEY", apiKey)
                }
            }
        }
    }
}
```

---

## Version Catalog 규칙

모든 버전, 의존성, 플러그인 참조는 `gradle/libs.versions.toml`에 저장한다. 빌드 파일에 버전을 하드코딩하지 마라.

**버전 항목으로 두는 프로젝트 설정**:
```toml
[versions]
projectApplicationId = "com.<company>.appname"
projectVersionName = "1.0"
projectMinSdkVersion = "26"
projectTargetSdkVersion = "36"
projectCompileSdkVersion = "36"
projectVersionCode = "1"
```

`[plugins]` 섹션에 `version = "unspecified"`로 두는 **Convention plugin ID**:
```toml
[plugins]
convention-kmp-library = { id = "com.<company>.convention.kmp.library", version = "unspecified" }
convention-cmp-library = { id = "com.<company>.convention.cmp.library", version = "unspecified" }
convention-cmp-feature = { id = "com.<company>.convention.cmp.feature", version = "unspecified" }
convention-cmp-application = { id = "com.<company>.convention.cmp.application", version = "unspecified" }
convention-android-application = { id = "com.<company>.convention.android.application", version = "unspecified" }
convention-android-application-compose = { id = "com.<company>.convention.android.application.compose", version = "unspecified" }
convention-buildkonfig = { id = "com.<company>.convention.buildkonfig", version = "unspecified" }
convention-room = { id = "com.<company>.convention.room", version = "unspecified" }
```

공통 그룹을 위한 **의존성 번들**:
```toml
[bundles]
koin-common = ["koin-core", "koin-compose", "koin-compose-viewmodel"]
ktor-common = ["ktor-client-core", "ktor-client-content-negotiation", "ktor-serialization-kotlinx-json", "ktor-client-auth", "ktor-client-logging"]
```

---

## 루트 수준 빌드 파일

### settings.gradle.kts
```kotlin
rootProject.name = "AppName"
enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS")

pluginManagement {
    includeBuild("build-logic")
    repositories {
        google {
            mavenContent {
                includeGroupAndSubgroups("androidx")
                includeGroupAndSubgroups("com.android")
                includeGroupAndSubgroups("com.google")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        google {
            mavenContent {
                includeGroupAndSubgroups("androidx")
                includeGroupAndSubgroups("com.android")
                includeGroupAndSubgroups("com.google")
            }
        }
        mavenCentral()
    }
}

include(":composeApp")
include(":androidApp")
include(":core:domain")
include(":core:data")
include(":core:presentation")
include(":core:designsystem")
// include feature modules...
```

### build.gradle.kts (루트)

루트 클래스로더에서 한 번만 로드되도록 모든 플러그인을 `apply false`로 선언한다:
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.android.library) apply false
    alias(libs.plugins.compose.multiplatform) apply false
    alias(libs.plugins.compose.compiler) apply false
    alias(libs.plugins.kotlin.multiplatform) apply false
    alias(libs.plugins.android.kotlin.multiplatform.library) apply false
    alias(libs.plugins.kotlin.serialization) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.room) apply false
    alias(libs.plugins.google.services) apply false
}
```

### gradle.properties
```properties
kotlin.code.style=official
kotlin.daemon.jvmargs=-Xmx3072M
org.gradle.jvmargs=-Xmx4096M -Dfile.encoding=UTF-8
org.gradle.configuration-cache=true
org.gradle.caching=true
android.nonTransitiveRClass=true
android.useAndroidX=true
kotlin.mpp.enableCInteropCommonization=true
```

---

## 모듈 빌드 파일 예시

convention plugin을 적용하면 개별 모듈 빌드 파일은 최소한으로 줄어든다:

### core/domain/build.gradle.kts (kmp.library)
```kotlin
plugins {
    alias(libs.plugins.convention.kmp.library)
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation(libs.kotlinx.coroutines.core)
            }
        }
    }
}
```

### core/presentation/build.gradle.kts (cmp.library)
```kotlin
plugins {
    alias(libs.plugins.convention.cmp.library)
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation(projects.core.domain)
                implementation(libs.bundles.koin.common)
                implementation(compose.components.resources)
            }
        }
    }
}
```

### feature/auth/presentation/build.gradle.kts (cmp.feature)
```kotlin
plugins {
    alias(libs.plugins.convention.cmp.feature)
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation(projects.feature.auth.domain)
                implementation(projects.core.domain)
                implementation(compose.components.resources)
                implementation(compose.components.uiToolingPreview)
            }
        }
    }
}
```

### feature/chat/data/build.gradle.kts (kmp.library + buildkonfig)
```kotlin
plugins {
    alias(libs.plugins.convention.kmp.library)
    alias(libs.plugins.convention.buildkonfig)
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation(projects.core.data)
                implementation(projects.core.domain)
                implementation(projects.feature.chat.domain)
                implementation(libs.bundles.ktor.common)
                implementation(libs.koin.core)
            }
        }
        androidMain {
            dependencies {
                implementation(libs.ktor.client.okhttp)
                implementation(libs.koin.android)
            }
        }
        iosMain {
            dependencies {
                implementation(libs.ktor.client.darwin)
            }
        }
    }
}
```

### feature/chat/database/build.gradle.kts (kmp.library + room)
```kotlin
plugins {
    alias(libs.plugins.convention.kmp.library)
    alias(libs.plugins.convention.room)
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation(projects.core.data)
            }
        }
    }
}
```

---

## 주요 라이브러리

| 관심사 | 라이브러리 |
|---|---|
| DI | Koin |
| 네트워킹 | Ktor Client |
| 로컬 DB | Room (KMP) |
| 환경설정 | DataStore |
| 내비게이션 | Compose Navigation (타입 안전, JetBrains) |
| 직렬화 | KotlinX Serialization (Ktor + Nav 라우트) |
| 이미지 로딩 | Coil |
| 로깅 | Kermit |
| 비동기 | Coroutines + Flow |
| 권한 | Moko Permissions |
| 적응형 레이아웃 | Material3 Adaptive (JetBrains) |
| 시크릿 | BuildKonfig (`local.properties`에서 읽는다) |
| 백그라운드 작업 | WorkManager (Android 전용) — **android-background** 스킬 참고 |
| 테스트 | `kotlin.test`, Turbine, AssertK, `kotlinx-coroutines-test` (모두 `commonTest`에) — **kmp-unit-testing** / **kmp-integration-testing** 참고 |
| UI 테스트 | `runComposeUiTest` (`org.jetbrains.compose.ui:ui-test`) — **kmp-ui-testing** 참고 |
| 커버리지 | Kover — **kmp-kover-setup** 참고 |

---

## 체크리스트: 새 feature 모듈 추가

- [ ] `:feature:<name>:domain`, `:feature:<name>:data`, `:feature:<name>:presentation` 모듈을 만든다
- [ ] domain과 data에는 `convention.kmp.library`를, presentation에는 `convention.cmp.feature`를 적용한다
- [ ] 모듈을 `settings.gradle.kts`에 추가한다
- [ ] 기능 간 의존성이 생기지 않았는지 확인한다
- [ ] 로직이 2개 이상의 기능에서 공유되면 적절한 `core` 하위 모듈로 추출한다
- [ ] 기능에 로컬 DB가 필요하면 `convention.kmp.library` + `convention.room`으로 `:feature:<name>:database`를 만든다
- [ ] `:composeApp`에서 모듈을 연결한다(의존성 + 내비게이션 + DI 모듈 추가)
