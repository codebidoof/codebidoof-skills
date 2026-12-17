---
name: android-compose-architecture
description: |
  Android/KMP용 Compose 화면 수준 아키텍처 - 안정성(stability), 리컴포지션 전략, 상태 소유권, 사이드 이펙트, lazy 레이아웃, 지연된 상태 읽기(deferred state read), TextField 상태 디스패치. Compose 화면의 구조를 설계하거나, 화면 수준에서 리컴포지션을 최적화하거나, ViewModel과 Composable 간 상태 소유권을 결정하거나, 사이드 이펙트를 추가하거나, lazy 레이아웃을 구성하거나, 화면 수준의 성능 결정을 내릴 때마다 이 스킬을 사용하라. 이 스킬은 개별 컴포넌트를 만드는 방법이 아니라 화면을 어떻게 구성하는지에 관한 것이다 — 컴포넌트 구성은 android-compose-components를 참고하라. "리컴포지션", "안정성", "@Stable", "LaunchedEffect", "DisposableEffect", "LazyColumn 성능", "collectAsStateWithLifecycle", "derivedStateOf", "화면 레이아웃", "Compose 성능", "지연된 상태 읽기", "상태 소유권" 같은 문구에 트리거된다.
---

# Android / KMP Compose 화면 아키텍처

## 핵심 원칙

UI는 멍청하다. Composable은 상태를 렌더링하고 사용자 동작을 전달할 뿐이다 — 그 이상은 없다. 모든 상태는 ViewModel에 있다. 모든 로직은 ViewModel, 도메인, 또는 데이터 레이어에 있다. Compose 코드에는 비즈니스 로직과 데이터 변환이 전혀 없어야 하며, 사이드 이펙트는 최소한이어야 한다.

---

## 안정성과 리컴포지션

최신 Compose에서는 strong skipping 모드가 기본으로 활성화되어 있다 — 명시적으로 opt-in할 필요가 없다.

Compose 컴파일러가 불안정하다고 간주하는 필드(예: `List`, `Map`, `Set`, 인터페이스, 추상 타입)가 포함된 경우에만 상태 data class에 `@Stable`을 붙여라. 모든 필드가 원시 타입, `String`, 또는 그 밖의 안정적인 타입이라면 어노테이션은 필요 없다.

```kotlin
// Needs @Stable — contains a List (unstable by default)
@Stable
data class NoteListState(
    val notes: List<NoteUi> = emptyList(),
    val isLoading: Boolean = false
)

// No annotation needed — all fields are stable
data class NoteDetailState(
    val title: String = "",
    val body: String = "",
    val isSaving: Boolean = false
)
```

---

## 상태 소유권

모든 상태는 ViewModel에 있다. 애플리케이션 상태에 `remember`나 `rememberSaveable`을 사용하지 마라 — 그것은 ViewModel의 `StateFlow`에 속하며 `collectAsStateWithLifecycle()`을 통해 노출된다.

유일한 예외는 프레임워크가 컴포지션 안에 보관하도록 요구하는 Compose 내부 상태로, `LazyListState`, `ScrollState`, `PagerState` 등이 있다. 이런 경우에는 필요에 따라 `remember*`를 사용하라:

```kotlin
// Acceptable — Compose-owned UI state
val lazyListState = rememberLazyListState()

// Reacting to Compose-owned state with derivedStateOf
val showScrollToTop by remember {
    derivedStateOf { lazyListState.firstVisibleItemIndex > 5 }
}
```

`derivedStateOf`는 Compose 내부 상태가 파생 값을 결정하는 이런 드문 시나리오에서만 사용해야 한다. 파생을 ViewModel에서 할 수 있다면 그렇게 해야 한다.

ViewModel 상태는 **항상** 라이프사이클을 인식하며 수집하라:
```kotlin
val state by viewModel.state.collectAsStateWithLifecycle()
```

---

## 사이드 이펙트

가능하면 사이드 이펙트를 피해야 한다. ViewModel이 Action을 통해 처리할 수 있는 일이라면, Composable에서 사이드 이펙트를 사용하는 대신 그렇게 하라.

사이드 이펙트가 정말로 필요할 때(예: ViewModel에 대응하는 것이 없는 Android 라이프사이클 API와 상호작용할 때)는 Screen Composable을 깔끔하게 유지하기 위해 전용 Composable로 추출하라:

```kotlin
// Extracted into its own composable
@Composable
fun ObserveLifecycle(onStart: () -> Unit, onStop: () -> Unit) {
    val lifecycleOwner = LocalLifecycleOwner.current
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_START -> onStart()
                Lifecycle.Event.ON_STOP -> onStop()
                else -> Unit
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
    }
}
```

`LaunchedEffect`는 정말로 필요할 때는 허용되지만, 먼저 그 작업이 ViewModel에 속하는지 따져 보라. 커스텀 `CompositionLocal`은 사용하지 마라.

---

## Lazy 레이아웃

명백한 고유 식별자가 있으면 lazy 리스트 아이템에 `key`를 추가하라. 어떤 속성이 고유한지 불분명하다면 억지로 추가하지 마라:

```kotlin
LazyColumn {
    items(
        items = state.notes,
        key = { it.id }  // id is clearly unique
    ) { note ->
        NoteItem(note = note, onClick = { onAction(OnNoteClick(note.id)) })
    }
}
```

---

## 애니메이션 — 리컴포지션 회피

리컴포지션을 일으키는 애니메이션을 피하라. 리컴포지션 레이어 아래에서 애니메이션하는 방식을 선호하라:

- **`graphicsLayer`** — alpha, scale, rotation, translation용
- **Offset 람다** — 위치 변경용(`offset { ... }`)
- **`Canvas`** — 애니메이션되는 커스텀 그리기용
- **`animateFloatAsState` + `graphicsLayer`** — float를 애니메이션하고 graphicsLayer에서 적용

```kotlin
// Good — animates without recomposition
val alpha by animateFloatAsState(if (state.isVisible) 1f else 0f)
Box(
    modifier = Modifier.graphicsLayer { this.alpha = alpha }
)

// Bad — causes recomposition on every frame
Box(
    modifier = Modifier.alpha(animatedAlpha)
)
```

**지연된 상태 읽기(deferred state read):** 어떤 값이 애니메이션을 구동할 때는 값을 직접 읽지 말고 람다로 전달하라. 이렇게 하면 상태 읽기가 layout/draw 단계로 지연되어 리컴포지션을 피할 수 있다:

```kotlin
// Good — deferred read
fun Modifier.animatedOffset(offsetProvider: () -> IntOffset) =
    offset { offsetProvider() }

// Bad — immediate read causes recomposition
fun Modifier.animatedOffset(offset: IntOffset) =
    offset(x = offset.x.dp, y = offset.y.dp)
```

---

## TextField

텍스트 입력 상태는 ViewModel에 있다. 모든 키 입력은 Action을 디스패치한다:

```kotlin
// In the Screen composable
TextField(
    value = state.title,
    onValueChange = { onAction(NoteEditorAction.OnTitleChange(it)) }
)
```

ViewModel은 Action에 대한 응답으로 상태를 업데이트한다(선택적으로 `SavedStateHandle`에 영속화한다) — 전체 패턴은 **android-presentation-mvi** 스킬을 참고하라.

---

## 화면 Preview

모든 Screen Composable에는 현실적인 상태를 보여 주는 의미 있는 `@Preview`가 최소 하나 있어야 한다:

```kotlin
@Preview
@Composable
private fun NoteListScreenPreview() {
    AppTheme {
        NoteListScreen(
            state = NoteListState(
                notes = listOf(
                    NoteUi("1", "Meeting notes", "Mar 15"),
                    NoteUi("2", "Shopping list", "Mar 14")
                )
            ),
            onAction = {}
        )
    }
}
```

Preview가 실제 모습을 반영하도록 앱 테마로 감싸라. 빈 상태가 아니라 현실적인 샘플 데이터를 사용하라(빈 상태를 특별히 미리 보는 경우는 제외).

컴포넌트 수준의 preview 규칙(의미 있는 상태마다 preview 하나, 별도 함수)은 **android-compose-components**를 참고하라.

---

컴포넌트 구성 규칙(IconButton 래핑, 크기 지정, 디자인 시스템 재사용, 아이콘, 문자열 리소스, 상태별 preview)은 **android-compose-components**를 참고하라.
