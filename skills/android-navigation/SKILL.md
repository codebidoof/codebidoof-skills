---
name: android-navigation
description: |
  Android/KMP를 위한 type-safe Compose Navigation - 라우트 객체, 기능별 내비게이션 그래프, 기능 간 콜백, :app에서의 연결. 내비게이션을 설정하거나, 라우트를 정의하거나, 내비게이션 그래프에 새 화면을 추가하거나, 기능 간에 이동하거나, 앱 모듈에서 내비게이션 그래프를 연결할 때마다 이 스킬을 사용하라. "내비게이션 설정해 줘", "라우트 추가해 줘", "화면 간 이동", "내비게이션 그래프", "NavController", "타입 안전 내비게이션", "feature 간 내비게이션", "NavGraphBuilder" 같은 문구에 트리거된다.
---
 
# Android / KMP 내비게이션
 
## 원칙
 
- `@Serializable` 라우트 객체(KotlinX Serialization)를 사용한 **type-safe 내비게이션**.
- **기능당 하나의 내비게이션 그래프**, 기능의 `presentation` 모듈에 정의한다.
- 기능별 내비게이션 그래프는 `:app`에서 조립된다.
- 기능 **내부**의 내비게이션은 기능 내비게이션 그래프에 전달된 `NavController`를 사용한다.
- 기능 간 내비게이션은 **콜백**을 사용하여 기능들을 분리된 상태로 유지한다.
 
---
 
## 라우트 객체
 
라우트는 기능의 `presentation` 모듈에서 `@Serializable` 객체 또는 data class로 정의하라:
 
```kotlin
// feature:notes:presentation
@Serializable object NoteListRoute
@Serializable data class NoteDetailRoute(val noteId: String)
```
 
매개변수가 없는 화면에는 `data object`를, 인자가 있는 화면에는 `data class`를 사용하라.
 
---
 
## 기능 내비게이션 그래프
 
각 기능은 `NavGraphBuilder` 확장 함수를 노출한다:
 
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
 
## `:app`에서 연결하기
 
모든 기능 내비게이션 그래프는 한곳에서 조립된다:
 
```kotlin
// :app
NavHost(navController, startDestination = NoteListRoute) {
    notesGraph(
        navController = navController,
        onNavigateToEditor = { navController.navigate(EditorRoute(it)) }
    )
    editorGraph(navController)
}
```
 
기능 간 내비게이션은 항상 람다 콜백으로 표현한다 — 다른 feature 모듈에서 라우트를 import하는 방식은 절대 쓰지 않는다.
 
---
 
## 인자 전달
 
단순한 스칼라 인자에는 `@Serializable data class` 라우트를 사용하라:
 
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
 
내비게이션을 통해 복잡한 객체를 전달하지 마라 — ID를 전달하고 목적지 ViewModel에서 데이터를 로드하라.
 
---
 
## 명명 규칙
 
| 대상 | 규칙 | 예시 |
|---|---|---|
| 내비게이션 라우트 | `<Screen>Route` | `NoteListRoute`, `NoteDetailRoute` |
| 기능 내비게이션 그래프 | `NavGraphBuilder`의 `<feature>Graph(...)` | `notesGraph(...)` |
 
---
 
## 체크리스트: 새 기능에 내비게이션 추가
 
- [ ] `feature:presentation`에서 각 화면에 대한 `@Serializable` 라우트 객체를 정의한다
- [ ] 기능 내비게이션 그래프 함수를 추가한다 (`NavGraphBuilder.<feature>Graph(...)`)
- [ ] 기능 내부 내비게이션을 위해 `NavController`를 전달한다
- [ ] 기능 간 목적지는 람다 콜백으로 노출한다 (라우트를 직접 import하지 않는다)
- [ ] `:app`의 `NavHost`에서 내비게이션 그래프와 기능 간 콜백을 연결한다
 