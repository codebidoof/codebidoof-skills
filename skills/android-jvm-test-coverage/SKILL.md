---
name: android-jvm-test-coverage
description: >-
  네이티브 Android Gradle 프로젝트의 모듈에 대해 JVM 단위 테스트 커버리지를 측정하고
  Android Studio 스타일의 리포트를 출력한다 — 모듈 합계와 패키지별,
  클래스별 Class/Method/Line/Branch 백분율. 사용자가 로컬 JVM 단위 테스트
  (`testDebugUnitTest` 또는 `test`로 실행되는 `src/test` 스위트)의 테스트 커버리지를 원하거나,
  "이 모듈/패키지/클래스의 커버리지는 얼마야", "X는 얼마나 잘 테스트돼 있어"라고 묻거나, Android
  Studio를 열지 않고 커버리지 리포트를 원하거나, Android Studio의 "Run with Coverage"가 주는 것과 같은 수치를
  명령줄에서 원할 때마다 이 스킬을 사용하라. Android 라이브러리/앱 모듈과 순수
  Kotlin/JVM 모듈 모두에서 동작한다. 이 스킬은 JVM 단위 테스트용이며, 디바이스에서 실행되는 계측
  (androidTest) 커버리지용이 **아니다**.
---

# Android JVM 단위 테스트 커버리지

Android Studio가 JVM 단위 테스트 실행에 대해 보여주는 커버리지 리포트 — 모듈
합계, 패키지별, 클래스별 Class / Method / Line / Branch 백분율 — 를
커밋된 빌드 파일을 전혀 수정하지 않고 명령줄에서 바로 만들어낸다.

## 동작 방식

`./gradlew testDebugUnitTest`는 그 자체로는 커버리지를 **전혀** 만들지 않는다. Gradle에는
내장 커버리지 엔진이 없다. 이 스킬은 Gradle
init 스크립트를 통해 런타임에 **JaCoCo**를 적용한다. JaCoCo는 일반적인
JVM 테스트 실행 중(디바이스 없음, `androidTest` 없음) 컴파일된 바이트코드를 프로세스 내에서 계측한다 — AGP의
`enableUnitTestCoverage`가 내부적으로 사용하는 것과 같은 엔진이다.

번들된 두 파일이 작업을 수행한다:

- `assets/jvm-coverage.init.gradle.kts` — `--init-script`로 적용된다. 이것은
  **비침습적**이다: 어떤 `build.gradle.kts`도 건드리지 않고 git diff도 만들지 않는다.
  각 모듈의 단위 테스트 태스크에 JaCoCo를 붙이고, JaCoCo XML 리포트를 내보내는 `jvmCoverage`
  태스크를 등록한다. 올바른 테스트 태스크를 자동으로 선택한다
  (Android 모듈에는 `testDebugUnitTest`, 순수 Kotlin/JVM 모듈에는 `test`).
- `scripts/render_coverage.py` — 그 XML을 파싱하여 Android Studio 스타일의
  표로 만든다.

## 항상 서브에이전트에서 실행하라

커버리지 실행은 모듈을 컴파일하고, 테스트를 실행하며, 어떤 수치가 나오기 전에
많은 양의 Gradle 출력을 내보낸다. 그 어떤 것도 메인
대화에 속하지 않는다. 따라서 **실행을 하나의 서브에이전트에 맡기고**, 완성된
커버리지 표만 반환하게 하라.

범용 서브에이전트 하나를 디스패치하고 다음을 전달하라:

- 모듈 Gradle 경로와 그에 대응하는 디렉터리(아래 표 참고),
- 이 스킬의 `assets/jvm-coverage.init.gradle.kts`와
  `scripts/render_coverage.py`의 절대 경로,
- 지시: 워크플로의 2–3단계를 실행한 다음, 렌더링된 표**만** 반환하라
  — 그리고 Gradle 실행이 실패하면, 대신 `BUILD FAILED` 블록을
  그대로 반환하라.

*이미* 서브에이전트 안에서 실행 중이라면, 단계를 직접 수행하라:
Claude Code에서 서브에이전트는 또 다른 서브에이전트를 디스패치할 수 없다.

## 결과 제시

렌더러의 출력이 **곧** 리포트다. 서브에이전트의 결과를
사용자에게 전달할 때, 렌더링된 표를 펜스 코드 블록 안에 **그대로** 재현하여
고정폭 열 정렬(`Class … Method … Line … Branch …` 레이아웃과
`n/a` 셀)이 "출력 형태" 아래에 보인 그대로 정확히 유지되도록 하라.

다음을 하지 **마라**:

- 표를 Markdown 표나 다른 어떤 레이아웃으로 재구성하는 것,
- 열 이름을 바꾸거나, 순서를 바꾸거나, 합치는 것,
- 사용자가 명시적으로 해석을 요청하지 않는 한 "key findings", "gaps", "what stands out" 분석
  섹션을 추가하는 것.

만들어진 수치 그대로 보고하라. 사용자가 분석을 원하면 요청할 것이다.

## 워크플로

`SKILL_DIR`을 이 스킬의 디렉터리라고 하자. 모든 Gradle 명령은 프로젝트
루트(`gradlew`가 있는 곳)에서 실행하라.

### 1. 모듈 식별

사용자가 지칭한 것을 Gradle 모듈 경로와 그 디렉터리에 매핑하라:

| Gradle 경로            | 디렉터리                   | 유형        |
|------------------------|----------------------------|-------------|
| `:core:domain`         | `core/domain`              | 순수 Kotlin |
| `:core:crypto`         | `core/crypto`              | Android lib |
| `:feature:auth:data`   | `feature/auth/data`        | Android lib |

(init 스크립트가 Android와 Kotlin의 차이를 자동으로 처리한다. 경로와
디렉터리만 있으면 된다.)

### 2. 커버리지 태스크 실행

```bash
./gradlew :core:crypto:jvmCoverage \
  --init-script "$SKILL_DIR/assets/jvm-coverage.init.gradle.kts"
```

XML은 `<module-dir>/build/reports/jvm-coverage/coverage.xml`에 생성된다.

한 번에 **모든** 모듈을 커버하려면, 태스크를 한정자 없이 실행하라 — Gradle이
그것을 등록한 각 서브프로젝트에서 호출한다:

```bash
./gradlew jvmCoverage \
  --init-script "$SKILL_DIR/assets/jvm-coverage.init.gradle.kts"
```

### 3. 리포트 렌더링

```bash
python3 "$SKILL_DIR/scripts/render_coverage.py" \
  core/crypto/build/reports/jvm-coverage/coverage.xml \
  --module :core:crypto
```

프로젝트 전체 실행이라면, 모듈의 XML마다 스크립트를 한 번씩 호출하라(각 모듈의
`build/reports/jvm-coverage/` 아래에 있는 `coverage.xml` 파일들을 순회하라).

클래스별 상세를 한 패키지에 집중하려면 `--package`를 추가하라(반복 가능). 모듈
합계는 여전히 모듈 전체를 반영한다:

```bash
python3 "$SKILL_DIR/scripts/render_coverage.py" \
  core/crypto/build/reports/jvm-coverage/coverage.xml \
  --module :core:crypto --package com.example.core.crypto.internal
```

## 출력 형태

```
MODULE :core:crypto  —  Class  90%  Method  82%  Line  78%  Branch  64%

  com.example.core.crypto
    Class  88%  Method  80%  Line  76%  Branch  61%
      AesGcm                            Class 100%  Method  90%  Line  85%  Branch  70%
      Sha256                            Class 100%  Method 100%  Line 100%  Branch n/a

  com.example.core.crypto.internal
    Class 100%  Method 100%  Line  95%  Branch  80%
      CharArrayUtf8                     Class 100%  Method 100%  Line  95%  Branch  80%
```

`n/a`는 JaCoCo가 해당 노드에 대해 그 종류의 카운터를 내보내지 않았음을 의미한다(예: 분기가
없는 클래스에는 Branch %가 없다). Android Studio가 그런 셀을 빈칸으로 두는 것과 정확히 같다.

## 참고

- **생성된 코드는 제외된다**. Android Studio가 "your
  code"로 취급하는 것과 일치시키기 위해서다: `R`/`BuildConfig`/`Manifest`, DI 팩토리, `di/` 패키지, Compose
  `ComposableSingletons`, `kotlinx.serialization` `$$serializer` 클래스. 프로젝트에 다른 규칙이 필요하면
  init 스크립트의 `coverageExcludes` 목록을 조정하라.
- **커버리지 행이 없는가?** 모듈에 실제로 `src/test` 스위트가 있는지 확인하라.
  `src/androidTest`만 있는 모듈은 JVM 단위 테스트가 없으므로 빈 리포트를 만든다 —
  이 스킬은 디바이스에서 실행되는 계측 테스트를 다루지 않는다.
- **Robolectric 모듈**(예: `unitTests.isIncludeAndroidResources =
  true`가 있는 모듈)은 변경 없이 동작한다 — 그 단위 테스트도 여전히 JVM에서 실행된다.
- init 스크립트와 XML은 git에서 무시되는 `build/` 아래에 있으므로, 스킬을
  실행해도 작업 트리가 더러워지지 않는다.
