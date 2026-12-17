# tokens.json 형식

디자인 방향의 단일 진실 공급원. 빌드는 이것을 CSS 변수, 폰트/아이콘 로더, 디자인 시스템 페이지의 파운데이션 섹션으로 바꾼다. 이후 구현 세션은 이것을 Compose, SwiftUI, 또는 CSS 테마로 바꾼다. 완전히 동작하는 예시: `assets/tokens.example.json`.

## 구조

```jsonc
{
  "meta": { "name": "Calm Paper", "rationale": "…", "themes": ["light", "dark"] },  // themes: one or both
  "primitives": { "color": { "neutral": { "50": "#f7f7f5", … }, "teal": { … } } },
  "color": {                     // semantic roles per theme; values are "{ramp.step}" refs or hex
    "light": { "background": "{neutral.50}", … },
    "dark":  { … }
  },
  "contrast": [                  // extra pairs beyond the builtin ones
    { "fg": "on-surface-variant", "bg": ["surface-container-high"], "use": "text" }   // use: text | large-text | ui | decorative
  ],
  "font": {                      // roles referenced by "type"
    "display": { "family": "Fraunces", "fallback": "Georgia, serif", "google": "Fraunces:opsz,wght@9..144,500;9..144,600" },
    "body":    { "family": "Inter Tight", "fallback": "system-ui, sans-serif", "google": "Inter Tight:wght@400;500;600" }
  },
  "type": { "display": { "font": "display", "size": 40, "line": 48, "weight": 600, "tracking": -0.5 }, … },
  "space":  { "1": 4, "2": 8, "3": 12, "4": 16, "5": 20, "6": 24, "8": 32, … },
  "radius": { "sm": 6, "md": 10, "lg": 16, "xl": 24, "full": 9999 },
  "size":   { "control": 48, "touch": 48 },
  "elevation": { "light": { "1": "<box-shadow>", "2": "…", "3": "…" }, "dark": { … } },
  "icons":  { "set": "lucide", "version": "0.460.0", "stroke": 1.75 }
}
```

## 필수 키

시작용 컴포넌트가 이것들을 참조하고, 빌드는 정의되지 않은 CSS 변수에서 실패하므로, 이것들이 없는 토큰 파일은 빌드되지 않는다.

- **색상 역할 (모든 테마):** `background, on-background, surface, on-surface, on-surface-variant, surface-container, surface-container-high, outline, outline-variant, primary, on-primary, primary-container, on-primary-container, error, on-error, error-container, on-error-container, warning-container, on-warning-container, success-container, on-success-container, info-container, on-info-container, inverse-surface, on-inverse-surface, inverse-primary, focus-ring, scrim`. 역할은 자유롭게 더 추가하라(`secondary`, `tertiary`, 차트 색상, 태그 색상). X 위의 텍스트 역할은 `on-X`로 이름 지어 검사기가 자동으로 쌍을 맺게 하라.
- **서체 스타일:** `display, headline, title, title-sm, body, body-sm, label, caption`.
- **간격:** `1, 2, 3, 4, 5, 6, 8`. **Radius:** `sm, md, lg, full` (`xl`은 선택). **크기:** `control, touch`. **엘리베이션:** 테마별 `1, 2, 3`.

## 규칙

- 화면과 컴포넌트는 의미 역할(`var(--color-surface)`)만 사용하며, 절대 primitive를 쓰지 않는다. primitive는 역할이 일관되게 유지되고, 테마 변경이 참조를 다시 지정하는 문제로 끝나도록 존재한다.
- hex만 사용(`#rrggbb`, 또는 반투명 전경에는 `#rrggbbaa`. 검사기는 알파를 배경 위에 섞어 계산한다). 배경은 불투명해야 한다.
- 폰트 계열은 Google Fonts(게시된 산출물이 허용하는 유일한 스타일시트 호스트)에서 사용 가능하거나 시스템 스택이어야 한다. `google` 값은 css2 API의 `family=` 파라미터다.
- 아이콘 세트: `lucide`(jsDelivr에서 로드, `trash-2`, `circle-alert` 같은 이름) 또는 `material-symbols-outlined|rounded|sharp`(Google Fonts, `delete`, `error` 같은 이름). 방향마다 세트 하나를 고르고 그 세트의 이름만 사용하라.
- 생성되는 CSS 변수: `--color-<role>`, `--font-<role>`, `--type-<style>`(`font: var(--type-body)`처럼 사용)과 `--type-<style>-tracking`, `--space-<k>`, `--radius-<k>`, `--size-<k>`, `--elevation-<k>`, `--icon-stroke`. `.t-<style>` 클래스는 서체 스타일을 적용한다.

## 검증

```bash
python3 ~/.claude/skills/design/scripts/design_tools.py check docs/design/tokens.json
```

실패하는 모든 쌍을 비율과 hex 값과 함께 출력한다. 일회성 색상을 추가하기보다 역할을 다른 램프 단계로 옮겨서(더 어두운 텍스트, 더 밝은 배경) 고쳐라.
