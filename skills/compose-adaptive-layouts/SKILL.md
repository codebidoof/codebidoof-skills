---
name: compose-adaptive-layouts
description: |
  기기 구성에 따라 구조적으로 다른 UI를 위한 Compose Multiplatform 적응형 레이아웃 — DeviceConfiguration enum, when(configuration) 분기, 슬롯 기반 적응형 레이아웃 Composable, 화면 간 패턴 분석, Figma 목업 해석. Android, KMP, Compose Desktop에서 동작한다. Composable 트리 구조 자체가 기기 구성에 따라 바뀌어야 할 때 언제든 이 스킬을 사용한다 — 요소가 재배치될 때(Column에서 Row로), 요소가 완전히 나타나거나 사라질 때, 또는 컨테이너 래핑이 바뀔 때(전체 화면에서 가운데 정렬된 카드로). fillMaxWidth(), widthIn(max = ...), Modifier.weight(), 또는 반응형 패딩으로 달성할 수 있는 반응형 크기 조정에는 이 스킬을 사용하지 마라. 다음과 같은 문구에서 트리거한다: "적응형 레이아웃", "태블릿 레이아웃", "데스크톱 레이아웃", "가로 모드 레이아웃", "화면 크기별로 다른 레이아웃", "윈도우 크기 클래스", "DeviceConfiguration", "태블릿에서 나란히 배치", "가로 모드에 맞게 재배치", "반응형 화면 구조", "멀티 폼 팩터", "태블릿에서 가운데 정렬된 카드", "구조적 UI 차이", "적응형 컴포저블", "태블릿에서 화면이 다르게 보임", "Compose Multiplatform 반응형".
---

# Compose 적응형 레이아웃

## 범위 — 이 스킬이 적용되는 경우

이 스킬은 Composable 트리 구조가 기기 구성에 따라 근본적으로 다를 때**만** 적용된다. 같은 Composable 계층이 모든 크기에서 치수, 간격, 패딩만 바뀐 채로 동작한다면 적용되지 **않는다**.

**세 가지 트리거 조건 — 최소 하나는 참이어야 한다:**

1. **요소 재배치** — 레이아웃 방향이 바뀐다(세로 스택 → 가로 행, 또는 그 반대)
2. **요소가 나타나거나 사라짐** — 어떤 컴포넌트가 한 구성에는 존재하지만 다른 구성에는 없다(예: 데스크톱에만 있는 사이드바, 가로 모드에서 숨겨지는 로고)
3. **컨테이너 래핑 변경** — 같은 콘텐츠가 근본적으로 다른 컨테이너에 놓인다(모바일의 풀블리드 surface → 태블릿의 가운데 정렬된 카드)

**이 중 어느 것도 참이 아니라면 적응형 레이아웃을 만들지 마라.** 대신 동적 modifier를 사용하라.

컴포넌트 수준 규칙(파라미터 설계, 프리뷰, 크기 조정)은 **android-compose-components**를 참고하라. 화면 수준 아키텍처(상태 소유, 리컴포지션, 부수 효과)는 **android-compose-architecture**를 참고하라.

### 이 화면에 적응형 레이아웃이 필요한가?

```kotlin
// ✗ Does NOT need an adaptive layout — same hierarchy, just constrained width
// Use dynamic modifiers instead
@Composable
fun SettingsScreen(state: SettingsState) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .widthIn(max = 600.dp)  // centers naturally on wide screens
            .padding(horizontal = 16.dp)
    ) {
        SettingsHeader(state.userName)
        SettingsList(state.items)
    }
}
```

```kotlin
// ✓ DOES need an adaptive layout — structure changes fundamentally
// Mobile: full-bleed vertical form
// Landscape: logo left, form right in a Row
// Tablet/Desktop: centered card with max width
@Composable
fun LoginScreen(state: LoginState, onAction: (LoginAction) -> Unit) {
    AdaptiveFormLayout(
        logo = { AppLogo() },
        formContent = {
            EmailField(state.email, onAction)
            PasswordField(state.password, onAction)
            LoginButton(state.isLoading, onAction)
        }
    )
}
```

---

## DeviceConfiguration 유틸리티

모든 적응형 레이아웃은 현재 창을 다섯 가지 범주 중 하나로 분류하는 `DeviceConfiguration` enum에 의존한다. 이 유틸리티는 `core/presentation` 모듈(또는 그에 상응하는 `commonMain` 소스 세트)에 둔다.

**만들기 전에 프로젝트를 검색하라:**

```
grep -r "DeviceConfiguration" --include="*.kt"
grep -r "currentDeviceConfiguration" --include="*.kt"
```

존재하지 않으면 만들어라. 존재하면 기존 것을 사용하라.

### 참조 구현

```kotlin
package <project>.core.presentation.util

import androidx.compose.material3.adaptive.currentWindowAdaptiveInfo
import androidx.compose.runtime.Composable
import androidx.window.core.layout.WindowSizeClass
import androidx.window.core.layout.WindowSizeClass.Companion.HEIGHT_DP_EXPANDED_LOWER_BOUND
import androidx.window.core.layout.WindowSizeClass.Companion.HEIGHT_DP_MEDIUM_LOWER_BOUND
import androidx.window.core.layout.WindowSizeClass.Companion.WIDTH_DP_EXPANDED_LOWER_BOUND
import androidx.window.core.layout.WindowSizeClass.Companion.WIDTH_DP_MEDIUM_LOWER_BOUND

@Composable
fun currentDeviceConfiguration(): DeviceConfiguration {
    val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
    return DeviceConfiguration.fromWindowSizeClass(windowSizeClass)
}

enum class DeviceConfiguration {
    MOBILE_PORTRAIT,
    MOBILE_LANDSCAPE,
    TABLET_PORTRAIT,
    TABLET_LANDSCAPE,
    DESKTOP;

    val isMobile: Boolean
        get() = this in listOf(MOBILE_PORTRAIT, MOBILE_LANDSCAPE)

    val isWideScreen: Boolean
        get() = this in listOf(TABLET_LANDSCAPE, DESKTOP)

    companion object {
        fun fromWindowSizeClass(windowSizeClass: WindowSizeClass): DeviceConfiguration {
            return with(windowSizeClass) {
                when {
                    minWidthDp < WIDTH_DP_MEDIUM_LOWER_BOUND &&
                            minHeightDp >= HEIGHT_DP_MEDIUM_LOWER_BOUND -> MOBILE_PORTRAIT
                    minWidthDp >= WIDTH_DP_EXPANDED_LOWER_BOUND &&
                            minHeightDp < HEIGHT_DP_MEDIUM_LOWER_BOUND -> MOBILE_LANDSCAPE
                    minWidthDp in WIDTH_DP_MEDIUM_LOWER_BOUND..WIDTH_DP_EXPANDED_LOWER_BOUND &&
                            minHeightDp >= HEIGHT_DP_EXPANDED_LOWER_BOUND -> TABLET_PORTRAIT
                    minWidthDp >= WIDTH_DP_EXPANDED_LOWER_BOUND &&
                            minHeightDp in HEIGHT_DP_MEDIUM_LOWER_BOUND..HEIGHT_DP_EXPANDED_LOWER_BOUND -> TABLET_LANDSCAPE
                    else -> DESKTOP
                }
            }
        }
    }
}
```

### 필요한 의존성

**android-version-catalog** 스킬을 통해 다음을 추가하라:

- `androidx.compose.material3:material3-adaptive` — `currentWindowAdaptiveInfo()`를 제공한다
- `androidx.window:window-core` — `WindowSizeClass`를 제공한다

이들은 `core:presentation` 모듈의 `commonMain` 의존성에 들어간다. `core:designsystem`이 `core:presentation`에 의존한다면 이 타입들은 이미 접근 가능하다.

---

## 생성 전: 화면 간 패턴 분석

**새 적응형 레이아웃을 만들기 전에 항상 프로젝트에서 기존 레이아웃을 검색하라.**

```
grep -r "currentDeviceConfiguration" --include="*.kt" -l
grep -r "DeviceConfiguration" --include="*.kt" -l
```

각 결과를 확인하고 그 구조 패턴을 필요한 것과 비교하라:

| 패턴 요소 | 비교할 것 |
|----------------|----------------|
| **컨테이너 타입** | 풀블리드 surface vs 가운데 정렬된 카드 vs 분할 창 |
| **재배치** | 세로에서 가로로 vs 쌓기에서 나란히 배치로 |
| **슬롯 구조** | 헤더 + 콘텐츠 vs 사이드바 + 메인 vs 폼 + 액션 |
| **변형 그룹화** | 어떤 DeviceConfiguration 값들이 분기를 공유하는지 |

**결정:**
- 기존 레이아웃이 일치하면 → **재사용하라**
- 기존 레이아웃이 비슷하지만 슬롯 하나가 더 필요하면 → 선택적 파라미터로 **확장하라**
- 일치하는 것이 없으면 → **새 레이아웃을 만들어라**

Figma 목업이 제공되면 현재 화면만이 아니라 **프로젝트의 모든 화면**에 걸쳐 변형 구조를 비교하라. 세 화면이 모두 "모바일에서는 풀블리드, 태블릿에서는 가운데 정렬된 카드"를 사용한다면 하나의 공유 레이아웃으로 추출하라.

---

## 배치와 네이밍

적응형 레이아웃 Composable은 항상 다음 위치에 둔다:

```
core/designsystem/src/commonMain/kotlin/<package>/core/designsystem/components/layouts/
```

이 패키지가 없으면 만들어라.

### 네이밍 규칙

1. **프로젝트 접두사를 파악하라** — designsystem 모듈의 기존 Composable에서 공통 접두사(예: `Chirp`, `App`, `Note`)를 찾아라. 같은 접두사를 사용하라.
2. **패턴을 따르라:** `<Prefix>Adaptive<Purpose>Layout`

| 용도 | 예시 이름 |
|---------|-------------|
| 폼(로그인, 회원가입, 입력) | `ChirpAdaptiveFormLayout` |
| 결과(성공, 확인) | `AppAdaptiveResultLayout` |
| 상세(아이템 상세, 프로필) | `NoteAdaptiveDetailLayout` |
| 분할(목록 + 상세) | `AppAdaptiveSplitLayout` |

일회성 적응형 레이아웃(단일 화면에만 고유한 것)은 구조를 정말로 일반화할 수 없을 때 허용되지만, 그래도 designsystem의 layouts 패키지에 둔다.

---

## 적응형 레이아웃 구조 패턴

### 핵심 형태

모든 적응형 레이아웃은 다음 구조를 따른다:

```kotlin
@Composable
fun <Prefix>Adaptive<Purpose>Layout(
    // Slot parameters — flexible by context
    modifier: Modifier = Modifier,
    content: @Composable ColumnScope.() -> Unit  // or RowScope, BoxScope, plain () -> Unit
) {
    val configuration = currentDeviceConfiguration()

    when (configuration) {
        DeviceConfiguration.MOBILE_PORTRAIT -> { /* vertical, full-bleed */ }
        DeviceConfiguration.MOBILE_LANDSCAPE -> { /* horizontal split or compact */ }
        DeviceConfiguration.TABLET_PORTRAIT -> { /* centered card or split */ }
        DeviceConfiguration.TABLET_LANDSCAPE -> { /* wide layout, side-by-side */ }
        DeviceConfiguration.DESKTOP -> { /* max-width constrained, centered */ }
    }
}
```

### 핵심 규칙

1. **5개 변형을 모두 처리한다** — `when`은 완전해야 한다. 같은 구조를 공유하는 변형은 그룹으로 묶어라:

```kotlin
// ✓ Good — group variants with identical structure
when (configuration) {
    DeviceConfiguration.MOBILE_PORTRAIT -> { /* full-bleed surface */ }
    DeviceConfiguration.MOBILE_LANDSCAPE -> { /* row: side content + form */ }
    DeviceConfiguration.TABLET_PORTRAIT,
    DeviceConfiguration.TABLET_LANDSCAPE,
    DeviceConfiguration.DESKTOP -> { /* centered card */ }
}
```

2. **각 분기는 서로 다른 트리를 구성한다** — 분기들이 패딩이나 너비만 다르다면 이것은 적응형 레이아웃이어서는 안 된다:

```kotlin
// ✗ Bad — only padding differs, use responsive modifiers instead
when (configuration) {
    DeviceConfiguration.MOBILE_PORTRAIT -> {
        Column(modifier = Modifier.padding(16.dp)) { content() }
    }
    DeviceConfiguration.TABLET_PORTRAIT,
    DeviceConfiguration.TABLET_LANDSCAPE,
    DeviceConfiguration.DESKTOP -> {
        Column(modifier = Modifier.padding(32.dp)) { content() }
    }
}
```

3. **슬롯 API는 레이아웃 맥락에 맞춘다** — 분기가 콘텐츠로 하는 일에 맞는 scope를 사용하라:
   - 콘텐츠가 항상 세로로 배치될 때는 `ColumnScope.() -> Unit`
   - 콘텐츠가 항상 가로로 배치될 때는 `RowScope.() -> Unit`
   - 콘텐츠가 쌓이거나 겹칠 때는 `BoxScope.() -> Unit`
   - 분기마다 다른 레이아웃 방향을 사용할 때는 `@Composable () -> Unit`

4. **적응형 레이아웃은 상태를 소유하지 않는다** — 순수한 구조 컨테이너다. 상태는 레이아웃을 호출하는 Screen Composable을 거쳐 ViewModel에서 온다. **android-compose-architecture**를 참고하라.

### 전체 예: 적응형 폼 레이아웃

```kotlin
@Composable
fun AppAdaptiveFormLayout(
    headerText: String,
    errorText: String? = null,
    logo: @Composable () -> Unit,
    modifier: Modifier = Modifier,
    formContent: @Composable ColumnScope.() -> Unit
) {
    val configuration = currentDeviceConfiguration()

    when (configuration) {
        DeviceConfiguration.MOBILE_PORTRAIT -> {
            // Full-bleed: logo on background, form in rounded surface
            Surface(color = MaterialTheme.colorScheme.background) {
                Column(
                    modifier = modifier.fillMaxSize(),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Spacer(modifier = Modifier.height(32.dp))
                    logo()
                    Spacer(modifier = Modifier.height(32.dp))
                    Surface(
                        color = MaterialTheme.colorScheme.surface,
                        shape = RoundedCornerShape(topStart = 20.dp, topEnd = 20.dp),
                        modifier = Modifier
                            .weight(1f)
                            .fillMaxWidth()
                    ) {
                        Column(
                            modifier = Modifier
                                .padding(horizontal = 16.dp)
                                .verticalScroll(rememberScrollState())
                        ) {
                            Spacer(modifier = Modifier.height(24.dp))
                            HeaderSection(headerText, errorText)
                            Spacer(modifier = Modifier.height(24.dp))
                            formContent()
                        }
                    }
                }
            }
        }
        DeviceConfiguration.MOBILE_LANDSCAPE -> {
            // Side-by-side: logo + header left, form right
            Row(
                modifier = modifier
                    .fillMaxSize()
                    .padding(16.dp),
                horizontalArrangement = Arrangement.spacedBy(16.dp)
            ) {
                Column(
                    modifier = Modifier.weight(1f),
                    verticalArrangement = Arrangement.spacedBy(24.dp)
                ) {
                    logo()
                    HeaderSection(headerText, errorText, textAlign = TextAlign.Start)
                }
                Surface(
                    color = MaterialTheme.colorScheme.surface,
                    shape = RoundedCornerShape(20.dp),
                    modifier = Modifier.weight(1f)
                ) {
                    Column(
                        modifier = Modifier
                            .padding(16.dp)
                            .verticalScroll(rememberScrollState())
                    ) {
                        formContent()
                    }
                }
            }
        }
        DeviceConfiguration.TABLET_PORTRAIT,
        DeviceConfiguration.TABLET_LANDSCAPE,
        DeviceConfiguration.DESKTOP -> {
            // Centered card: logo above, form in constrained card
            Column(
                modifier = modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.background)
                    .padding(top = 32.dp),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.spacedBy(32.dp)
            ) {
                logo()
                Column(
                    modifier = Modifier
                        .widthIn(max = 480.dp)
                        .fillMaxWidth()
                        .clip(RoundedCornerShape(32.dp))
                        .background(MaterialTheme.colorScheme.surface)
                        .padding(horizontal = 24.dp, vertical = 32.dp),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    HeaderSection(headerText, errorText)
                    formContent()
                }
            }
        }
    }
}
```

### 더 간단한 예: 적응형 결과 레이아웃

```kotlin
@Composable
fun AppAdaptiveResultLayout(
    logo: @Composable () -> Unit,
    modifier: Modifier = Modifier,
    content: @Composable ColumnScope.() -> Unit
) {
    val configuration = currentDeviceConfiguration()

    when (configuration) {
        DeviceConfiguration.MOBILE_PORTRAIT -> {
            // Full-bleed surface with logo header
            Surface(color = MaterialTheme.colorScheme.background, modifier = modifier) {
                Column(
                    modifier = Modifier.fillMaxSize(),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Spacer(modifier = Modifier.height(32.dp))
                    logo()
                    Spacer(modifier = Modifier.height(32.dp))
                    Surface(
                        color = MaterialTheme.colorScheme.surface,
                        shape = RoundedCornerShape(topStart = 20.dp, topEnd = 20.dp),
                        modifier = Modifier.weight(1f).fillMaxWidth()
                    ) {
                        Column(
                            modifier = Modifier
                                .padding(horizontal = 16.dp)
                                .verticalScroll(rememberScrollState())
                        ) {
                            content()
                        }
                    }
                }
            }
        }
        DeviceConfiguration.MOBILE_LANDSCAPE -> {
            // Centered card, no logo (save vertical space)
            Column(
                modifier = modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.background),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                Column(
                    modifier = Modifier
                        .widthIn(max = 480.dp)
                        .fillMaxWidth()
                        .clip(RoundedCornerShape(32.dp))
                        .background(MaterialTheme.colorScheme.surface)
                        .padding(24.dp)
                        .verticalScroll(rememberScrollState()),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    content()
                }
            }
        }
        DeviceConfiguration.TABLET_PORTRAIT,
        DeviceConfiguration.TABLET_LANDSCAPE,
        DeviceConfiguration.DESKTOP -> {
            // Centered card with logo above
            Column(
                modifier = modifier
                    .fillMaxSize()
                    .background(MaterialTheme.colorScheme.background)
                    .padding(top = 32.dp),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.spacedBy(32.dp)
            ) {
                logo()
                Column(
                    modifier = Modifier
                        .widthIn(max = 480.dp)
                        .fillMaxWidth()
                        .clip(RoundedCornerShape(32.dp))
                        .background(MaterialTheme.colorScheme.surface)
                        .padding(24.dp)
                        .verticalScroll(rememberScrollState()),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    content()
                }
            }
        }
    }
}
```

---

## Window Insets

다음 두 조건이 모두 참일 때**만** 적응형 레이아웃에서 window insets를 처리하라:

1. 레이아웃이 **scaffold와 유사하다** — 하위 컴포넌트가 아니라 화면 전체 콘텐츠를 감싼다
2. 루트 수준 Composable이 **이미 insets를 처리하고 있지 않다**(`contentWindowInsets`가 있는 `Scaffold`가 없고, 상위에 `consumeWindowInsets`가 없다)

**insets 처리를 추가하기 전에 확인하라:**
- Activity가 `enableEdgeToEdge()`를 호출하는가?
- 부모 `Scaffold`나 Composable이 이미 insets를 소비하는가?

레이아웃이 insets를 처리해야 한다면:

```kotlin
// Handle insets when the adaptive layout is the outermost container
DeviceConfiguration.MOBILE_PORTRAIT -> {
    Surface(
        modifier = modifier
            .consumeWindowInsets(WindowInsets.navigationBars)
            .consumeWindowInsets(WindowInsets.displayCutout)
    ) {
        // ...
    }
}
```

부모가 이미 insets를 처리한다면 적응형 레이아웃에서 이를 중복 소비하지 **마라**.

---

## Figma 목업 작업

MCP를 통해 Figma 목업이 제공되면, 결정하기 전에 같은 화면의 **모든 기기 변형 프레임**을 검토하라.

### 구조적 차이(→ 적응형 레이아웃을 만든다)

- 변형마다 요소가 **다른 순서**로 나타난다
- 컴포넌트가 **한 변형에는 존재하지만 다른 변형에는 없다**(예: 데스크톱에만 있는 사이드바)
- **레이아웃 방향이 바뀐다**(모바일의 Column → 태블릿의 Row)
- 콘텐츠가 **다른 컨테이너**에 놓인다(모바일의 풀블리드 surface → 태블릿의 elevated 카드)

### 반응형 차이(→ 동적 modifier를 사용한다. 이 스킬이 아니다)

- 같은 요소가 같은 순서로 있고, 단지 더 넓거나 좁을 뿐이다
- 패딩, 마진, 간격 값만 바뀐다
- 텍스트 크기나 아이콘 크기가 다르다
- 넓은 화면에서 목록이 더 많은 열을 보여주지만 아이템 Composable은 같다

### 분석 절차

Figma 목업을 검토할 때:

1. 화면의 **모든 변형 프레임을 나열하라**(모바일, 태블릿, 데스크톱)
2. 각 변형에 대해 위에서 아래로 **Composable 계층을 추적하라**
3. **계층을 비교하라** — 트리 모양이 다르면 적응형 레이아웃이 필요하다
4. **다른 화면을 확인하라** — 같은 구조 패턴을 공유하는 화면이 있는가? 그렇다면 그 모두를 위한 레이아웃 하나를 설계하라
5. 계층이 동일하고 크기/간격만 바뀐다면 → `widthIn(max = ...)`, `fillMaxWidth()`, 반응형 패딩을 사용하라

---

## 의존성 설정

`libs.versions.toml`에 필요하다(**android-version-catalog** 스킬을 사용해 최신 버전을 조회하고 추가하라):

```toml
[versions]
material3Adaptive = "<latest>"
windowCore = "<latest>"

[libraries]
androidx-compose-material3-adaptive = { group = "androidx.compose.material3", name = "material3-adaptive", version.ref = "material3Adaptive" }
androidx-window-core = { group = "androidx.window", name = "window-core", version.ref = "windowCore" }
```

`core:presentation` 모듈의 `build.gradle.kts`에 추가하라:

```kotlin
commonMain.dependencies {
    api(libs.androidx.compose.material3.adaptive)
    api(libs.androidx.window.core)
}
```

`core:presentation`에 의존하는 모듈(예: `core:designsystem`)이 의존성을 직접 추가하지 않고도 `DeviceConfiguration`과 `currentDeviceConfiguration()`에 접근할 수 있도록 `api`를 사용하라.

---

## 체크리스트: 적응형 레이아웃 만들기

- [ ] UI 구조가 구성마다 **정말로 다른지** 확인한다 — 단지 크기나 간격만 다른 것이 아니어야 한다
- [ ] 패턴과 일치하는 기존 적응형 레이아웃을 프로젝트에서 검색한다
- [ ] Figma 목업이 제공되면 공유 구조 패턴을 찾기 위해 **모든 화면**을 비교한다
- [ ] `core:presentation`에 `DeviceConfiguration`이 존재하는지 확인한다 — 없으면 만든다
- [ ] `material3-adaptive`와 `window-core` 의존성이 있는지 확인한다
- [ ] designsystem 모듈에서 프로젝트의 네이밍 접두사를 파악한다
- [ ] `core/designsystem/components/layouts/`에 레이아웃을 만든다
- [ ] `when(configuration)`이 **5개 변형을 모두** 처리한다(완전함)
- [ ] 같은 구조 패턴을 공유하는 변형은 같은 분기로 묶는다
- [ ] 슬롯 API가 맥락에 맞는다 — `ColumnScope`, `RowScope`, `BoxScope`, 또는 일반 `@Composable () -> Unit`
- [ ] 레이아웃이 scaffold와 유사**하고** 루트가 아직 처리하지 않을 때만 window insets를 처리한다
- [ ] 최소한 모바일 세로 모드와 넓은 화면 변형 하나에 대한 프리뷰를 추가한다
- [ ] 레이아웃은 **상태를 전혀** 소유하지 않는다 — 순수한 구조 컨테이너다
