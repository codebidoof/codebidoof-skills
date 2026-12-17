# HTML 빌드: 파일, 마크업 계약, 검증, 게시

## 폴더 레이아웃

```
docs/design/
  brief.md                      interview answers, decisions, artifact URLs (resume point)
  tokens.json                   final tokens of the chosen direction (phase 3)
  options/round-N/
    option-a.tokens.json …      one per option in that round
    src/                        index.html (from options.template.html), viewer.*, components.css, options.css
    options.html                built, open locally
    .artifact/options.html      built fragment, publish this one
  src/
    index.html                  from assets/index.template.html
    viewer.css, viewer.js       copied from assets/ unchanged
    components.css              from assets/components.css, restyled to the direction
    app.css                     feature-specific pieces, tokens only
    pages/system.html           design system page
    pages/shell.html            app shell & global states (404, offline, session expired, navigation)
    pages/<feature>.html        one per feature
  design.html                   built, self-contained, open locally by double-click
  .artifact/design.html         built fragment, publish this one
```

소스는 각 페이지가 정확하게 편집할 수 있을 만큼 작게 유지되고 기능들을 병렬로 작성할 수 있도록 partial로 나뉜다. 빌드는 모든 것을 하나의 자체 완결형 파일로 인라인한다.

## 빌드

```bash
T=~/.claude/skills/design/scripts/design_tools.py
python3 $T build docs/design/src/index.html docs/design/design.html
```

소스 파일의 디렉티브:
- `<!-- include: path -->`는 파일을 인라인한다(경로는 포함하는 파일 기준 상대 경로).
- `<!-- tokens: ../tokens.json [scope=.opt-a] [id=opt-a] -->`는 토큰 CSS, 폰트와 아이콘 로더, 그리고 뷰어가 파운데이션을 렌더링하는 데 쓰는 JSON 블롭을 주입한다. `scope`가 없으면 토큰은 페이지 전체에 적용되고 테마 토글을 따른다. `scope`가 있으면 해당 셀렉터 안에서만 적용된다(옵션 페이지).

빌드는 다음 경우에 아무것도 쓰지 않고 실패한다:
- 대비 쌍 중 하나라도 AA에 미달할 때,
- `viewer.*` 외의 소스 파일이 CSS, `style` 속성, 또는 SVG `fill`/`stroke` 속성에 하드코딩된 색상(`#hex`, `rgb()`, `hsl()`, `oklch()`…)을 가질 때. 의도적인 예외를 위한 탈출구: 같은 줄에 `lint-ok`를 넣고 브리프에 이유를 적어라,
- SVG 프레젠테이션 속성이 `var()`를 사용할 때(`fill="var(--x)"`는 조용히 동작하지 않는다. `style="fill:var(--x)"`를 사용하라),
- CSS 변수가 정의되지 않은 채 사용될 때(토큰 오타를 잡는다),
- 페이지가 `<title>`로 시작하지 않을 때.

## 마크업 계약 (viewer.js가 이해하는 것)

설정, `index.html` 안에:
```html
<script>window.DESIGN = { app: "Tasky", mode: "design", themes: ["light","dark"], viewports: ["phone","desktop"] };</script>
```
`themes`와 `viewports`는 브리프에서 온다. 사용 가능한 뷰포트: `phone` (390×844), `phone-landscape` (844×390), `tablet` (820×1180), `desktop` (1280×800). 하나의 상태는 `.v-state`에 `data-viewport="phone-landscape"`를 붙여 자기 프레임을 고정할 수 있으므로, 가로 변형이 같은 화면의 세로 상태 옆에 놓인다. 창보다 넓은 프레임은 맞게 축소된다.

페이지와 화면:
```html
<section class="v-page" data-page="tasks" data-title="Tasks" data-group="Features">
  <h1>Tasks</h1><p class="v-lead">…</p>
  <article class="v-screen" data-screen="list" data-title="Task list" data-purpose="Primary action: add a task.">
    <div class="v-state" data-state="loaded" data-label="Loaded" data-trigger="Tasks fetched">
      <div class="app"> …screen markup… </div>
    </div>
    <div class="v-state" data-state="offline" data-label="Offline (cached)" data-trigger="…" data-note="T4 …"> … </div>
  </article>
</section>
```
뷰어는 사이드바를 만들고(`data-group`으로 그룹화) 화면의 모든 상태를 한 번에 나란히 보여주며, 각 상태는 자기 기기 프레임 안에 있고 그 아래에 레이블, 트리거, 메모가 있다. 화면을 리뷰하려고 탭을 클릭해 넘길 필요가 없다. 툴바의 Small / Medium / Large 컨트롤이 모든 프레임의 크기를 조절한다(URL의 `?size=small|large`. medium이 기본값). 각 상태의 루트는 `<div class="app">`이며, 배경, 텍스트 색상, 본문 서체를 적용한다.

딥 링크: `#page/screen/state?theme=dark&viewport=phone`. 뷰어는 해당 상태의 프레임으로 스크롤하고 잠깐 외곽선을 표시한다. 스크린샷을 찍을 때와 사용자에게 어디를 보라고 알려줄 때 사용하라.

프로토타입 인터랙션(브리프에서 합의한 핵심 흐름에 사용하라):
- `data-goto="page/screen/state"`는 다른 화면과 상태로 이동한다.
- `data-state-to="state"`는 같은 화면의 다른 상태로 이동한다(예: submit → submitting): 해당 프레임으로 스크롤하고 외곽선을 표시하며, 원래 프레임에서 열린 오버레이를 닫는다.
- `data-open="#id"`는 같은 프레임 안의 숨겨진 오버레이를 보여준다(각 상태가 자기 프레임이므로 id는 상태 안에서만 고유하면 된다). `data-close`는 가장 가까운 `[data-overlay]`를 숨긴다. Escape는 `data-dismissible="false"`가 아니면 오버레이를 닫는다.
- `data-snackbar="#id"`는 같은 프레임의 숨겨진 스낵바를 `data-duration` ms 동안 보여준다(기본값 5000).

뷰포트별 레이아웃: 프레임은 CSS 컨테이너이므로, 반응형 변경에는 `app.css`/`components.css`에서 `@container (min-width: 700px) { … }`를 사용하라. 뷰포트마다 구조가 다르면(폰에서는 하단 내비게이션, 데스크톱에서는 사이드바) 둘 다 렌더링하고 `data-only="phone"` / `data-only="desktop tablet"`로 표시하라.

아이콘: `<i data-icon="name"></i>`, 방향의 아이콘 세트로 변환된다. 일러스트레이션: `style="fill:var(--color-…)"`나 클래스로 색을 지정한 인라인 `<svg>`, 장식용일 때는 항상 `aria-hidden="true"`.

파운데이션 렌더러(디자인 시스템 페이지와 옵션 페이지. 콘텐츠는 토큰으로부터 생성되니 견본을 손으로 쓰지 마라):
`<div data-render="primitives|roles|contrast|type|space|radius|elevation|icons"></div>`. `type`은 `data-sample="…"`을, `icons`는 `data-names="a,b,c"`를 받는다. 옵션 페이지에서는 각 옵션 섹션이 `data-tokens="opt-a"`를 가지므로 그 안의 렌더러와 아이콘은 해당 옵션의 토큰을 사용한다.

테마 패널: 어떤 요소에든 `data-theme-panel="light|dark"`를 붙이면 그 안에서 해당 테마가 강제된다(옵션 페이지의 라이트/다크 나란히 프레임).

## 검증 (사용자에게 넘기기 전에 매번)

1. 빌드가 통과해야 한다.
2. 바뀐 부분을 두 테마와 브리프의 모든 뷰포트로 스크린샷 찍고 살펴보라:
   ```bash
   python3 $T shot docs/design/design.html '#ds?theme=light' /tmp/…/ds-light.png --height 2400
   python3 $T shot docs/design/design.html '#tasks/list/stress?theme=dark&viewport=phone' /tmp/…/list-dark.png --height 1300
   ```
   스크린샷은 저장소가 아니라 세션의 scratchpad 디렉터리에 두어라. PNG에 `Read`를 사용하라. 확인할 것: 잘림, 넘침, FAB 위의 텍스트, 다크에서 잘못된 색상, 누락된 아이콘(빈 상자 = 해당 세트에 맞지 않는 아이콘 이름), 대체 폰트로 떨어짐.
3. `design-principles.md` §9의 자체 리뷰 질문을 실행하라.

화면이 많으면, 메인 컨텍스트에서 수십 장의 이미지를 읽는 대신 기능마다 서브에이전트를 하나씩 두어 모든 상태를 스크린샷 찍고 문제를 보고하게 해서 리뷰를 분산하라.

## 게시

빌드된 **프래그먼트**(`.artifact/design.html`, `.artifact/options.html`)를 게시하라. 독립 실행 파일은 절대 게시하지 마라: Artifact 도구는 페이지를 자체 `<!doctype html>` 골격으로 감싼다. Artifact 도구 자체의 규칙을 따르라(먼저 quickstart나 artifact-design 스킬을 요구할 수 있다. 페이지 구조에 대해서는 이 스킬의 레이아웃이 계속 권위를 갖는다).

- 첫 게시: `icon`("palette"가 잘 맞는다)과 한 문장짜리 `description`을 전달하라. 반환된 URL을 `brief.md`에 저장하라.
- 변경 후 재게시: 같은 `file_path`를 사용하면 URL이 유지된다. 새 대화에서는 저장된 `url`을 전달하라(그리고 도구가 요구하는 대로 먼저 산출물을 읽어라).
- 코멘트를 통한 피드백: 요청받으면 `action: "comments"`로 읽고, `src/`에서 고치고, 다시 빌드하고, 다시 게시하고, 활성화된 각 스레드에 짧게 답하고 해결 처리하라. Claude에게 전송되지 않은 스레드는 열린 채로 남는다. 어떤 것인지 사용자에게 알려라.
