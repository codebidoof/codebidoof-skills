---
name: android-jacoco-setup
description: >-
  Gradle 기반 Android 프로젝트에 JaCoCo 코드 커버리지를 설정한다 — jacoco
  플러그인을 적용하고, 그 도구 버전(Maven Central에서 새로 가져온)을 버전
  카탈로그에 고정하고, debug 빌드 타입에서 단위 테스트 + 계측 테스트 커버리지를
  활성화하여 AGP가 커버리지 리포트 태스크를 생성하게 한다. 프로젝트 구조에 맞춰 적응한다:
  프로젝트가 `build-logic`/`buildSrc`의 컨벤션 플러그인을 사용하면 그곳에
  전용 JaCoCo 컨벤션 플러그인을 추가하고, 컨벤션 플러그인이 없는 단일 모듈 프로젝트라면
  모듈의 `build.gradle(.kts)`를 직접 수정한다. 사용자가 "JaCoCo 설정해 줘",
  "코드 커버리지 구성해 줘", "Gradle에 커버리지 추가해 줘", "테스트 커버리지 리포트 활성화해 줘"를
  원하거나 `enableAndroidTestCoverage` / `enableUnitTestCoverage`를
  활성화하려 할 때마다 이 스킬을 사용하라.
  android-instrumentation-coverage 스킬은 필요할 때 커버리지를 설정하기 위해 이 스킬을
  상호 참조한다. 이 스킬은 빌드 파일을 **수정한다**(실제 설정을 커밋한다).
  비침습적이고 즉석에서 측정하는 JVM 커버리지라면 대신 android-jvm-test-coverage를 사용하라.
---

# Android JaCoCo 설정

Gradle Android 프로젝트에 실제로 커밋되는 JaCoCo 커버리지 설정을 추가한다.
읽기 전용 커버리지 스킬들과 달리, 이 스킬은 **빌드 파일을 수정한다** — 따라서 쓰기 전에
대상 모듈을 사용자와 확인하고, 프로젝트의 기존 구조에 맞는 가장 작은 변경을
하라.

`SKILL_DIR`을 이 스킬의 디렉터리라고 하자.

## 1단계 — 최신 JaCoCo 버전 가져오기

추측하지 말고 항상 현재 릴리스로 고정하라:

```bash
python3 "$SKILL_DIR/scripts/latest_jacoco_version.py"
```

이 명령은 Maven Central에서 최신 `org.jacoco:org.jacoco.core` 버전(예:
`0.8.13`)을 출력한다. 아래에서 그 값을 사용하라. 가져오기에 실패하면(오프라인) 오래된 버전을
하드코딩하지 말고 사용자에게 알리고 버전을 물어보라.

## 2단계 — 프로젝트 구조 감지

두 가지 설정 중 어느 것이 해당하는지 결정하라:

- **컨벤션 플러그인 프로젝트** — 컨벤션 플러그인을 가진 포함된 빌드가 있다:
  `build.gradle.kts`에 `gradlePlugin { plugins { register(...) } }` 블록이 있고
  `*ConventionPlugin.kt` 소스가 있는 `build-logic/`(또는 `buildSrc/`) 모듈.
  `settings.gradle.kts`에서 `includeBuild("build-logic")`를 확인하고
  `build-logic/src/main/kotlin/*.kt`를 나열하라.
- **단일 모듈 프로젝트** — 컨벤션 플러그인이 없다. 커버리지 설정은 모듈의
  `build.gradle(.kts)`에 바로 들어간다.

## 3a단계 — 컨벤션 플러그인 프로젝트

프로젝트의 기존 명명 방식을 따라 JaCoCo를 별도의 컨벤션 플러그인으로 추가하라.

1. **버전 카탈로그 항목을 추가한다.** 카탈로그(보통
   `gradle/libs.versions.toml`)의 `[versions]` 아래에 다음을 추가하라:
   ```toml
   jacoco = "<latest-from-step-1>"
   ```

2. **컨벤션 플러그인을 만든다.** `assets/JacocoConventionPlugin.kt`를
   컨벤션 플러그인 소스 디렉터리(예: `build-logic/src/main/kotlin/`)에 복사하라. 이 플러그인은
   `jacoco` 플러그인을 적용하고, `libs.versions.jacoco`에서 `toolVersion`을 고정하며,
   Android 라이브러리/애플리케이션 모듈의 `debug`에서 `enableUnitTestCoverage` + `enableAndroidTestCoverage`를
   활성화한다. 복사하기 전에 읽어라 — 프로젝트의 컨벤션
   플러그인이 다른 버전 카탈로그 접근자 헬퍼를 사용한다면 그에 맞춰라.

3. **플러그인 id를 등록한다**, 기존 네임스페이스 접두사에 맞춰서. 형제
   플러그인들의 `id = "..."` 줄을 읽어 프로젝트의 접두사(아래에서는
   `<prefix>`로 표시, 예: `myapp.`)를 찾은 다음,
   `build-logic/build.gradle.kts`의 `gradlePlugin { plugins { } }` 블록에 추가하라:
   ```kotlin
   register("jacoco") {
       id = "<prefix>.jacoco"
       implementationClass = "JacocoConventionPlugin"
   }
   ```

4. **대상 모듈에 적용한다.** 각 모듈의 `plugins { }`에, 이미 사용 중인
   컨벤션 플러그인들과 함께 id를 추가하라:
   ```kotlin
   plugins {
       id("<prefix>.android.library")
       id("<prefix>.jacoco")
   }
   ```

## 3b단계 — 단일 모듈 프로젝트 (컨벤션 플러그인 없음)

모듈의 `build.gradle.kts`를 직접 수정하라.

1. **버전 카탈로그.** 프로젝트에 `libs.versions.toml`이 있다면,
   `[versions]` 아래에 `jacoco = "<latest>"`를 추가하고
   `libs.versions.jacoco.get()`으로 참조하라. 정말로 카탈로그가 없다면, 버전
   문자열을 인라인으로 넣어라(그리고 카탈로그가 더 관례적인 위치라는 점을 언급하라).

2. 모듈의 `build.gradle.kts`에서 **적용하고 설정한다**:
   ```kotlin
   plugins {
       // ...existing plugins...
       jacoco
   }

   jacoco {
       toolVersion = libs.versions.jacoco.get()
   }

   android {
       buildTypes {
           debug {
               enableUnitTestCoverage = true
               enableAndroidTestCoverage = true
           }
       }
   }
   ```
   순수 Kotlin/JVM 단일 모듈(`android {}` 없음)이라면 `jacoco`만 적용하고
   `toolVersion`을 설정하라. `enable*Coverage` 플래그는 AGP 전용이다.

## 4단계 — 설정이 컴파일되고 연결되는지 검증

빌드가 여전히 구성되고 이제 커버리지 태스크가 존재하는지 확인하라:

```bash
./gradlew :module:tasks --all 2>/dev/null | grep -iE "coverage"
```

플래그를 활성화한 뒤에는 AGP 커버리지 리포트 태스크(예:
`createDebugAndroidTestCoverageReport` / `createDebugUnitTestCoverageReport`,
AGP 버전에 따라 다름)가 보여야 한다. 구성이 실패한다면 수정이 잘못된 것이다 — 성공을 보고하기 전에
고쳐라.

이 프로젝트에 검증 게이트(예: `/verify` 명령)가 있다면, 변경이 완료되었다고
선언하기 전에 실행하라.

## 참고

- **범위:** 이 설정은 단위 테스트와 계측 테스트 커버리지를 모두 활성화한다.
  사용자가 하나만 원한다면 다른 플래그를 빼라(그리고 알려라). 커밋된 설정이 전혀
  필요 없는 비침습적 JVM 전용 커버리지라면
  `android-jvm-test-coverage`를 안내하라.
- **설정을 중복하지 마라:** 모듈이 이미 jacoco 컨벤션 플러그인을 적용하고 있거나
  플래그가 설정되어 있다면, 두 번 추가하지 말고 이미 설정되어 있다고
  보고하라.
- **상호 참조:** `android-instrumentation-coverage`는 아직 설정되지 않은 모듈에서
  커버리지를 활성화하기 위해 이 스킬을 호출한 뒤, 자신의 실행을 재개한다.
