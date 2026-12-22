---
name: android-compose-components
description: |
  Android/KMP용 개별 Compose UI 컴포넌트 만들기 — IconButton 래핑, 프로젝트 아이콘 객체, 상태별 preview, 파라미터 설계, 상대 modifier를 이용한 크기 지정, 테마 색상, 디자인 시스템 재사용, 디자인 시스템 컴포넌트의 기반으로서의 Material 3, 컴포넌트 분해, 문자열 리소스, graphicsLayer 내 애니메이션, 슬롯 Composable, modifier 확장. Root/Screen 수준 Composable이 **아닌** Composable 함수를 작성하거나 수정할 때마다 이 스킬을 사용하라: 버튼, 카드, 리스트 아이템, 툴바, 입력 필드, 바텀 시트, 다이얼로그, 또는 추출된 모든 하위 Composable. 이 스킬은 컴포넌트를 위한 원시 Compose UI 코드를 작성할 때마다 적용된다 — 작은 컴포넌트라도 마찬가지다. Root/Screen Composable에는 대신 android-presentation-mvi를 사용하라. "컴포넌트 만들어 줘", "컴포저블 함수", "IconButton", "Icon 컴포저블", "프리뷰", "modifier 확장", "슬롯 API", "디자인 시스템 컴포넌트", "공용 버튼", "커스텀 아이콘 버튼", "디자인 시스템 아이콘 버튼", "Material 3 감싸 줘", "FilledTonalIconButton", "상단 앱 바 컴포넌트", "텍스트 필드 컴포넌트", "탭 레이아웃 컴포넌트", "드롭다운 메뉴 컴포넌트", "확인 다이얼로그 컴포넌트", "contentDescription", "fillMaxWidth", "MaterialTheme.colorScheme", "컴포저블 추출해 줘", "재사용 가능한 컴포저블", "컴포저블에서 문자열 리소스", "컴포넌트", "Compose UI" 같은 문구에 트리거된다.
---

# Android / KMP Compose 컴포넌트 패턴

## 범위

이 스킬은 Root 또는 Screen Composable이 **아닌** 모든 Composable에 적용된다. `<Feature>Root`나 `<Feature>Screen`을 만들거나 수정하는 경우에는 대신 **android-presentation-mvi**(구조)와 **android-compose-architecture**(리컴포지션, 상태 소유권, 사이드 이펙트)를 사용하라.

적응형 레이아웃(window size class, scaffold 레이아웃)은 화면 수준의 관심사다 — 개별 컴포넌트는 기기 폼 팩터를 인식하지 않고도 주어진 공간을 채울 수 있을 만큼 유연해야 한다. 기기 구성에 따라 구조적으로 다른 레이아웃은 **compose-adaptive-layouts**를 참고하라.

---

## 파라미터 설계

Composable은 실제로 필요한 파라미터만 받는다 — 화면 상태 data class 전체를 **절대** 받지 마라. 이렇게 하면 컴포넌트가 재사용 가능하고 테스트 가능해지며, 리컴포지션의 영향 범위가 변경된 부분으로만 제한된다.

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

`modifier` 파라미터는 **항상** 포함해야 하며 기본값은 `Modifier`여야 한다. 필수 파라미터 뒤에 배치하라.

---

## 로컬 상태 금지

순수하게 Compose 내부적인 상태 — 포커스 상태, 스크롤 위치, 애니메이션 상태처럼 Composable 밖에서는 의미가 없는 것 — 가 아니라면 Composable에 로컬 상태를 **절대** 두지 마라. 도메인 또는 화면 고유의 상태는 **항상** 파라미터로 들어오고, 사용자 상호작용은 **항상** 람다를 통해 위로 전달된다.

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

## IconButton 래핑

클릭 가능한 모든 아이콘은 `IconButton`으로 감싸야 한다. `Modifier.clickable`을 붙인 맨 `Icon`은 최소 터치 영역(48dp)과 사용자가 기대하는 ripple 표시를 놓친다. **항상** 문자열 리소스를 통해 `contentDescription`을 제공하라. 기본 `IconButton` 크기를 사용하라 — 요구 사항이 특정 치수를 명시적으로 요구하지 않는 한 modifier 크기를 하드코딩하지 마라.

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

아이콘은 Material `Icons`가 아니라 `:core:design-system`에 있는 프로젝트의 아이콘 객체에서 가져와야 한다. Material Icons는 프로젝트 아이콘이 없을 때의 대체 수단으로만, 또는 요구 사항이 명시적으로 사용하라고 할 때만 허용된다. 아이콘 객체는 가져온 모든 벡터(보통 **figma-to-android-vector** 스킬을 통해 Figma에서 가져온 것)를 한곳에 모으고, `@Composable get()`을 통해 `Painter`로 노출한다:

```kotlin
// In :core:design-system — the icon object pattern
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

Material Icon을 사용하기 전에 프로젝트의 아이콘 객체에 이미 동등한 것이 있는지 확인하라. 새 아이콘을 추가할 때는 **figma-to-android-vector** 스킬을 사용해 Figma에서 벡터를 가져오고 아이콘 객체에 추가하라.

---

## 크기 지정

하드코딩된 치수보다 상대 modifier를 선호하라. 하드코딩된 크기는 다른 화면 밀도와 글꼴 배율 설정에서 깨지며, 유연해야 할 컴포넌트를 경직되게 만든다. `Modifier.height()`, `Modifier.width()`, `Modifier.size()`는 치수가 절대 바뀌지 않는 진정한 디자인 상수일 때만 사용하라.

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

**항상** `MaterialTheme.colorScheme`(또는 프로젝트에 확장 테마가 있다면 그 테마)에서 색상을 가져와라. `Color.kt`의 하드코딩된 색상을 **절대** 직접 참조하지 마라 — 그것들은 테마 정의이지 Composable에서 직접 사용하기 위한 것이 아니다. 하드코딩하면 라이트 테마에서 올바르게 보이는 색상이 다크 테마에서는 잘못 보이게 된다.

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

프로젝트에 확장 테마(예: `AppTheme.extendedColors`)가 있다면, `MaterialTheme.colorScheme`으로 넘어가기 전에 커스텀 색상 속성이 있는지 확인하라. 확장 테마가 없다면 Material 기본값을 고수하라.

---

## 디자인 시스템 재사용

컴포넌트를 처음부터 만들기 전에, 재사용하거나 확장할 수 있는 기존 Composable이 `:core:design-system`에 있는지 확인하라. 디자인 시스템 모듈은 공유 UI 기본 요소 — 버튼, 카드, 텍스트 필드, 툴바, 기타 구성 요소 — 의 단일 진실 공급원이다.

적합한 Composable이 있으면 그것을 사용하라. 비슷하지만 딱 맞지 않는다면, 새로 만드는 것보다 (파라미터나 슬롯을 통해) 확장하는 것이 프로젝트에 더 나은지 고려하라.

---

## 디자인 시스템 컴포넌트 — Material 3 우선

*디자인 시스템 컴포넌트*는 `:core:design-system`에 있으며 모든 feature 모듈에서 사용되는, 앱 전반의 기본 UI 요소다 — 버튼, 아이콘 버튼, 플로팅 액션 버튼, 탭 레이아웃, 상단 앱 바, 텍스트 필드, 드롭다운 메뉴, 확인 다이얼로그. 앞 섹션은 이를 사용하는 방법을 다루고, 이 섹션은 이를 만드는 방법을 다룬다.

디자인 시스템 컴포넌트를 만들 때 기반은 **반드시** Material 3 Composable이어야 한다. 커스터마이즈하기 전에 올바른 M3 변형을 고르라 — 배경 타일이 있는 커스텀 아이콘 버튼은 `Box`로 감싼 일반 `IconButton`이 아니라 `FilledTonalIconButton`(또는 `FilledIconButton` / `OutlinedIconButton`)에서 시작한다. 커스텀 세그먼트 선택기는 `Box`들의 `Row`가 아니라 `TabRow` + `Tab`에서 시작한다. 커스텀 파괴적 확인 프롬프트는 손으로 쌓아 올린 `Surface`가 아니라 `AlertDialog`에서 시작한다. 더 낮은 수준의 무언가에 손대기 전에, M3 기반 컴포넌트 자체의 파라미터 — `colors`, `shape`, `border`, `contentPadding`, 슬롯 콘텐츠 — 를 통해 커스터마이즈하라.

원시 `Box` / `Column` / `Row` 조합은 대체 수단이며, 어떤 M3 컴포넌트로도 디자인을 구조적으로 모델링할 수 없을 때만 사용한다. 기본 요소에서 시작한다는 것은 M3가 이미 공짜로 주는 것 — 실제 48dp 터치 영역, 올바른 내부 패딩과 간격, ripple/state-layer 동작, 테스트된 접근성 시맨틱 — 을 다시 구현해야 한다는 뜻이며, 보통 그중 일부를 미묘하게 잘못 구현하게 된다.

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

유연해야 하는 콘텐츠 영역에는 `@Composable` 람다 파라미터를 사용하라 — 주로 같은 컨테이너가 서로 다른 콘텐츠를 받아야 하는 디자인 시스템 컴포넌트에서 사용한다:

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

feature 수준의 Composable은 슬롯보다 타입이 지정된 파라미터를 선호해야 한다. 슬롯은 간접성을 더한다 — 콘텐츠가 값만이 아니라 형태 자체가 정말로 달라질 때 사용하라.

---

## 컴포넌트 분해와 가시성

다른 맥락에서도 유용할 수 있는, 개념적으로 독립된 UI 요소를 나타낼 때 하위 Composable을 추출하라. 엄격한 가시성 규칙을 적용하라:

| 가시성 | 언제 |
|---|---|
| `private` | 같은 파일에서만 사용될 때 |
| `internal` | feature 모듈 범위로 한정될 때 |
| `public` | `:core:design-system`에 있을 때만 |

확신이 서지 않으면 `private`으로 시작하고, 실제로 재사용이 일어날 때만 가시성을 높여라.

---

## Modifier 확장

일반 `Modifier` 확장 함수나 `Modifier.Node` 기반 팩토리를 선호하라. modifier 확장을 `@Composable`로 만들지 마라 — 그러면 컴포지션에 결합되어 Composable이 아닌 맥락에서 사용할 수 없게 된다:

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

## Preview — 구별되는 상태마다 하나씩, 항상

만드는 모든 컴포넌트는 **렌더링할 수 있는 모든 구별되는 상태**에 대한 `@Preview`를 **반드시** 함께 제공해야 한다. 이것은 선택 사항이 아니며 "정상 경로(happy path)만 preview하라"는 뜻도 아니다. 시각적으로 구별되는 상태가 다섯 개인 컴포넌트에는 preview가 다섯 개 있어야 한다. 각 상태가 preview 패널에서 독립적으로 보이고 훑어볼 수 있도록 별도의 `@Preview` 함수를 사용하라 — `PreviewParameter`는 **절대** 사용하지 마라.

Preview는 **반드시** 대상 Composable과 **같은 파일**에 작성하라 — `NoteItem`의 preview는 `NoteItem.kt`에 둔다. `NoteItemPreview.kt`나 `previews` 패키지처럼 preview만 모아 둔 별도의 파일을 만들지 마라. 컴포넌트를 다른 파일로 추출하거나 옮길 때는 그 preview도 함께 옮겨라. 이렇게 하면 컴포넌트와 preview가 함께 변경되고, preview 함수를 `private`으로 유지할 수 있으며, `private` Composable도 preview할 수 있다.

컴포넌트가 화면에서 다르게 보일 때마다 그 상태는 *구별되는* 상태다. 컴포넌트의 입력과 환경으로부터 기계적으로 열거하고, 경우마다 preview 하나씩을 작성하라:

- **UI에 영향을 주는 모든 `Boolean` / `enum` 파라미터의 각 값** — `isSelected` true *와* false, `isExpanded` true *와* false, 각 `enum` 변형. 두 boolean이 모두 모양을 바꾼다면 하나만이 아니라 의미 있는 조합을 preview하라.
- **각 콘텐츠/데이터 변형** — 비어 있음, 아이템 하나, 아이템 여러 개. 로딩, 오류, 성공. 짧은 텍스트 *와* 줄바꿈되거나 잘리는 긴 텍스트.
- **화면 크기에 따라 컴포넌트가 취하는 각 모습** — 레이아웃이 재배치될 수 있다면 `@Preview(widthDp = 320)`(compact)와 `@Preview(widthDp = 840)`(expanded/태블릿) preview를 추가해 적응하는 모습을 볼 수 있게 하라. 큰 글꼴 배율이 레이아웃을 깨뜨릴 수 있다면 `@Preview(fontScale = 2f)`를 추가하라.
- **라이트 *와* 다크 테마** — `@Preview` 함수 두 개, 또는 `@Preview`와 `@Preview(uiMode = UI_MODE_NIGHT_YES)`를 모두 붙인 단일 함수.

모든 preview를 앱 테마로 감싸고 현실적인 샘플 데이터를 사용하라:

```kotlin
@Preview(name = "Default")
@Preview(name = "Dark", uiMode = UI_MODE_NIGHT_YES)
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

건너뛰는 preview는 컴포넌트가 실제로 렌더링할 수 없는 상태뿐이다 — preview를 추가하려고 상태를 지어내지 말고, 레이아웃이 정말로 재배치될 수 없는 컴포넌트에 width/fontScale preview를 추가하지 마라. 하지만 확신이 서지 않으면 preview를 추가하라: 여기서 흔한 실패는 preview를 과하게 쓰는 것이 아니라 쓰지 않는 것이다.

---

## 문자열 리소스

사용자에게 보이는 모든 텍스트는 문자열 리소스에서 가져와야 한다 — Composable에 문자열을 **절대** 하드코딩하지 마라. 이렇게 하면 현지화가 가능해지고 텍스트가 한곳에 모인다.

```kotlin
// Android
Text(text = stringResource(R.string.note_title_label))

// KMP (Compose Multiplatform)
Text(text = stringResource(Res.string.note_title_label))
```

어떤 방식을 사용 중인지 프로젝트를 확인해 판단하라. content description도 같은 패턴을 따르라 — 원시 문자열이 아니라 `stringResource(Res.string.cd_delete)`.

---

## 애니메이션

애니메이션 값이 `graphicsLayer {}` 또는 `offset {}` 람다 안에서 읽히도록 하여, 애니메이션이 리컴포지션을 일으키지 않고 draw/layout 단계에서 실행되게 하라. 컴포지션 중에 애니메이션 값을 읽으면 매 프레임마다 리컴포지션이 일어난다 — 낭비이며 버벅임을 유발할 수 있다.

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

## Effect 핸들러

정말로 필요하지 않다면 컴포넌트에서 `LaunchedEffect`, `SideEffect`, `DisposableEffect`를 피하라. 컴포넌트가 값의 변경에 반응해야 한다면, 그 반응은 거의 항상 컴포넌트 내부가 아니라 호출자나 ViewModel에 속한다.

드문 예외는 첫 컴포지션 시 포커스 요청이나 콜백 등록 정리 같은 Compose 내부 관심사다.

---

## 접근성

상호작용하거나 정보를 전달하는 모든 시각적 요소에 의미 있는 `contentDescription`을 사용하라. 설명은 **항상** 문자열 리소스에서 가져와라. 아무 정보도 전달하지 않는 순수 장식 요소에는 `contentDescription = null`을 설정하라:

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

- [ ] 재사용할 기존 Composable이 `:core:design-system`에 있는지 확인한다
- [ ] 디자인 시스템 컴포넌트를 만들 때는 Material 3 Composable을 기반으로 한다(올바른 변형을 선택한다 — 예: 배경이 있는 아이콘 버튼에는 `FilledTonalIconButton`). 원시 `Box` / `Column` / `Row`는 대체 수단으로만 사용한다
- [ ] 필요한 파라미터만 받는다 — 화면 상태 전체가 아니다
- [ ] Action은 이름 있는 람다(`onXClick`, `onXChange`)를 통해 위로 전달된다
- [ ] `modifier: Modifier = Modifier` 파라미터를 포함한다
- [ ] 순수하게 Compose 내부적인 것이 아니라면 로컬 상태를 두지 않는다
- [ ] 클릭 가능한 아이콘은 `contentDescription`과 함께 `IconButton`으로 감싼다
- [ ] Material Icons보다 프로젝트 아이콘 객체를 먼저 사용한다
- [ ] 하드코딩된 치수보다 상대 크기 지정을 선호한다
- [ ] 색상은 하드코딩하지 않고 `MaterialTheme.colorScheme`에서 가져온다
- [ ] 사용자에게 보이는 모든 문자열은 `stringResource`를 통한다
- [ ] 애니메이션은 `graphicsLayer {}` / `offset {}` 람다 안에서 읽는다
- [ ] 구별되는 상태마다 `@Preview` 하나 — UI에 영향을 주는 모든 `Boolean`/`enum` 값, 콘텐츠/데이터 변형, 짧은 *및* 긴 텍스트, 라이트 *및* 다크 테마, 그리고 레이아웃이 재배치될 수 있는 곳마다 width/`fontScale` preview — 모두 앱 테마로 감싼다
- [ ] 모든 `@Preview`는 별도의 preview 파일이 아니라 대상 Composable과 같은 파일에 `private` 함수로 둔다
- [ ] 범위에 따라 가시성을 설정한다: `private` / `internal` / `public`
- [ ] 정말로 필요하지 않다면 effect 핸들러를 쓰지 않는다
