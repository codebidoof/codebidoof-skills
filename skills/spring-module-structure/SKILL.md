---
name: spring-module-structure
description: |
  모듈러 모놀리스(배포 가능한 앱 하나, 여러 비즈니스 모듈)로 구성된 Spring Boot Kotlin 백엔드의 모듈 레이아웃, 패키지 및 레이어 구조, 의존성 규칙, Gradle 컨벤션 플러그인, version catalog를 다룬다. 새 Spring Boot 프로젝트를 셋업할 때, 비즈니스 모듈을 추가할 때, 클래스나 패키지가 어디에 속하는지 결정할 때, 두 모듈이 서로 어떻게 통신할 수 있는지 결정할 때, 의존성을 추가할 때, build-logic, settings.gradle.kts, libs.versions.toml을 건드릴 때마다 이 스킬을 사용하라. 다음과 같은 문구에서 트리거하라: "프로젝트 설정해 줘", "모듈 추가해 줘", "새 비즈니스 모듈", "X는 어디에 둬야 해", "프로젝트 구조", "패키지 구조", "레이어", "컨벤션 플러그인", "build-logic", "버전 카탈로그", "libs.versions.toml", "의존성 추가해 줘", "스타터 추가해 줘", "멀티 모듈", "모듈러 모놀리스".
---

# Spring Boot 모듈 구조

## 핵심 철학

- **모듈러 모놀리스.** 배포 가능한 Spring Boot 앱 하나를 **비즈니스 역량**(`user`, `chat`, `notification`) 기준으로 Gradle 모듈로 나눈다. 기술 레이어 기준으로는 절대 나누지 않는다.
- **레이어는 각 모듈 안에 패키지로 존재한다.** 별도의 Gradle 모듈이 아니다: `api`, `service`, `domain`, `infra`.
- **비즈니스 모듈은 서로 절대 의존하지 않는다.** 공유하는 것은 `:common`뿐이며, 런타임에는 Spring application event를 통해 통신한다(**spring-service-layer** 참고).
- **각 모듈은 자신의 데이터를 소유한다.** 자체 Postgres 스키마와 자체 Flyway 마이그레이션을 가진다. 어떤 모듈도 다른 모듈의 테이블을 읽거나 쓰지 않는다.
- **`:app`은 조립만 한다.** `@SpringBootApplication` 클래스, 횡단 관심사 설정(security filter chain, `Clock`, async), `application.yml`, end-to-end 테스트를 담는다. 비즈니스 로직은 없다.

---

## 모듈 레이아웃

```
:app                 ← @SpringBootApplication, application*.yml, SecurityFilterChain, E2E tests
:common              ← Shared kernel: ID typealiases, cross-module events, base exceptions, shared api helpers
:user                ← Business module
:chat                ← Business module
:notification        ← Business module
build-logic/         ← Included build with convention plugins
gradle/libs.versions.toml
```

어떤 역량이 자체 데이터와 자체 어휘를 갖고, 원칙적으로 별도 팀이 소유할 수 있다면 새 비즈니스 모듈을 만들어라. 클래스 하나나 기술적 관심사를 위해 모듈을 만들지 마라. 두 모듈이 쓰는 헬퍼는 shared kernel(ID, 이벤트, 에러 계약)의 일부일 때만 `:common`으로 간다. 그렇지 않으면 각 모듈이 자체 복사본을 유지한다.

---

## 패키지 구조

모든 모듈은 자체 루트 패키지 `com.<company>.<app>.<module>`을 가진다. 두 모듈이 패키지를 공유하는 일은 절대 없다. 공유 패키지는 레이어 검사를 깨뜨리고 어떤 모듈이 클래스를 소유하는지 불분명하게 만든다.

```
com.<company>.<app>.chat
├── api                         ← Everything that receives input from outside the module
│   ├── controller/             ChatController
│   ├── dto/                    CreateChatRequest, ChatDto
│   ├── mapper/                 ChatDtoMappers.kt
│   ├── exception/              ChatExceptionHandler
│   ├── event/                  Listeners for other modules' events (UserEventListener)
│   └── websocket/              (if the module has one)
├── service/                    ChatService, ChatMessageService
├── domain
│   ├── model/                  Chat, ChatMessage, ChatParticipant
│   ├── exception/              ChatNotFoundException
│   ├── event/                  Module-internal events (MessageDeletedEvent)
│   └── repository/             ChatRepository, ChatMessageRepository (interfaces)
└── infra
    ├── database/
    │   ├── entity/             ChatEntity
    │   ├── repository/         SpringDataChatRepository, JpaChatRepository
    │   └── mapper/             ChatEntityMappers.kt
    ├── http/                   Third-party HTTP clients (HTTP interfaces + adapters)
    └── config/                 Module-specific @Configuration / @ConfigurationProperties
```

`:common`은 `com.<company>.<app>.common` 아래에서 같은 레이어 이름을 사용한다:

```
com.<company>.<app>.common
├── api/                        CommonExceptionHandler, requestUserId, ErrorCode
├── domain
│   ├── type/                   UserId, ChatId (typealiases)
│   ├── event/                  Cross-module events, one sealed interface per publishing module
│   └── exception/              Base exceptions (NotFoundException, ForbiddenException, ...)
└── infra/                      Shared infrastructure that every module needs
```

패키지 이름은 소문자이고, 가능하면 한 단어이며, `snake_case`는 절대 쓰지 않는다(`exception_handling`이 아니라 `exception`). 어디서나 단수형(`model`, `event`, `entity`)을 사용하라.

---

## 레이어 규칙

| 레이어 | 포함하는 것 | 의존할 수 있는 대상 |
|---|---|---|
| `domain` | 모델, 도메인 예외, 이벤트, repository 인터페이스 | Kotlin, `java.*`, `common.domain` 외에는 없음 |
| `service` | 비즈니스 로직, 트랜잭션, 이벤트 발행 | `domain` |
| `infra` | JPA Entity와 어댑터, HTTP 클라이언트, 외부 SDK | `domain` |
| `api` | Controller, DTO, 예외 핸들러, 이벤트 리스너, WebSocket | `service`, `domain` |

- `domain`은 Spring도 `jakarta.persistence`도 import하지 않는다. 순수 Kotlin이다.
- `service`는 `domain` 인터페이스에 의존하며, `infra` 클래스에는 절대 의존하지 않는다. `infra` 구현체는 Spring이 주입한다. 이것이 서비스를 페이크(fake)로 단위 테스트할 수 있게 해 주는 요소다(**spring-unit-testing** 참고).
- JPA Entity는 절대 `infra` 밖으로 나가지 않는다. HTTP 타입(`ResponseEntity`, `HttpStatus`, `ResponseStatusException`, servlet 타입)은 절대 `api` 밖에 나타나지 않는다.
- Controller는 절대 repository를 주입받지 않는다.

프로젝트가 커스텀 detekt 룰셋을 사용한다면 `LayerDependency`, `PersistenceTypeLeaksOutOfInfra`, `NoHttpTypesOutsideApiLayer`, `ControllerMustNotInjectRepository`가 이 규칙들을 강제한다. `LayerDependency`는 다음과 같이 설정하라:

```yaml
LayerDependency:
  active: true
  allowedDependencies:
    - 'domain ->'
    - 'service -> domain'
    - 'infra -> domain'
    - 'api -> service, domain'
  forbiddenPackages:
    - 'domain -> org.springframework, jakarta.persistence'
```

---

## 모듈 의존성 규칙

| 모듈 | 의존할 수 있는 대상 |
|---|---|
| `:common` | 프로젝트 내부의 어떤 것도 없음 |
| 비즈니스 모듈 | `:common`만 |
| `:app` | 모든 모듈 |

- 다른 모듈이 한 일에 반응해야 하는 모듈은 `common.domain.event`에 있는 그 모듈의 이벤트를 수신한다(**spring-service-layer** 참고).
- 다른 모듈이 소유한 데이터가 필요한 모듈은 이벤트로 채워지는 자체 읽기 복사본을 유지한다(`chat`이 `UserEvent.Verified`로부터 `ChatParticipant` 행을 유지하는 것처럼).
- 동기식 모듈 간 조회는 예외적인 경우다. 피할 수 없을 때는 `:common`에 작은 인터페이스(`interface UserLookup`)를 선언하고, 소유 모듈에서 구현하라. 비즈니스 모듈 사이에 Gradle 의존성을 절대 추가하지 마라.

---

## 런타임 기준선

- JDK 25 toolchain, Kotlin 2.3+(JVM 25 타깃에 필요), Spring Boot 4.x, Gradle 9.
- 가상 스레드를 사용하는 Spring MVC(블로킹): `application.yml`에 `spring.threads.virtual.enabled: true`. 요청 처리에 코루틴과 WebFlux를 쓰지 않는다.
- 가상 스레드를 쓰면 커넥션 풀이 병목(throttle)이 된다. `spring.datasource.hikari.maximum-pool-size`를 신중하게 정하고, 원격 호출을 기다리는 동안 풀링된 리소스를 절대 붙잡고 있지 마라.
- Postgres, 모듈당 스키마 하나(`user_service`, `chat_service`, ...), Flyway로 마이그레이션(**spring-persistence-jpa** 참고).
- `spring.jpa.open-in-view: false`.

---

## 컨벤션 플러그인 아키텍처

`build-logic`의 컨벤션 플러그인은 모듈 빌드 파일에서 반복되는 설정을 모두 제거한다. 모듈 빌드 파일에는 해당 모듈의 추가 의존성만 나열한다.

```
<app>.kotlin.jvm             ← Kotlin JVM, toolchain, compiler flags, JUnit 5 + AssertK
    └── <app>.spring.module  ← + kotlin-spring, Spring Boot BOM, Jackson Kotlin, depends on :common
        ├── <app>.spring.jpa ← + kotlin-jpa, allOpen for entities, Data JPA, Flyway, Postgres driver
        └── <app>.spring.application ← + Spring Boot plugin (bootJar), used by :app only
```

| 모듈 | 플러그인 |
|---|---|
| `:common` | `<app>.spring.module` |
| 데이터베이스가 있는 비즈니스 모듈 | `<app>.spring.module` + `<app>.spring.jpa` |
| 데이터베이스가 없는 비즈니스 모듈 | `<app>.spring.module` |
| `:app` | `<app>.spring.application` + `<app>.spring.jpa` |

Spring Boot BOM은 `io.spring.dependency-management` 플러그인이 아니라 Gradle `platform()`으로 적용한다. 그 플러그인은 관여할 이유가 없는 configuration까지 포함해 모든 configuration의 버전을 다시 쓴다(예를 들어 detekt가 내장한 Kotlin 컴파일러를 다운그레이드한다). `platform()`은 그것이 추가된 configuration에만 영향을 준다.

---

## Build-Logic 인프라

### build-logic/settings.gradle.kts

```kotlin
rootProject.name = "build-logic"

dependencyResolutionManagement {
    repositories {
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

### build-logic/convention/build.gradle.kts

```kotlin
plugins {
    `kotlin-dsl`
}

dependencies {
    compileOnly(libs.kotlin.gradlePlugin)
    compileOnly(libs.kotlin.allopen.gradlePlugin)
    compileOnly(libs.kotlin.noarg.gradlePlugin)
    compileOnly(libs.spring.boot.gradlePlugin)
}

kotlin {
    jvmToolchain(25)
}

gradlePlugin {
    plugins {
        register("kotlinJvm") {
            id = "<app>.kotlin.jvm"
            implementationClass = "KotlinJvmConventionPlugin"
        }
        register("springModule") {
            id = "<app>.spring.module"
            implementationClass = "SpringModuleConventionPlugin"
        }
        register("springJpa") {
            id = "<app>.spring.jpa"
            implementationClass = "SpringJpaConventionPlugin"
        }
        register("springApplication") {
            id = "<app>.spring.application"
            implementationClass = "SpringApplicationConventionPlugin"
        }
    }
}
```

### 헬퍼: ProjectExt.kt

```kotlin
import org.gradle.api.Project
import org.gradle.api.artifacts.VersionCatalog
import org.gradle.api.artifacts.VersionCatalogsExtension
import org.gradle.kotlin.dsl.getByType

val Project.libs: VersionCatalog
    get() = extensions.getByType<VersionCatalogsExtension>().named("libs")

fun VersionCatalog.library(alias: String) = findLibrary(alias).get()

fun VersionCatalog.version(alias: String) = findVersion(alias).get().requiredVersion
```

### 플러그인: KotlinJvmConventionPlugin

```kotlin
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.api.tasks.testing.Test
import org.gradle.kotlin.dsl.configure
import org.gradle.kotlin.dsl.dependencies
import org.gradle.kotlin.dsl.withType
import org.jetbrains.kotlin.gradle.dsl.KotlinJvmProjectExtension

class KotlinJvmConventionPlugin : Plugin<Project> {

    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("org.jetbrains.kotlin.jvm")

            extensions.configure<KotlinJvmProjectExtension> {
                jvmToolchain(libs.version("java").toInt())
                compilerOptions {
                    freeCompilerArgs.addAll(
                        "-Xjsr305=strict",
                        "-Xannotation-default-target=param-property",
                    )
                }
            }

            tasks.withType<Test>().configureEach {
                useJUnitPlatform()
            }

            dependencies {
                "testImplementation"(libs.library("junit-jupiter"))
                "testImplementation"(libs.library("assertk"))
                "testRuntimeOnly"(libs.library("junit-platform-launcher"))
            }
        }
    }
}
```

### 플러그인: SpringModuleConventionPlugin

```kotlin
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.dependencies
import org.gradle.kotlin.dsl.project

class SpringModuleConventionPlugin : Plugin<Project> {

    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("<app>.kotlin.jvm")
            pluginManager.apply("org.jetbrains.kotlin.plugin.spring")
            pluginManager.apply("java-library")

            pluginManager.withPlugin("java-test-fixtures") {
                dependencies {
                    "testFixturesImplementation"(platform(libs.library("spring-boot-bom")))
                }
            }

            dependencies {
                "implementation"(platform(libs.library("spring-boot-bom")))

                "implementation"(libs.library("kotlin-reflect"))
                "implementation"(libs.library("jackson-module-kotlin"))
                "implementation"(libs.library("spring-boot-starter"))

                if (path != ":common") {
                    "implementation"(project(":common"))
                    "testImplementation"(testFixtures(project(":common")))
                }
            }
        }
    }
}
```

`:common`은 자체 빌드 파일에서 `java-test-fixtures` 플러그인을 적용한다. 그 `src/testFixtures`에는 모든 모듈의 테스트가 공유하는 페이크(`MutableClock`, `RecordingEventPublisher`)가 있다.

### 플러그인: SpringJpaConventionPlugin

```kotlin
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure
import org.gradle.kotlin.dsl.dependencies
import org.jetbrains.kotlin.allopen.gradle.AllOpenExtension

class SpringJpaConventionPlugin : Plugin<Project> {

    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("org.jetbrains.kotlin.plugin.jpa")

            // Hibernate creates lazy proxies by subclassing, so entities must be open.
            extensions.configure<AllOpenExtension> {
                annotation("jakarta.persistence.Entity")
                annotation("jakarta.persistence.MappedSuperclass")
                annotation("jakarta.persistence.Embeddable")
            }

            dependencies {
                "implementation"(libs.library("spring-boot-starter-data-jpa"))
                "implementation"(libs.library("spring-boot-starter-flyway"))
                "implementation"(libs.library("flyway-database-postgresql"))
                "runtimeOnly"(libs.library("postgresql"))
            }
        }
    }
}
```

### 플러그인: SpringApplicationConventionPlugin

```kotlin
import org.gradle.api.Plugin
import org.gradle.api.Project

class SpringApplicationConventionPlugin : Plugin<Project> {

    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("<app>.spring.module")
            pluginManager.apply("org.springframework.boot")
        }
    }
}
```

비즈니스 모듈의 리소스(`db/migration/<module>`, 템플릿)는 해당 모듈들이 `:app`의 `implementation` 의존성이기 때문에 boot jar에 포함된다. 다른 모듈의 `src/main/resources`를 손으로 `bootJar`에 복사하지 마라.

---

## Version Catalog 컨벤션

모든 버전, 라이브러리, 플러그인은 `gradle/libs.versions.toml`에 둔다. `build-logic`을 포함해 어떤 `build.gradle.kts`에도 버전 문자열이 나타나지 않는다. Spring Boot BOM이 관리하는 라이브러리는 catalog에 버전을 두지 않는다. 무엇이든 추가하거나 버전을 올리기 전에 최신 안정 버전을 확인하라.

```toml
[versions]
java = "25"
kotlin = "2.3.0"
spring-boot = "4.0.0"
assertk = "0.28.1"

[libraries]
# Gradle plugin artifacts for build-logic
kotlin-gradlePlugin = { module = "org.jetbrains.kotlin:kotlin-gradle-plugin", version.ref = "kotlin" }
kotlin-allopen-gradlePlugin = { module = "org.jetbrains.kotlin:kotlin-allopen", version.ref = "kotlin" }
kotlin-noarg-gradlePlugin = { module = "org.jetbrains.kotlin:kotlin-noarg", version.ref = "kotlin" }
spring-boot-gradlePlugin = { module = "org.springframework.boot:spring-boot-gradle-plugin", version.ref = "spring-boot" }

# BOM
spring-boot-bom = { module = "org.springframework.boot:spring-boot-dependencies", version.ref = "spring-boot" }

# Spring Boot starters (versions from the BOM)
spring-boot-starter = { module = "org.springframework.boot:spring-boot-starter" }
spring-boot-starter-webmvc = { module = "org.springframework.boot:spring-boot-starter-webmvc" }
spring-boot-starter-validation = { module = "org.springframework.boot:spring-boot-starter-validation" }
spring-boot-starter-data-jpa = { module = "org.springframework.boot:spring-boot-starter-data-jpa" }
spring-boot-starter-flyway = { module = "org.springframework.boot:spring-boot-starter-flyway" }
spring-boot-starter-restclient = { module = "org.springframework.boot:spring-boot-starter-restclient" }
spring-boot-starter-security = { module = "org.springframework.boot:spring-boot-starter-security" }
spring-boot-starter-security-oauth2-resource-server = { module = "org.springframework.boot:spring-boot-starter-security-oauth2-resource-server" }

# Kotlin / Jackson 3
kotlin-reflect = { module = "org.jetbrains.kotlin:kotlin-reflect" }
jackson-module-kotlin = { module = "tools.jackson.module:jackson-module-kotlin" }

# Database
postgresql = { module = "org.postgresql:postgresql" }
flyway-database-postgresql = { module = "org.flywaydb:flyway-database-postgresql" }

# Test
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter" }
junit-platform-launcher = { module = "org.junit.platform:junit-platform-launcher" }
assertk = { module = "com.willowtreeapps.assertk:assertk-jvm", version.ref = "assertk" }
spring-boot-starter-test = { module = "org.springframework.boot:spring-boot-starter-test" }
spring-boot-starter-data-jpa-test = { module = "org.springframework.boot:spring-boot-starter-data-jpa-test" }
spring-boot-testcontainers = { module = "org.springframework.boot:spring-boot-testcontainers" }
testcontainers-postgresql = { module = "org.testcontainers:testcontainers-postgresql" }
testcontainers-junit-jupiter = { module = "org.testcontainers:testcontainers-junit-jupiter" }

[plugins]
kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }
kotlin-spring = { id = "org.jetbrains.kotlin.plugin.spring", version.ref = "kotlin" }
kotlin-jpa = { id = "org.jetbrains.kotlin.plugin.jpa", version.ref = "kotlin" }
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }

convention-kotlin-jvm = { id = "<app>.kotlin.jvm", version = "unspecified" }
convention-spring-module = { id = "<app>.spring.module", version = "unspecified" }
convention-spring-jpa = { id = "<app>.spring.jpa", version = "unspecified" }
convention-spring-application = { id = "<app>.spring.application", version = "unspecified" }
```

의존성을 추가할 때 중요한 Spring Boot 4 참고 사항:

- Starter가 모듈화되었다. `spring-boot-starter-web`은 이제 `spring-boot-starter-webmvc`다. Flyway에는 `spring-boot-starter-flyway`가 필요하다. `flyway-core`만 단독으로 두면 더 이상 자동 설정되지 않는다.
- 각 기술마다 대응하는 테스트 starter가 있다(`spring-boot-starter-webmvc-test`, `spring-boot-starter-data-jpa-test`, `spring-boot-starter-security-test`).
- Jackson 3가 기본이다: group `tools.jackson.*`, 패키지 `tools.jackson.*`. `jackson-annotations`만 `com.fasterxml.jackson.annotation`을 유지한다. Jackson 2 아티팩트를 절대 섞지 마라.
- Testcontainers 2는 모든 모듈 이름 앞에 `testcontainers-`를 붙이고, 컨테이너를 `org.testcontainers.<module>` 패키지로 옮긴다.

---

## 루트 레벨 빌드 파일

### settings.gradle.kts

```kotlin
pluginManagement {
    includeBuild("build-logic")
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}

enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS")

rootProject.name = "<app>"

include(":app")
include(":common")
include(":user")
include(":chat")
include(":notification")
```

Repository는 여기서 한 번만 선언한다. 모듈 빌드 파일은 `repositories {}`, `group`, `version`을 절대 선언하지 않는다.

### build.gradle.kts (루트)

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm) apply false
    alias(libs.plugins.kotlin.spring) apply false
    alias(libs.plugins.kotlin.jpa) apply false
    alias(libs.plugins.spring.boot) apply false
}

allprojects {
    group = "com.<company>"
    version = "0.0.1-SNAPSHOT"
}
```

### gradle.properties

```properties
org.gradle.jvmargs=-Xmx4096M -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
kotlin.code.style=official
```

---

## 모듈 빌드 파일 예시

### common/build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.convention.spring.module)
    `java-test-fixtures`
}

dependencies {
    implementation(libs.spring.boot.starter.webmvc)
    implementation(libs.spring.boot.starter.security)
}
```

### chat/build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.convention.spring.module)
    alias(libs.plugins.convention.spring.jpa)
}

dependencies {
    implementation(libs.spring.boot.starter.webmvc)
    implementation(libs.spring.boot.starter.validation)
    implementation(libs.spring.boot.starter.restclient)

    testImplementation(libs.spring.boot.starter.data.jpa.test)
    testImplementation(libs.spring.boot.testcontainers)
    testImplementation(libs.testcontainers.postgresql)
    testImplementation(libs.testcontainers.junit.jupiter)
}
```

### app/build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.convention.spring.application)
    alias(libs.plugins.convention.spring.jpa)
}

dependencies {
    implementation(projects.user)
    implementation(projects.chat)
    implementation(projects.notification)

    implementation(libs.spring.boot.starter.webmvc)
    implementation(libs.spring.boot.starter.security)
    implementation(libs.spring.boot.starter.security.oauth2.resource.server)

    testImplementation(libs.spring.boot.starter.test)
    testImplementation(libs.spring.boot.testcontainers)
    testImplementation(libs.testcontainers.postgresql)
    testImplementation(libs.testcontainers.junit.jupiter)
}
```

---

## 체크리스트: 새 비즈니스 모듈 추가

- [ ] `:<module>`을 만들고 `settings.gradle.kts`에 추가한다
- [ ] `convention.spring.module`을 적용하고, 데이터를 저장한다면 `convention.spring.jpa`도 적용한다
- [ ] `api`, `service`, `domain`, `infra` 패키지를 가진 루트 패키지 `com.<company>.<app>.<module>`
- [ ] 자체 Postgres 스키마 `<module>_service`와 `src/main/resources/db/migration/<module>`의 마이그레이션(**spring-persistence-jpa** 참고)
- [ ] 다른 비즈니스 모듈에 대한 Gradle 의존성 없음. 모듈 간 이벤트는 `common.domain.event`로 간다
- [ ] `:app`에 `implementation(projects.<module>)`을 추가한다
- [ ] 모듈에 public 라우트가 있다면 `:app`의 보안 설정에 추가한다(**spring-security** 참고)
- [ ] 모듈의 도메인 예외를 위한 모듈 레벨 예외 핸들러를 추가한다(**spring-api-layer** 참고)
