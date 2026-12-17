---
name: kmp-navigation
description: |
  Kotlin Multiplatform(Android + iOS)을 위한 타입 안전한 Compose Navigation - route 객체, feature nav graph, feature 간 콜백, :composeApp에서의 연결. 내비게이션을 설정할 때, route를 정의할 때, nav graph에 새 화면을 추가할 때, feature 간에 이동할 때, 앱 모듈에서 nav graph를 연결할 때마다 이 스킬을 사용하라. "내비게이션 설정해 줘", "라우트 추가해 줘", "화면 간 이동", "내비게이션 그래프", "NavController", "타입 안전 내비게이션", "feature 간 내비게이션", "NavGraphBuilder" 같은 문구에서 트리거된다.
---

# KMP 내비게이션

## 원칙

- `@Serializable` route 객체(KotlinX Serialization)를 사용하는 **타입 안전한 내비게이션**.
- **feature마다 하나의 nav graph**를 두며, feature의 `presentation` 모듈에 정의한다.
- feature nav graph는 `:composeApp`(`commonMain`)에서, 공유 `App()` composable 안에서 조립한다.
- feature **내부**의 내비게이션은 feature nav graph로 전달된 `NavController`를 사용한다.
- feature 간 내비게이션은 **콜백**을 사용해 feature들을 분리된 상태로 유지한다.

---

## 의존성

`commonMain`에서 멀티플랫폼 내비게이션 아티팩트를 사용하라(`cmp.feature` 컨벤션 플러그인이 추가한다):

```
org.jetbrains.androidx.navigation:navigation-compose
```

공유 코드에서 `androidx.navigation:navigation-compose`를 사용하지 **마라** — Android 전용이다. import는 그대로다(`androidx.navigation.NavController`, `androidx.navigation.NavGraphBuilder`, `androidx.navigation.compose.NavHost`, `androidx.navigation.compose.composable`, `androidx.navigation.compose.navigation`, `androidx.navigation.toRoute`). route를 선언하는 모든 모듈에는 KotlinX Serialization 플러그인이 필요하다(`kmp.library`가 적용한다).

---

## Route 객체

route는 feature의 `presentation` 모듈에서 `@Serializable` object나 data class로 정의하라:

```kotlin
// feature:notes:presentation
@Serializable object NoteListRoute
@Serializable data class NoteDetailRoute(val noteId: String)
```

파라미터가 없는 화면에는 `data object`를, 인자가 있는 화면에는 `data class`를 사용하라.

---

## Feature Nav Graph

각 feature는 `NavGraphBuilder` 확장 함수를 노출한다:

```kotlin
// feature:notes:presentation
fun NavGraphBuilder.notesGraph(
    navController: NavController,
    onNavigateToEditor: (String) -> Unit  // callback for cross-feature navigation
) {
    navigation<NoteListRoute>(startDestination = NoteListRoute) {
        composable<NoteListRoute> {
            NoteListRoot(
                onNavigateToDetail = { navController.navigate(NoteDetailRoute(it)) }
            )
        }
        composable<NoteDetailRoute> { backStackEntry ->
            val route: NoteDetailRoute = backStackEntry.toRoute()
            NoteDetailRoot(
                noteId = route.noteId,
                onNavigateToEditor = onNavigateToEditor
            )
        }
    }
}
```

---

## `:composeApp`에서의 연결

모든 feature nav graph는 한곳에서 조립한다:

```kotlin
// :composeApp — commonMain, inside App()
val navController = rememberNavController()
NavHost(navController, startDestination = NoteListRoute) {
    notesGraph(
        navController = navController,
        onNavigateToEditor = { navController.navigate(EditorRoute(it)) }
    )
    editorGraph(navController)
}
```

feature 간 내비게이션은 항상 람다 콜백으로 표현한다 — 다른 feature 모듈에서 route를 import하는 방식은 절대 쓰지 않는다.

---

## 인자 전달

단순한 스칼라 인자에는 `@Serializable data class` route를 사용하라:

```kotlin
@Serializable data class NoteDetailRoute(val noteId: String)

// Navigate
navController.navigate(NoteDetailRoute(noteId = "abc123"))

// Receive
composable<NoteDetailRoute> { backStackEntry ->
    val route: NoteDetailRoute = backStackEntry.toRoute()
    // route.noteId available here
}
```

내비게이션으로 복잡한 객체를 전달하지 마라 — ID를 전달하고 목적지 ViewModel에서 데이터를 불러와라.

---

## 플랫폼별 동작

- **뒤로 가기 내비게이션**: Android 시스템 뒤로 가기와 예측형 뒤로 가기는 평소처럼 동작한다. iOS에서는 가장자리 스와이프 뒤로 가기 제스처를 내비게이션 라이브러리가 처리한다 — 추가 코드가 없다. iOS에는 시스템 뒤로 가기 버튼이 없으므로, 루트가 아닌 모든 화면은 상단 바에 보이는 뒤로 가기 버튼이 필요하다.
- **뒤로 가기 가로채기**: `androidx.activity.compose.BackHandler`는 `commonMain`에서 사용할 수 없다. `org.jetbrains.compose.ui:ui-backhandler`의 멀티플랫폼 back handler를 사용하라.
- **딥 링크**: route는 공유된다. 들어오는 URL은 플랫폼별로 도착하며(`:androidApp`에서는 `Intent`, iOS 앱에서는 `onOpenURL`) 공유 `NavController`로 전달된다.
- **`:androidApp`에는 내비게이션 코드가 없다** — `App()`을 호스팅할 뿐이다.

---

## 명명 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| Nav route | `<Screen>Route` | `NoteListRoute`, `NoteDetailRoute` |
| Feature nav graph | `NavGraphBuilder`에 대한 `<feature>Graph(...)` | `notesGraph(...)` |

---

## 체크리스트: 새 feature에 내비게이션 추가하기

- [ ] `feature:presentation`에 화면마다 `@Serializable` route 객체를 정의한다
- [ ] feature nav graph 함수(`NavGraphBuilder.<feature>Graph(...)`)를 추가한다
- [ ] feature 내부 내비게이션을 위해 `NavController`를 전달한다
- [ ] feature 간 목적지는 람다 콜백으로 노출한다(route를 직접 import하지 않는다)
- [ ] `:composeApp`의 `NavHost`에서 nav graph와 feature 간 콜백을 연결한다
- [ ] 루트가 아닌 모든 화면에는 보이는 뒤로 가기 버튼이 있다(iOS에는 시스템 뒤로 가기가 없다)
