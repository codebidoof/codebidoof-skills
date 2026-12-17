---
name: android-preview-figma-verify
description: |
  렌더링된 단일 Compose @Preview를 단일 Figma 프레임과 비교하고
  시각적/구조적 차이를 심각도별로 등급을 매긴 이슈 목록으로
  호출한 에이전트에게 보고한다. 디바이스나 에뮬레이터가 **전혀** 필요 없다 — android CLI의
  `render-compose-preview`를 통해 Android Studio에서 바로 프리뷰를 렌더링하므로,
  가로 모드, 태블릿, 상태별 프리뷰를 포함한 모든 @Preview에서 동작한다.
  호출한 에이전트가 정확한 프리뷰(파일 + Composable 이름)와 정확한 Figma 프레임(node-id가 포함된 URL)을
  **둘 다** 제공한다. 이 스킬은 짝을 절대 추측하지 않는다. Figma를 단일 진실 공급원으로
  취급한다. 보고만 한다 — 코드를 절대 수정하지 않는다.
  호출자가 앱을 실행하지 **않고** Compose 프리뷰를 디자인과 대조하려 할 때마다
  이 스킬을 사용하라: "이 프리뷰를 Figma와 비교해 줘", "<SomethingPreview>를 node-id ...와 대조해 검증해 줘", "이 프리뷰가 디자인과 일치해?",
  "프리뷰를 렌더링해서 Figma와 diff해 줘", "내 Compose 프리뷰를 목업과 대조해 확인해 줘", 또는 화면을 만들거나 변경한 뒤 검증할 Figma
  프레임이 있고 디바이스가 연결되어 있지 않을 때. 디바이스/에뮬레이터에서 **실제로** 실행 중인
  화면과 대조하려면 대신 android-ui-screenshot-verify(시각적)
  또는 android-ui-verify(구조적/uiautomator)를 사용하라.
---

# Compose 프리뷰 ↔ Figma 프레임 검증

Compose `@Preview` 하나를 이미지로 렌더링하고, Figma 프레임 하나를 가져와,
차이를 심각도별 등급 목록으로 보고한다. 호출한 에이전트가 코드를 고치고
필요하면 다시 호출한다. **이 스킬은 보고만 한다 — Compose 코드를 절대 수정하지 않는다.**

핵심은 앱을 빌드하거나 배포하기도 *전에* 디자인 드리프트를 잡아내는 것이다.
Android Studio에서 프리뷰를 직접 렌더링하므로, 디바이스에서 도달하기 번거로운
상태들(오류 콜아웃, 빈 상태, 특정 다중 선택 조합, 가로 모드, 태블릿)도 확인할 수 있다 — 각각이 자신만의
`@Preview`를 가지며, 호출자가 이 스킬에 정확히 그 프리뷰를 지정한다.

## 형제 스킬들과의 차이

| | 이 스킬 | `android-ui-screenshot-verify` | `android-ui-verify` |
|---|---|---|---|
| 소스 | 렌더링된 `@Preview` 이미지 | 실제 디바이스 스크린샷 | 실제 디바이스 uiautomator XML |
| 디바이스 필요 여부 | **아니오** | 예 | 예 |
| 잡아내는 것 | 텍스트, 색상, 아이콘, 간격, 모서리 반경, 구조 | 겹침, 잘림, 색상, 아이콘 | 계층 구조, 텍스트, dp 크기 |

실행 중인 앱이 없고 — 소스 코드, 프리뷰, Figma 프레임만 있을 때
이 스킬을 선택하라.

## 이 스킬이 피하도록 설계된 환각 위험

*잘못된* 프리뷰를 *잘못된* 프레임과 비교하거나, 상태가 프레임의 상태와 맞지 않는
프리뷰를 비교하면, 보고하는 모든 "차이"는 호출한 에이전트가 존재하지 않는 버그를
쫓게 만드는 노이즈가 된다. 이를 위해 두 가지
안전장치가 있다:

1. **호출자가 짝을 선택한다.** 이 스킬은 일치하는 프리뷰를 찾으려고 코드베이스를
   검색하거나 일치하는 프레임을 찾으려고 Figma를 탐색하지 않는다. 주어진 것을
   정확히 그대로 받는다. 입력이 잘못되었다면, 그것은 호출자가 고칠 일이다.
2. **상태 일치 게이트(아래).** 단 하나의 발견 사항이라도 보고하기 전에, 프리뷰가
   프레임이 묘사하는 *같은 상태*를 실제로 렌더링하는지 확인하라. "6개 중 3개 항목 선택됨"을
   보여주는 프레임은 같은 3개 항목을 선택하는 프리뷰와
   비교해야 한다 — 그렇지 않으면 선택 차이는 결함이 아니라 상태
   노이즈다.

## 입력 (호출한 에이전트가 반드시 제공)

호출자는 짝의 양쪽을 **반드시** 제공해야 한다:

1. **Compose 프리뷰** — 파일 경로 **와** `@Preview` Composable 함수
   이름, 예:
   `feature/auth/.../signin/SignInScreen.kt` + `SignInScreenWrongCredentialsCalloutPreview`.
2. **Figma 프레임** — `node-id`가 포함된 Figma URL, 예:
   `https://www.figma.com/design/<fileKey>/Foldio?node-id=1-857`. 여기서
   `fileKey`와 `nodeId`를 추출하라(`node-id=1-857` → nodeId `1:857`).

어느 한쪽이라도 없으면, 멈추고 호출자에게 요청하라. 추측하지 마라.

## 0단계 — 사전 조건 게이트

다른 무엇을 하기 전에 환경이 이 작업을 할 수 있는지 확인하라. 확인이
실패하면, 멈추고 정확히 무엇이 빠졌는지 보고하라 — 억지로 진행하지 마라.

1. **프리뷰 렌더링이 가능한 android CLI.** `android studio check`를 실행하라.
   `android` 명령이 없다면, 사용자에게 알려라: *"This skill needs the
   `android-cli` skill (the `android` command-line tool). Install it, then
   re-invoke."* 사용하는 구체적인 기능은
   `android studio render-compose-preview`다 — `android --help` / `android
   studio --help`에 그것이 나열되지 않으면 CLI가 너무 오래된 것이다: 사용자에게
   `android update`를 실행하라고 알려라.
2. **Android Studio가 프로젝트를 연 상태로 실행 중이다.** `android studio check`는
   열린 프로젝트와 그 상태를 나열한다. 대상 프로젝트가 나타나야 하고
   `READY`여야 한다. 실행 중인 Studio 인스턴스가 없거나 프로젝트가 열려 있지 않으면,
   사용자에게 Android Studio에서 프로젝트를 열고 인덱싱이 끝날 때까지 기다리라고 알려라.
3. **고유한 프로젝트 이름.** `render-compose-preview`는 `--project=<name>`을 통해
   **이름**으로 프로젝트를 선택하며, *경로*는 거부된다. 열린 두
   프로젝트가 같은 이름을 공유하면(실제로 일어난다 — 예: 두 개의 "Foldio"
   프로젝트가 동시에 열려 있음), 모든 `--project` 값이
   `No project with name ...`으로 실패한다. `android studio check`에 중복 이름이 보이면,
   멈추고 사용자에게 의도한 하나를 제외한 모두를 닫게 한 다음 다시 호출하라.
4. **Figma MCP 접근 가능.** `mcp__plugin_figma_figma__get_design_context`
   도구를 호출할 수 있어야 한다. 그렇지 않으면 사용자에게 Figma MCP 서버를 연결하라고 알려라.

## 1단계 — 프리뷰 렌더링 (이미지 + 시맨틱)

호출자가 지정한 정확한 Composable을 렌더링하여, 이미지와
시맨틱 트리를 모두 캡처하라:

```bash
android studio render-compose-preview \
  <file-path> \
  <ComposableName> \
  --project=<ProjectName> \
  --output-image-file=/tmp/preview-figma/<ComposableName>.png \
  --print-semantics
```

- `--output-image-file`은 시각적으로 살펴볼 대상이다.
- `--print-semantics`는 렌더링된 뷰 트리를 **실제로 렌더링된
  텍스트와 경계와 함께** 출력한다. 이것은 금과 같다: 프리뷰가 실제로 어떤 상태에
  있는지(어떤 라벨, 어떤 값, 어떤 항목)를 알려주며, 이것이 상태 일치
  게이트를 이끈다. 캡처해서 보관하라.

그런 다음 PNG를 읽어 직접 확인하라.

## 2단계 — Figma 프레임 가져오기

```
mcp__plugin_figma_figma__get_design_context(nodeId=<nodeId>, fileKey=<fileKey>)
```

이 호출은 프레임 스크린샷과 함께, 비교 기준이 될 정답 값들을 담은
구조화된 코드를 반환한다: 정확한 텍스트 문자열, hex 색상, 폰트
굵기/크기, 모서리 반경, 간격, Material Symbol 아이콘 이름(예:
`folder_open`, `mark_email_read`). 디자인 토큰이 필요하면
`get_variable_defs`도 호출하라. 더 높은 해상도의 이미지가 필요하면 더 큰
`maxDimension`으로 `get_screenshot`을 호출하라.

## 3단계 — 상태 일치 게이트 (경고하되 진행)

외형을 비교하기 전에, 두 산출물이 **같은 상태**를 묘사하는지 확인하라.
렌더링된 시맨틱 텍스트 집합(1단계)을 프레임의 텍스트 및
보이는 상태(2단계)와 비교하고, 선택/토글 상태라면 *같은 특정 항목들*이
같은 조건에 있는지 검증하라.

- **상태가 일치한다** → 전체 비교로 진행하라.
- **상태가 다르다** → 그래도 진행하되:
  - 보고서 맨 위에 눈에 띄는 **STATE MISMATCH** 경고를 두고,
    각각의 구체적인 차이를 나열하라(예: "frame shows 3 of 6 list rows
    selected; preview selects 0").
  - **상태 차이로 설명되는 모든 차이는 발견 사항에서
    제외하라.** 프레임에서는 선택되어 있고 프리뷰에서는 선택되지 않았다는 이유만으로
    달라 보이는 행은 디자인 결함이 아니다 — 그것을 결함으로 보고하는 것이야말로
    이 스킬이 방지하려고 존재하는 환각이다.

이것은 "경고하되 진행"이지만 *상태를 인식한다*: 비교는 계속되지만,
상태로 인한 차이는 결코 결함으로 등급이 매겨지지 않는다.

## 4단계 — 비교

렌더링된 프리뷰를 Figma 프레임과 비교하라. **Figma가 단일
진실 공급원이다** — 구현이 다르다면, 구현의 선택이 합리적으로 보이더라도
그것은 발견 사항이다. (실제로 코드를 바꿀지는
호출자가 결정한다. 당신의 일은 충실하게 보고하는 것이다.)

### 항상 무시 (절대 발견 사항이 아님)

- **시스템 / 플랫폼 UI** — 상태 표시줄, 노치, 내비게이션 바, 그리고 특히
  **iOS 홈 인디케이터**(Figma 프레임은 흔히 iOS 크기다. 당신은
  Android를 렌더링하고 있다). 프레임에 "Home Indicator" 노드가 있을 수 있다 — 건너뛰어라.
- **텍스트 마스킹 아티팩트** — 비밀번호 글머리 점의 개수, 캐럿/커서.
- **상태 일치 게이트에서 제외된 모든 것**(3단계).

### 중점 영역, 우선순위 순

1. **텍스트 라벨** — 정확한 문자열 비교. 신호가 가장 강하다. 비용이 적고
   모호하지 않다.
2. **색상** — hex 값을 비교하라. 거의 동일한 색조에는 작은 지각적 허용 오차를
   허용하라.
3. **아이콘** — 올바른 글리프/심볼이 사용되었고 올바른 모양인지.
4. **간격 / 크기 / 위치** — 허용 오차를 허용하라(≈ ±8dp, 그리고 레이아웃이 1:1로 확대되지 않고
   재배치되는 가로 모드/태블릿에서는 *비례적으로* 판단하라). 허용 오차를 넘는
   편차만 표시하라.
5. **모서리 반경** — 허용 오차를 허용하라. 명백한 모양 변화는 표시하라.

## 심각도 기준

모든 발견 사항은 하나의 질문으로 등급을 매겨라: **이 차이가 화면을 사용하는
사람에게 어떤 영향을 주는가?** 이렇게 하면 등급 매기기가 재현 가능해진다 — 같은
차이에 대해 두 번 실행하면 같은 심각도가 나와야 한다.

- **BLOCKER** — *기능이나 의미*를 바꾸거나, 콘텐츠나 어포던스를 *제거/숨기거나*,
  아예 잘못된 화면인 경우. 예: 주요 버튼이나
  입력 필드 누락; 텍스트가 잘려 콘텐츠가 숨겨짐; *액션이 하는 일*을 바꾸는
  잘못된 아이콘 글리프나 잘못된 라벨(디자인은 보관인데
  휴지통 아이콘; 디자인은 "Save"인데 버튼에 "Delete"라고 적힘).
- **MAJOR** — 디자이너가 거부할 만큼 명백히 잘못된 콘텐츠나 외형이지만,
  화면은 여전히 사용 가능한 경우. 예: **추가되거나 누락된 요소**
  (아이콘, 구분선, 배지 — 장식용이든 아니든; 존재 여부의 차이는 항상
  최소 MAJOR); 의미는 *유지되는* 잘못된 라벨(디자인은 "PASSWORD"인데
  "PASSPHRASE"); 액션의 의미를 바꾸지 않는 잘못된 글리프; 눈에 띄는
  요소에 허용 오차를 넘는 잘못된 색상; 눈에 띄는 텍스트의 잘못된 폰트
  패밀리나 bold↔regular 굵기 뒤바뀜; **프레임과의 상태/동작
  편차**(예: 프레임은 활성/파란색인데 버튼이 비활성/회색으로 렌더링되거나,
  프레임은 선택했는데 항목이 선택되지 않은 상태로 표시됨 — Figma가 진실 공급원이므로 이것은 보고할 결함이다);
  겹침, 잘림, 또는 정렬 불량을 일으키는 허용 오차를 넘는
  간격/정렬.
- **MINOR** — 허용 오차 부근의 미묘하고 외형적인 편차: 레이아웃을 깨지 않는
  작은 색상/색조, 간격, 크기, 굵기, 모서리 반경 차이;
  순수한 타이포그래피 구두점(곧은 따옴표 vs 둥근 따옴표, en-dash vs
  하이픈, 불필요한 끝 마침표).
- **보고하지 않음** — 허용 오차 이내, 시스템/플랫폼 UI, 마스킹 아티팩트, 또는
  상태 일치 게이트에서 제외된 것.

## 보고 형식

이것을 호출한 에이전트에게 반환하라. 신호가 강하게 하라: 판정을 먼저 제시하고,
발견 사항을 심각도별로 묶어 나열하고, 각 발견 사항을 실행 가능하게 만들어라.

```
# Preview ↔ Figma verification

Preview: <ComposableName>  (<file path>)
Figma:   node <nodeId>  (<frame name>)

## State match
<✓ states match  |  ⚠ STATE MISMATCH — list each divergence; note that
state-caused differences were excluded from findings below>

## Verdict
<PASS — no BLOCKER/MAJOR findings  |  N finding(s): X BLOCKER, Y MAJOR, Z MINOR>

## Findings
- [BLOCKER] <category> — Figma <value> (node <id>) vs rendered <value>. Fix: <concrete change>
- [MAJOR]   <category> — Figma <value> (node <id>) vs rendered <value>. Fix: <concrete change>
- [MINOR]   <category> — Figma <value> (node <id>) vs rendered <value>. Fix: <concrete change>

## Verified matching
<short bullet list of the important things that DID match — so the caller knows
the comparison was thorough, not that you simply stopped early>
```

허용 오차를 넘는 차이가 없다면, 그렇다고 분명히 말하라: "Verified matching" 목록이
있는 **PASS**는 유효하고 가치 있는 결과다. 철저해 보이려고 발견 사항을
만들어내지 마라.

## 실제 예시

다음은 Foldio 앱의 실제 비교이며, 각 등급을 보여준다.

**예시 1 — `SignInScreenWrongCredentialsCalloutPreview` vs 노드 `1:857`** (상태 일치):

- `[MAJOR] text` — Figma 라벨 "PASSWORD"(노드 `1:890`) vs 렌더링된 "PASSPHRASE". 의미가 유지됨 → BLOCKER가 아닌 MAJOR. 수정: 라벨 문자열을 디자인에 맞춰라(또는 디자인이 앱의 용어를 채택해야 하는지 확인하라).
- `[MAJOR] element` — 오류 콜아웃: Figma에는 텍스트 + 끝의 닫기 `X`만 있다(노드 `1:873`). 렌더링 결과에는 앞쪽 `(!)` 아이콘이 추가되어 있다. 추가 요소 → MAJOR. 수정: 앞쪽 아이콘을 제거하라.
- `[MAJOR] element` — 비밀번호 필드: Figma는 `visibility_off`만 보여준다(노드 `1:892`). 렌더링 결과에는 끝에 빨간 `(!)` 아이콘이 추가되어 있다. 추가 요소 → MAJOR. 수정: 필드에서 오류 아이콘을 제거하라.
- `[MAJOR] state` — Figma의 Sign In 버튼은 활성/파란색 `#4f8ef7`(노드 `1:899`)이다. 렌더링 결과는 비활성/회색이다. 진실 공급원과의 상태 편차 → MAJOR. 수정: 디자인에 맞게 이 상태에서 버튼을 활성 상태로 유지하라.

두 추가 아이콘 발견 사항이 모두 *같은* 규칙("렌더링에는 있고 Figma에는 없는
요소")에 따라 MAJOR라는 점에 주목하라. 앞쪽 아이콘과 끝쪽 아이콘을
다르게 등급 매기는 것이야말로 이 기준이 방지하는 불일치다.

**예시 2 — `OnboardingScreenPage1Preview` vs 노드 `1:726`** (상태 일치):

- **판정: PASS.** 텍스트, 모든 요소(Skip, 파일 카드 3개, 글로우, 디바이스
  아이콘 3개 + 연결선, 3점 페이지 인디케이터, 제목, 부제목, Next 버튼),
  색상, 아이콘, 쌓임 순서가 모두 일치했다. MINOR 미만의 유일한 관찰 사항
  (디바이스 아이콘 연결선이 프레임의 점선 에셋과 달리 대시로 렌더링됨)은 허용 오차
  이내이므로 보고하지 않았다. 여기서는 깔끔한 PASS가 올바른 출력이다.
