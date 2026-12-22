---
name: kmp-compose-components
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 개별 Compose Multiplatform UI 컴포넌트 만들기 — IconButton 감싸기, 프로젝트 아이콘 객체, 상태별 프리뷰, 파라미터 설계, 상대적 modifier를 이용한 크기 지정, 테마 색상, 디자인 시스템 재사용, 디자인 시스템 컴포넌트의 기반으로서의 Material 3, 컴포넌트 분해, 문자열 리소스, graphicsLayer 안의 애니메이션, 슬롯 composable, modifier 확장. Root/Screen 수준의 composable이 **아닌** composable 함수를 작성하거나 수정할 때마다 이 스킬을 사용하라: 버튼, 카드, 리스트 아이템, 툴바, 입력 필드, 바텀 시트, 다이얼로그, 또는 추출된 모든 하위 composable. 이 스킬은 컴포넌트를 위한 원시 Compose UI 코드를 작성할 때마다 적용된다 — 작은 것이라도 마찬가지다. Root/Screen composable에는 대신 kmp-presentation-mvi를 사용하라. "컴포넌트 만들어 줘", "컴포저블 함수", "IconButton", "Icon 컴포저블", "프리뷰", "modifier 확장", "슬롯 API", "디자인 시스템 컴포넌트", "공용 버튼", "커스텀 아이콘 버튼", "디자인 시스템 아이콘 버튼", "Material 3 감싸 줘", "FilledTonalIconButton", "상단 앱 바 컴포넌트", "텍스트 필드 컴포넌트", "탭 레이아웃 컴포넌트", "드롭다운 메뉴 컴포넌트", "확인 다이얼로그 컴포넌트", "contentDescription", "fillMaxWidth", "MaterialTheme.colorScheme", "컴포저블 추출해 줘", "재사용 가능한 컴포저블", "컴포저블에서 문자열 리소스", "컴포넌트", "Compose UI" 같은 문구에서 트리거된다.
---

# KMP Compose 컴포넌트 패턴

컴포넌트는 `commonMain`에서 **Compose Multiplatform**으로 작성하며 Android와 iOS가 공유한다. 컴포넌트는 Android 전용 API(`LocalContext`, `R`, `androidx.activity.*`, `android.*`)를 참조해서는 안 된다.

## 범위

이 스킬은 Root나 Screen composable이 **아닌** 모든 composable에 적용된다. `<Feature>Root`나 `<Feature>Screen`을 만들거나 수정하는 경우에는 대신 **kmp-presentation-mvi**(구조)와 **kmp-compose-architecture**(리컴포지션, 상태 소유권, 사이드 이펙트)를 사용하라.

적응형 레이아웃(window size class, scaffold 레이아웃)은 화면 수준의 관심사다 — 개별 컴포넌트는 기기 폼 팩터를 알지 못해도 주어진 공간을 채울 수 있을 만큼 유연해야 한다. 기기 구성에 따라 구조적으로 다른 레이아웃은 **compose-adaptive-layouts**를 참고하라.

---

## 파라미터 설계

Composable은 실제로 필요한 파라미터만 받는다 — 화면 상태 data class 전체를 받지 마라. 이렇게 하면 컴포넌트를 재사용하고 테스트하기 쉬워지며, 리컴포지션의 영향 범위가 변경된 것으로만 제한된다.

Action은 호출자가 무엇을 해야 하는지가 아니라 무슨 일이 일어났는지를 설명하는, 적절한 이름의 람다를 통해 위로 전달된다:

```kotlin
// Good — accepts only what it needs, descriptive lambdas
@Composable
fun NoteItem(
    title: String,
    formattedDate: String,
    onNoteClick: () -> Unit,
    onDeleteClick: () -> Unit,
    modifier: Modifier = Modifier
)

// Bad — takes the whole screen state, generic lambda
@Composable
fun NoteItem(
    state: NoteListState,
    onAction: (NoteListAction) -> Unit,
    modifier: Modifier = Modifier
)
```

`modifier` 파라미터는 항상 포함해야 하며 기본값은 `Modifier`여야 한다. 필수 파라미터 뒤에 두어라.

---

## 로컬 상태 금지

순수하게 Compose 내부적인 것 — 포커스 상태, 스크롤 위치, 애니메이션 상태처럼 composable 밖에서는 의미가 없는 것 — 이 아니라면 composable에 로컬 상태를 절대 보유하지 마라. 도메인 또는 화면 고유의 상태는 항상 파라미터로 들어오고, 사용자 상호작용은 항상 람다를 통해 위로 전달된다.

```kotlin
// Bad — holding domain state locally
@Composable
fun NoteItem(note: NoteUi) {
    var isExpanded by remember { mutableStateOf(false) } // belongs in ViewModel
    // ...
}

// Good — state comes in, action goes out
@Composable
fun NoteItem(
    note: NoteUi,
    isExpanded: Boolean,
    onExpandToggle: () -> Unit,
    modifier: Modifier = Modifier
)

// Acceptable — purely Compose-internal state
@Composable
fun SearchField(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    var isFocused by remember { mutableStateOf(false) }
    // isFocused only drives visual styling, not business logic
}
```

---

## IconButton 감싸기

클릭 가능한 모든 아이콘은 `IconButton`으로 감싸야 한다. `Modifier.clickable`을 붙인 맨 `Icon`은 최소 터치 영역(48dp)과 사용자가 기대하는 리플 표시를 놓친다. 항상 문자열 리소스를 통해 `contentDescription`을 제공하라. 기본 `IconButton` 크기를 사용하라 — 요구사항이 특정 치수를 명시적으로 요구하지 않는 한 modifier 크기를 하드코딩하지 마라.

아이콘의 목적이 바뀔 수 있는 경우(예: 토글), `contentDescription`은 현재 상태를 반영해야 한다:

```kotlin
// Good — IconButton with conditional contentDescription
IconButton(onClick = onToggleVisibility) {
    Icon(
        painter = if (isVisible) AppIcons.EyeOpen else AppIcons.EyeClosed,
        contentDescription = stringResource(
            if (isVisible) Res.string.cd_hide_password
            else Res.string.cd_show_password
        )
    )
}

// Bad — bare icon with clickable, no touch target, no ripple
Icon(
    painter = AppIcons.EyeOpen,
    contentDescription = null,
    modifier = Modifier.clickable { onToggleVisibility() }
)

// Bad — hardcoded size on IconButton (use the 48dp default)
IconButton(
    onClick = onDelete,
    modifier = Modifier.size(32.dp)  // don't do this
) {
    Icon(
        painter = AppIcons.Bin,
        contentDescription = stringResource(Res.string.cd_delete)
    )
}
```

---

## 아이콘 — 프로젝트 아이콘 객체 우선

아이콘은 Material `Icons`가 아니라 `:core:designsystem`에 있는 프로젝트의 아이콘 객체에서 가져와야 한다. Material Icons는 프로젝트 아이콘이 없을 때의 대안으로, 또는 요구사항이 명시적으로 사용하라고 할 때만 허용된다. 아이콘 객체는 가져온 모든 벡터(보통 **figma-to-android-vector** 스킬을 통해 Figma에서 가져온 것)를 한곳에 모으고 `@Composable get()`을 통해 `Painter`로 노출한다:

```kotlin
// In :core:designsystem — the icon object pattern
object AppIcons {
    val Edit: Painter @Composable get() = painterResource(Res.drawable.ic_edit)
    val Bin: Painter @Composable get() = painterResource(Res.drawable.ic_bin)
    val ChevronLeft: Painter @Composable get() = painterResource(Res.drawable.ic_chevron_left)
}

// Usage — always prefer the project icon object
Icon(
    painter = AppIcons.Edit,
    contentDescription = stringResource(Res.string.cd_edit_note)
)

// Fallback only — when no project icon exists
Icon(
    imageVector = Icons.Default.Search,
    contentDescription = stringResource(Res.string.cd_search)
)
```

아이콘 벡터는 `core/designsystem/src/commonMain/composeResources/drawable/`에 있는 Android vector drawable XML 파일이다 — 같은 포맷이 iOS에서도 동작하므로 별도의 iOS 에셋이 필요 없다. 여기서 `Res`는 디자인 시스템 모듈에서 생성된 `Res` 클래스다. `Icons.Default.*`에는 `org.jetbrains.compose.material:material-icons-core`가 필요하다(`cmp.library` 컨벤션 플러그인이 이미 추가한다).

Material Icon을 사용하기 전에 프로젝트의 아이콘 객체에 이미 동등한 것이 있는지 확인하라. 새 아이콘을 추가할 때는 **figma-to-android-vector** 스킬을 사용해 Figma에서 벡터를 가져와 아이콘 객체에 추가하라.

---

## 크기 지정

하드코딩된 치수보다 상대적 modifier를 선호하라. 하드코딩된 크기는 다른 화면 밀도와 글꼴 크기 설정에서 깨지며, 유연해야 할 컴포넌트를 경직되게 만든다. 치수가 절대 바뀌지 않는 진짜 디자인 상수일 때만 `Modifier.height()`, `Modifier.width()`, `Modifier.size()`를 사용하라.

**선호할 것:**
- `fillMaxWidth()`, `fillMaxHeight()`, `fillMaxSize()` — 사용 가능한 공간 채우기
- `Row`/`Column` 안의 `weight()` — 비율 분배
- `aspectRatio()` — 비율 유지
- `widthIn(min, max)`, `heightIn(min, max)` — 제한된 범위
- `wrapContentWidth()`, `wrapContentHeight()` — 콘텐츠에 맞춘 크기

```kotlin
// Good — relative sizing
Row(modifier = Modifier.fillMaxWidth()) {
    Text(
        text = title,
        modifier = Modifier.weight(1f)
    )
    IconButton(onClick = onDeleteClick) {
        Icon(
            painter = AppIcons.Bin,
            contentDescription = stringResource(Res.string.cd_delete)
        )
    }
}

// Bad — hardcoded width that breaks on different screens
Row(modifier = Modifier.width(360.dp)) {
    Text(
        text = title,
        modifier = Modifier.width(280.dp)
    )
}
```

---

## 테마에서 가져오는 색상

색상은 항상 `MaterialTheme.colorScheme`(또는 프로젝트에 확장 테마가 있다면 그것)에서 불러와라. `Color.kt`의 하드코딩된 색상을 절대 직접 참조하지 마라 — 그것들은 테마 정의이지 composable에서 직접 쓰기 위한 것이 아니다. 하드코딩하면 라이트 테마에서 맞아 보이는 색상이 다크 테마에서는 틀리게 된다.

```kotlin
// Good — theme-aware
Text(
    text = title,
    color = MaterialTheme.colorScheme.onSurface
)

Surface(color = MaterialTheme.colorScheme.surfaceVariant) {
    // ...
}

// Bad — hardcoded, breaks in dark theme
Text(
    text = title,
    color = Color(0xFF1C1B1F)
)
```

프로젝트에 확장 테마(예: `AppTheme.extendedColors`)가 있다면, `MaterialTheme.colorScheme`으로 넘어가기 전에 커스텀 색상 속성이 있는지 확인하라. 확장 테마가 없다면 Material 기본값을 사용하라.

---

## 디자인 시스템 재사용

컴포넌트를 처음부터 만들기 전에 `:core:designsystem`에서 재사용하거나 확장할 수 있는 기존 composable이 있는지 확인하라. 디자인 시스템 모듈은 공유 UI 프리미티브 — 버튼, 카드, 텍스트 필드, 툴바, 그 밖의 구성 요소 — 의 단일 진실 공급원이다.

적합한 composable이 있다면 그것을 사용하라. 비슷하지만 딱 맞지는 않는다면, 새로 만드는 것보다 (파라미터나 슬롯을 통해) 확장하는 것이 프로젝트에 더 도움이 되는지 고려하라.

---

## 디자인 시스템 컴포넌트 — Material 3 우선

*디자인 시스템 컴포넌트*란 `:core:designsystem`에 있으면서 모든 feature 모듈이 사용하는 앱 전역의 기본 UI 프리미티브다 — 버튼, 아이콘 버튼, 플로팅 액션 버튼, 탭 레이아웃, 상단 앱 바, 텍스트 필드, 드롭다운 메뉴, 확인 다이얼로그. 앞 섹션은 그것을 사용하는 방법을 다루고, 이 섹션은 그것을 만드는 방법을 다룬다.

하나를 만들 때 기반은 **반드시** Material 3 composable이어야 한다. 커스터마이즈하기 전에 올바른 M3 변형을 골라라 — 배경 타일이 있는 커스텀 아이콘 버튼은 `Box`로 감싼 일반 `IconButton`이 아니라 `FilledTonalIconButton`(또는 `FilledIconButton` / `OutlinedIconButton`)에서 시작한다. 커스텀 세그먼트 선택기는 `Box`들의 `Row`가 아니라 `TabRow` + `Tab`에서 시작한다. 커스텀 파괴적 확인 프롬프트는 손으로 쌓아 올린 `Surface`가 아니라 `AlertDialog`에서 시작한다. 더 저수준의 것에 손대기 전에 M3 기반을 그 자체의 파라미터 — `colors`, `shape`, `border`, `contentPadding`, 슬롯 콘텐츠 — 로 커스터마이즈하라.

원시 `Box` / `Column` / `Row` 조합은 대안이며, 어떤 M3 컴포넌트도 디자인을 구조적으로 표현할 수 없을 때만 사용한다. 프리미티브에서 시작하면 M3가 이미 공짜로 제공하는 것 — 실제 48dp 터치 영역, 올바른 내부 패딩과 간격, 리플/상태 레이어 동작, 검증된 접근성 시맨틱 — 을 다시 구현해야 하며, 보통 그중 일부를 미묘하게 틀리게 된다.

```kotlin
// Good — custom "circular tinted icon button" wraps the right M3 variant
@Composable
fun AppIconButton(
    onClick: () -> Unit,
    icon: Painter,
    contentDescription: String?,
    modifier: Modifier = Modifier
) {
    FilledTonalIconButton(
        onClick = onClick,
        modifier = modifier,
        shape = CircleShape,
        colors = IconButtonDefaults.filledTonalIconButtonColors(
            containerColor = MaterialTheme.colorScheme.secondaryContainer,
            contentColor = MaterialTheme.colorScheme.onSecondaryContainer
        )
    ) {
        Icon(painter = icon, contentDescription = contentDescription)
    }
}

// Bad — rebuilt from primitives; no real 48dp touch target, no ripple/state layer,
// manual padding, no built-in accessibility role
@Composable
fun AppIconButton(
    onClick: () -> Unit,
    icon: Painter,
    contentDescription: String?,
    modifier: Modifier = Modifier
) {
    Box(
        modifier = modifier
            .size(40.dp)
            .clip(CircleShape)
            .background(MaterialTheme.colorScheme.secondaryContainer)
            .clickable(onClick = onClick),
        contentAlignment = Alignment.Center
    ) {
        Icon(painter = icon, contentDescription = contentDescription)
    }
}
```

---

## 슬롯 Composable

유연해야 하는 콘텐츠 영역에는 `@Composable` 람다 파라미터를 사용하라 — 주로 같은 컨테이너가 서로 다른 콘텐츠를 받아야 하는 디자인 시스템 컴포넌트에서 그렇다:

```kotlin
// Design system component — slots make sense
@Composable
fun AppCard(
    modifier: Modifier = Modifier,
    header: @Composable () -> Unit,
    content: @Composable () -> Unit
) {
    Card(modifier = modifier) {
        header()
        content()
    }
}
```

feature 수준의 composable은 슬롯보다 타입이 지정된 파라미터를 선호해야 한다. 슬롯은 간접성을 더한다 — 콘텐츠가 값만이 아니라 형태 자체가 정말로 달라질 때 사용하라.

---

## 컴포넌트 분해와 가시성

하위 composable이 다른 맥락에서도 유용할 수 있는 개념적으로 독립된 UI 요소를 나타낼 때 추출하라. 엄격한 가시성 규칙을 적용하라:

| 가시성 | 언제 |
|---|---|
| `private` | 같은 파일에서만 사용될 때 |
| `internal` | feature 모듈 범위로 한정될 때 |
| `public` | `:core:designsystem`에 있을 때만 |

확신이 서지 않으면 `private`으로 시작하고, 실제로 재사용이 일어날 때만 가시성을 올려라.

---

## Modifier 확장

일반 `Modifier` 확장 함수나 `Modifier.Node` 기반 팩토리를 선호하라. modifier 확장을 `@Composable`로 만들지 마라 — 컴포지션에 결합되어 composable이 아닌 맥락에서 사용할 수 없게 된다:

```kotlin
// Good — plain extension
fun Modifier.shimmerEffect(): Modifier = composed {
    // shimmer implementation
}

// Better — Modifier factory (no composition needed)
fun Modifier.roundedBackground(color: Color, radius: Dp) =
    background(color, RoundedCornerShape(radius))
```

---

## 프리뷰 — 구별되는 상태마다 하나씩, 항상

만드는 모든 컴포넌트는 **렌더링할 수 있는 모든 구별되는 상태마다** `@Preview`를 **반드시** 함께 제공해야 한다. 이는 선택 사항이 아니며 "정상 경로(happy path)만 프리뷰하기"가 아니다. 시각적으로 구별되는 상태가 다섯 개인 컴포넌트는 프리뷰 다섯 개를 가진다. 별도의 `@Preview` 함수를 사용하라 — `PreviewParameter`는 절대 사용하지 마라 — 그래야 각 상태가 프리뷰 패널에서 독립적으로 보이고 훑어볼 수 있다.

프리뷰는 **반드시** 대상 composable과 **같은 파일**에 작성하라 — `NoteItem`의 프리뷰는 `commonMain`의 `NoteItem.kt`에 둔다. `NoteItemPreview.kt`나 `previews` 패키지처럼 프리뷰만 모아 둔 별도의 파일을 만들지 말고, 프리뷰만 `androidMain`으로 분리하지도 마라. 컴포넌트를 다른 파일로 추출하거나 옮길 때는 그 프리뷰도 함께 옮겨라. 이렇게 하면 컴포넌트와 프리뷰가 함께 변경되고, 프리뷰 함수를 `private`으로 유지할 수 있으며, `private` composable도 프리뷰할 수 있다.

컴포넌트가 화면에서 다르게 보일 때마다 그 상태는 *구별되는* 상태다. 컴포넌트의 입력과 환경에서 기계적으로 나열하고, 경우마다 프리뷰를 하나씩 작성하라:

- **UI에 영향을 주는 모든 `Boolean` / `enum` 파라미터의 각 값** — `isSelected`의 true *와* false, `isExpanded`의 true *와* false, 각 `enum` 변형. 두 boolean이 모두 모양을 바꾼다면 하나만이 아니라 의미 있는 조합을 프리뷰하라.
- **각 콘텐츠/데이터 변형** — 비어 있음, 아이템 하나, 아이템 여러 개; 로딩, 에러, 성공; 짧은 텍스트 *와* 줄바꿈되거나 잘리는 긴 텍스트.
- **다른 화면 크기에서 컴포넌트가 취하는 각 모양** — 레이아웃이 재배치될 수 있다면 `@Preview(widthDp = 320)`(compact)과 `@Preview(widthDp = 840)`(expanded/태블릿) 프리뷰를 추가해 적응하는 모습을 볼 수 있게 하라. 큰 글꼴 크기가 레이아웃을 깨뜨릴 수 있다면 `fontScale = 2f`로 `LocalDensity`를 재정의하는 프리뷰를 추가하라(아래 참고).
- **라이트 *와* 다크 테마** — 두 개의 `@Preview` 함수, 하나는 `AppTheme(darkTheme = false)`로, 다른 하나는 `AppTheme(darkTheme = true)`로 감싼다.

프리뷰는 `commonMain`에 둔다. 공통 `@Preview` 어노테이션은 `name`, `group`, `widthDp`, `heightDp`, `locale`, `showBackground`, `backgroundColor`만 지원한다 — Android 전용 파라미터인 `uiMode`, `fontScale`, `device`, `apiLevel`은 사용할 수 없으며 `UI_MODE_NIGHT_YES`도 마찬가지다. 그런 변형은 대신 테마 파라미터와 composition local을 통해 구현하라.

모든 프리뷰를 앱 테마로 감싸고 현실적인 샘플 데이터를 사용하라:

```kotlin
@Preview(name = "Default")
@Composable
private fun NoteItemPreview() {
    AppTheme {
        NoteItem(
            title = "Meeting notes",
            formattedDate = "Mar 15, 2026",
            isExpanded = false,
            onNoteClick = {},
            onDeleteClick = {}
        )
    }
}

@Preview(name = "Dark")
@Composable
private fun NoteItemDarkPreview() {
    AppTheme(darkTheme = true) {
        NoteItem(
            title = "Meeting notes",
            formattedDate = "Mar 15, 2026",
            isExpanded = false,
            onNoteClick = {},
            onDeleteClick = {}
        )
    }
}

// Large font scale — replaces @Preview(fontScale = 2f)
@Preview(name = "Font scale 2x")
@Composable
private fun NoteItemLargeFontPreview() {
    val density = LocalDensity.current
    CompositionLocalProvider(
        LocalDensity provides Density(density = density.density, fontScale = 2f)
    ) {
        AppTheme {
            NoteItem(
                title = "Meeting notes",
                formattedDate = "Mar 15, 2026",
                isExpanded = false,
                onNoteClick = {},
                onDeleteClick = {}
            )
        }
    }
}

@Preview(name = "Expanded")
@Composable
private fun NoteItemExpandedPreview() {
    AppTheme {
        NoteItem(
            title = "Meeting notes",
            formattedDate = "Mar 15, 2026",
            isExpanded = true,
            onNoteClick = {},
            onDeleteClick = {}
        )
    }
}

// Long title that must wrap/truncate — a distinct visual state
@Preview(name = "Long title")
@Composable
private fun NoteItemLongTitlePreview() {
    AppTheme {
        NoteItem(
            title = "Quarterly planning sync with the whole product and design org",
            formattedDate = "Mar 15, 2026",
            isExpanded = false,
            onNoteClick = {},
            onDeleteClick = {}
        )
    }
}

// Layout reflow on a wide window — a distinct visual state
@Preview(name = "Expanded width", widthDp = 840)
@Composable
private fun NoteItemWidePreview() {
    AppTheme {
        NoteItem(
            title = "Meeting notes",
            formattedDate = "Mar 15, 2026",
            isExpanded = false,
            onNoteClick = {},
            onDeleteClick = {}
        )
    }
}
```

건너뛰는 프리뷰는 컴포넌트가 실제로 렌더링할 수 없는 상태뿐이다 — 프리뷰를 추가하려고 상태를 지어내지 말고, 레이아웃이 정말로 재배치될 수 없는 컴포넌트에 너비/fontScale 프리뷰를 추가하지 마라. 하지만 확신이 서지 않으면 프리뷰를 추가하라: 여기서 기본적인 실패는 너무 많이 작성한 프리뷰가 아니라 작성하지 않은 프리뷰다.

---

## 문자열 리소스

사용자에게 보이는 모든 텍스트는 문자열 리소스에서 가져와야 한다 — composable에 문자열을 절대 하드코딩하지 마라. 이렇게 하면 현지화가 가능해지고 텍스트가 한곳에 모인다.

```kotlin
// import org.jetbrains.compose.resources.stringResource
// import <module package>.generated.resources.Res
// import <module package>.generated.resources.note_title_label
Text(text = stringResource(Res.string.note_title_label))
```

공유 코드에는 `R` 클래스가 없다 — 항상 `org.jetbrains.compose.components:components-resources`의 Compose Multiplatform 리소스(`Res.string.*`, `Res.drawable.*`, `Res.plurals.*`)를 사용하라. content description도 같은 패턴을 따르라 — 원시 문자열이 아니라 `stringResource(Res.string.cd_delete)`.

리소스는 모듈별로 소유된다:

```
feature/notes/presentation/src/commonMain/composeResources/
├── values/strings.xml        ← default strings
├── values-de/strings.xml     ← localized strings
└── drawable/                 ← vector XML, png, jpg
```

- 각 모듈은 자체적으로 생성된 `internal` `Res` 클래스를 가지며 자기 리소스만 읽을 수 있다.
- 둘 이상의 feature에서 사용하는 문자열과 drawable은 `:core:presentation` / `:core:designsystem`에 두며, 이 모듈들은 public composable이나 접근자(예: 아이콘 객체)를 통해 노출하거나 `compose.resources { publicResClass = true }`로 `Res`를 public으로 만든다.
- 공유 UI용 문자열이나 drawable을 `androidMain/res`에 절대 넣지 마라.

---

## 애니메이션

애니메이션되는 값이 `graphicsLayer {}`나 `offset {}` 람다 안에서 읽히도록 하여, 애니메이션이 리컴포지션을 일으키지 않고 드로우/레이아웃 단계에서 실행되게 하라. 컴포지션 중에 애니메이션 값을 읽으면 매 프레임마다 리컴포지션이 일어난다 — 낭비이며 버벅임을 유발할 수 있다.

```kotlin
// Good — animation reads deferred to graphicsLayer
val scale by animateFloatAsState(if (isSelected) 1.1f else 1f)
Box(
    modifier = Modifier.graphicsLayer {
        scaleX = scale
        scaleY = scale
    }
)

// Good — offset lambda defers position reads
val offsetY by animateDpAsState(if (isExpanded) 0.dp else (-16).dp)
Box(
    modifier = Modifier.offset { IntOffset(0, offsetY.roundToPx()) }
)

// Bad — reading animated value during composition
val alpha by animateFloatAsState(if (isVisible) 1f else 0f)
Box(modifier = Modifier.alpha(alpha))  // recomposes every frame
```

---

## 이펙트 핸들러

정말 필요하지 않다면 컴포넌트에서 `LaunchedEffect`, `SideEffect`, `DisposableEffect`를 피하라. 컴포넌트가 값의 변경에 반응해야 한다면, 그 반응은 거의 항상 컴포넌트 자체가 아니라 호출자나 ViewModel에 속한다.

드문 예외는 첫 컴포지션에서 포커스를 요청하거나 콜백 등록을 정리하는 것 같은 Compose 내부 관심사다.

---

## 접근성

상호작용하거나 정보를 전달하는 모든 시각 요소에 의미 있는 `contentDescription`을 사용하라 — Android에서는 TalkBack이, iOS에서는 VoiceOver가 이를 읽는다. 설명은 항상 문자열 리소스에서 불러와라. 아무 정보도 전달하지 않는 순수 장식 요소에는 `contentDescription = null`을 설정하라:

```kotlin
// Interactive — needs description
Icon(
    painter = AppIcons.Bin,
    contentDescription = stringResource(Res.string.cd_delete_note)
)

// Decorative — no description needed
Icon(
    painter = AppIcons.Divider,
    contentDescription = null
)
```

---

## 체크리스트: 새 컴포넌트 만들기

- [ ] 재사용할 기존 composable이 있는지 `:core:designsystem`을 확인한다
- [ ] 디자인 시스템 컴포넌트를 만들 때는 Material 3 composable을 기반으로 한다(올바른 변형을 고른다 — 예: 배경이 있는 아이콘 버튼에는 `FilledTonalIconButton`); 원시 `Box` / `Column` / `Row`는 대안으로만 사용한다
- [ ] 필요한 파라미터만 받는다 — 화면 상태 전체가 아니라
- [ ] Action은 이름 있는 람다(`onXClick`, `onXChange`)를 통해 위로 전달한다
- [ ] `modifier: Modifier = Modifier` 파라미터를 포함한다
- [ ] 순수하게 Compose 내부적인 것이 아니라면 로컬 상태를 두지 않는다
- [ ] 클릭 가능한 아이콘은 `contentDescription`과 함께 `IconButton`으로 감싼다
- [ ] Material Icons보다 프로젝트 아이콘 객체를 먼저 사용한다
- [ ] 하드코딩된 치수보다 상대적 크기 지정을 선호한다
- [ ] 색상은 하드코딩하지 않고 `MaterialTheme.colorScheme`에서 가져온다
- [ ] 사용자에게 보이는 모든 문자열은 모듈의 `composeResources`에서 `stringResource(Res.string.*)`로 가져온다
- [ ] 컴포넌트에 Android 전용 API(`R`, `LocalContext`, `android.*`)가 없다
- [ ] 애니메이션은 `graphicsLayer {}` / `offset {}` 람다에서 읽는다
- [ ] 구별되는 상태마다 `@Preview` 하나 — UI에 영향을 주는 모든 `Boolean`/`enum` 값, 콘텐츠/데이터 변형, 짧은 텍스트 *와* 긴 텍스트, 라이트 *와* 다크 테마(`AppTheme(darkTheme = …)` 사용), 그리고 레이아웃이 재배치될 수 있는 곳에는 너비/글꼴 크기 프리뷰 — 모두 앱 테마로 감싼다
- [ ] 모든 `@Preview`는 별도의 프리뷰 파일이 아니라 대상 composable과 같은 파일(`commonMain`)에 `private` 함수로 둔다
- [ ] 범위에 따라 가시성을 설정한다: `private` / `internal` / `public`
- [ ] 정말 필요하지 않다면 이펙트 핸들러를 두지 않는다
