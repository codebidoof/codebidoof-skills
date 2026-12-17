---
name: kmp-compose-architecture
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 Compose Multiplatform 화면 수준 아키텍처 - 안정성, 리컴포지션 전략, 상태 소유권, 사이드 이펙트, lazy 레이아웃, 지연된 상태 읽기, TextField 상태 디스패치. Compose 화면의 구조를 설계할 때, 화면 수준에서 리컴포지션을 최적화할 때, ViewModel과 composable 사이의 상태 소유권을 결정할 때, 사이드 이펙트를 추가할 때, lazy 레이아웃을 구성할 때, 화면 수준의 성능 결정을 내릴 때마다 이 스킬을 사용하라. 이 스킬은 개별 컴포넌트를 만드는 방법이 아니라 화면을 어떻게 구성하는지에 관한 것이다 — 컴포넌트 구성은 kmp-compose-components를 참고하라. "리컴포지션", "안정성", "@Stable", "LaunchedEffect", "DisposableEffect", "LazyColumn 성능", "collectAsStateWithLifecycle", "derivedStateOf", "화면 레이아웃", "Compose 성능", "지연된 상태 읽기", "상태 소유권" 같은 문구에서 트리거된다.
---

# KMP Compose 화면 아키텍처

모든 화면은 `commonMain`에서 **Compose Multiplatform**으로 작성하며 Android와 iOS에서 실행된다. import는 `androidx.compose.*` / `androidx.lifecycle.*`를 그대로 유지하고, 아티팩트는 JetBrains의 것(`org.jetbrains.compose.*`, `org.jetbrains.androidx.lifecycle:*`)을 사용한다 — **kmp-module-structure**를 참고하라.

## 핵심 원칙

UI는 멍청하다. Composable은 상태를 렌더링하고 사용자 액션을 전달할 뿐 — 그 이상은 하지 않는다. 모든 상태는 ViewModel에 있다. 모든 로직은 ViewModel, 도메인, 또는 데이터 레이어에 있다. Compose 코드에는 비즈니스 로직과 데이터 변환이 전혀 없어야 하며, 사이드 이펙트는 최소한이어야 한다.

---

## 안정성과 리컴포지션

최신 Compose에서는 strong skipping 모드가 기본으로 활성화되어 있다 — 명시적으로 opt-in할 필요가 없다.

상태 data class에 Compose 컴파일러가 불안정하다고 간주하는 필드(예: `List`, `Map`, `Set`, 인터페이스, 추상 타입)가 포함된 경우에만 `@Stable`을 붙여라. 모든 필드가 원시 타입, `String`, 또는 다른 안정적인 타입이라면 어노테이션이 필요 없다.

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

유일한 예외는 프레임워크가 컴포지션 안에서 보유하도록 요구하는 Compose 내부 상태로, `LazyListState`, `ScrollState`, `PagerState` 같은 것이다. 이런 경우에는 필요에 따라 `remember*`를 사용하라:

```kotlin
// Acceptable — Compose-owned UI state
val lazyListState = rememberLazyListState()

// Reacting to Compose-owned state with derivedStateOf
val showScrollToTop by remember {
    derivedStateOf { lazyListState.firstVisibleItemIndex > 5 }
}
```

`derivedStateOf`는 Compose 내부 상태가 파생 값을 결정하는 이런 드문 상황에서만 사용해야 한다. 파생이 ViewModel에서 일어날 수 있다면 ViewModel에서 해야 한다.

ViewModel 상태는 항상 생명주기를 인식하며 수집하라:
```kotlin
// import androidx.lifecycle.compose.collectAsStateWithLifecycle
// artifact: org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose
val state by viewModel.state.collectAsStateWithLifecycle()
```

이는 iOS에서도 생명주기를 인식한다: Compose Multiplatform은 iOS 앱 생명주기를 `Lifecycle`에 매핑한다(앱이 백그라운드로 가면 `ON_STOP`, 돌아오면 `ON_START`).

---

## 사이드 이펙트

가능하면 사이드 이펙트를 피해야 한다. ViewModel이 Action을 통해 처리할 수 있는 일이라면, composable에서 사이드 이펙트를 사용하는 대신 그렇게 하라.

사이드 이펙트가 정말로 필요한 경우(예: ViewModel에 대응하는 것이 없는 `Lifecycle` API와 상호작용할 때), Screen composable을 깔끔하게 유지하기 위해 전용 composable로 추출하라:

```kotlin
// Extracted into its own composable
@Composable
fun ObserveLifecycle(onStart: () -> Unit, onStop: () -> Unit) {
    // import androidx.lifecycle.compose.LocalLifecycleOwner (multiplatform),
    // NOT androidx.compose.ui.platform.LocalLifecycleOwner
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

`LaunchedEffect`는 정말 필요할 때는 허용되지만, 먼저 그 작업이 ViewModel에 속하는 것은 아닌지 따져 보라. 커스텀 `CompositionLocal`은 사용하지 마라.

플랫폼 API가 필요한 사이드 이펙트(권한, 공유 시트, 햅틱, URL 열기)는 절대 Screen composable 안에서 플랫폼에 따라 분기하지 않는다. Koin으로 제공되는 인터페이스나 `expect`/`actual` 함수 뒤에 두어라. `LocalContext`, `LocalConfiguration`, `androidx.activity.compose.*`(`BackHandler`, `rememberLauncherForActivityResult`)는 `commonMain`에 존재하지 않는다.

---

## Lazy 레이아웃

명확한 고유 식별자가 있을 때는 lazy 리스트 아이템에 `key`를 추가하라. 어떤 프로퍼티가 고유한지 불분명하다면 억지로 넣지 마라:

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

리컴포지션을 유발하는 애니메이션을 피하라. 리컴포지션 레이어 아래에서 애니메이션하는 방식을 선호하라:

- **`graphicsLayer`** — alpha, scale, rotation, translation용
- **Offset 람다** — 위치 변경용(`offset { ... }`)
- **`Canvas`** — 애니메이션되는 커스텀 드로잉용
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

**지연된 상태 읽기:** 어떤 값이 애니메이션을 결정할 때는 그 값을 직접 읽지 말고 람다로 전달하라. 이렇게 하면 상태 읽기가 레이아웃/드로우 단계로 지연되어 리컴포지션을 피할 수 있다:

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

텍스트 입력 상태는 ViewModel에 있다. 키 입력마다 Action을 디스패치한다:

```kotlin
// In the Screen composable
TextField(
    value = state.title,
    onValueChange = { onAction(NoteEditorAction.OnTitleChange(it)) }
)
```

ViewModel은 Action에 응답하여 상태를 업데이트한다(그리고 선택적으로 `SavedStateHandle`에 저장한다) — 전체 패턴은 **kmp-presentation-mvi** 스킬을 참고하라.

---

## 화면 프리뷰

모든 Screen composable에는 현실적인 상태를 보여 주는 의미 있는 `@Preview`가 최소 하나 있어야 한다. 프리뷰는 `commonMain`에서 화면 옆에 두며, Android Studio가 Android 타깃을 통해 렌더링한다:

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

프리뷰가 실제 모습을 반영하도록 앱 테마로 감싸라. 빈 상태가 아니라 현실적인 샘플 데이터를 사용하라(빈 상태를 특별히 프리뷰하는 경우는 제외).

컴포넌트 수준의 프리뷰 규칙(의미 있는 상태마다 하나의 프리뷰, 별도의 함수)은 **kmp-compose-components**를 참고하라.

---

컴포넌트 구성 규칙(IconButton 감싸기, 크기 지정, 디자인 시스템 재사용, 아이콘, 문자열 리소스, 상태별 프리뷰)은 **kmp-compose-components**를 참고하라.
