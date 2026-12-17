---
name: react-ui-components
description: |
  Tailwind CSS v4와 디자인 파일(예: Figma)을 반영하는 core/ui의 토큰 기반 디자인 시스템으로 스타일링하는 SPA용 React UI 컴포넌트 구축 - 테마 토큰으로서의 디자인 변수 이름, 타입 유틸리티로서의 디자인 텍스트 스타일, 커스텀 breakpoint variant, 복사해 넣고 Radix primitive 위에서 스타일을 다시 입힌 shadcn/ui 컴포넌트, cn 헬퍼와 cva variant, prop 설계(className 전달, 네이티브 prop 펼치기, prop으로서의 ref), 디자인에서 SVG 컴포넌트로 내보낸 아이콘, Icon 및 IconButton 래퍼, children과 asChild를 통한 slot, 원시 색상이나 dark: variant 대신 테마 토큰, 시스템을 따르는 라이트와 다크, react-i18next를 통한 사용자 대상 텍스트(namespace, 타입이 있는 key, 복수형, 보간, 날짜 및 숫자 포맷팅), 접근성 기본, 모든 디자인 시스템 컴포넌트에 대한 개발 전용 미리보기를 다룬다. Root/Screen이 아닌 컴포넌트(버튼, 카드, 목록 항목, 입력, 다이얼로그, 메뉴, 툴바)를 작성하거나 변경할 때, 디자인 시스템 컴포넌트를 추가할 때, 아이콘을 추가할 때, Tailwind로 스타일링할 때, 번역을 추가할 때, 접근성을 리뷰할 때마다 이 스킬을 사용하라. Root/Screen 컴포넌트는 react-presentation-mvi를 참고하라. "컴포넌트 만들어 줘", "Figma 컴포넌트", "디자인 시스템", "SVG", "버튼", "카드", "다이얼로그", "입력", "텍스트 필드", "드롭다운", "메뉴", "shadcn", "Radix", "Tailwind", "className", "cn", "cva", "변형", "아이콘", "IconButton", "테마", "색상", "다크 모드", "토큰", "번역", "i18n", "t(", "useTranslation", "복수형", "날짜 포맷", "aria-label", "접근성", "a11y", "프리뷰" 같은 문구에서 트리거하라.
---

# React UI 컴포넌트

## 범위

이 스킬은 페이지 수준의 Root나 Screen이 아닌 모든 컴포넌트를 다룬다: `src/core/ui/`의 디자인 시스템 컴포넌트와 `src/features/<feature>/components/`의 기능 컴포넌트.

- 디자인 파일의 컴포넌트 라이브러리에 있는 모든 컴포넌트는 `core/ui`에 둔다. 한 기능만 사용하는 컴포넌트도 마찬가지다. 이들은 단순 prop(문자열, 숫자, 색상)을 받으며 도메인 타입은 절대 받지 않으므로, `core`는 절대 기능을 import하지 않는다.
- 컴포넌트 라이브러리에 없는 기능 컴포넌트는 해당 기능 안에 둔다. 두 번째 기능이 필요로 하면 `core/ui`로 옮긴다. 그때 기능 특화된 단어를 모두 잃는다: 모든 텍스트는 prop으로 들어온다.

---

## 디자인이 진실의 원천이다

UI가 어떻게 보이고 동작하는지는 디자인 파일에서 나온다: 레이아웃, 간격, 색상, 타입, 컴포넌트, 상태, 문구, 반응형 동작.

- **UI를 절대 지어내지 마라.** 필요한 화면, 상태, 컴포넌트가 디자인되어 있지 않다면(오류 상태, 빈 상태, 오프라인 배너), 멈추고 물어보라. 누락된 상태를 나열하라.
- **디자인 도구를 읽을 수 없다면**(MCP 호출이 실패하거나, 타임아웃되거나, 아무것도 반환하지 않는다면), 멈추고 어떤 노드에 대한 어떤 호출이 실패했는지 말하라. 기억, 비슷한 화면, 라이브러리 기본값, 추측으로 만들지 마라.
- 디자인 도구의 API나 MCP로 컴포넌트와 프레임을 읽어라(Figma의 경우: 프레임을 찾기 위한 `get_metadata`, 프레임별 `get_design_context`와 `get_screenshot`, 토큰을 위한 `get_variable_defs`). 생성된 마크업은 참고 자료다. 이를 `core/ui` 컴포넌트와 토큰 클래스에 매핑하라. 거기서 원시 hex 값, 픽셀 값, 절대 위치를 절대 붙여넣지 마라.
- 화면을 만들기 전에 그 화면의 모든 크기를 살펴보라. 프레임에 달린 주석을 따르라.
- 디자인이 API 계약과 충돌하면 물어보라. 한쪽을 고르지 마라.

---

## 디자인 시스템 (`core/ui`)

`core/ui`는 디자인 파일의 컴포넌트 라이브러리와 기반(토큰)의 코드 버전이다. 컴포넌트의 variant, 크기, 상태, slot은 디자인에 있는 그대로이며, 더 많지도 더 적지도 않다.

`core/ui`는 Radix를 import하는 유일한 곳이다(예를 들어 통합 `radix-ui` 패키지를 통해: `import { Dialog } from 'radix-ui'`). 기능은 `@/core/ui`에서 import하며, lint가 `radix-ui`와 `@radix-ui/*` 모두에 대해 이를 강제한다(**react-project-structure** 참고).

### 디자인에서 `core/ui`로

1. 디자인의 라이브러리에서 컴포넌트를 찾아 디자인 도구로 읽어라. 실패하면 멈추고 보고하라.
2. 디자인이 정의하는 variant로 아래에 설명된 대로 만들어라.
3. 미리보기 섹션을 추가하라([미리보기](#미리보기) 참고).

### 기반으로서의 shadcn/ui

shadcn/ui 컴포넌트는 패키지로 설치하는 것이 아니라 프로젝트에 복사해 넣는다. 이들은 Radix 동작(포커스 처리, 키보드 지원, ARIA)과 컴포넌트 구조를 제공한다. 외형은 프로젝트의 토큰으로 대체된다.

하나를 추가하려면:

1. shadcn CLI로 생성하여(또는 문서에서 복사하여) `src/core/ui/`에 넣는다.
2. 모든 shadcn 색상 및 radius 클래스(`bg-primary`, `text-muted-foreground`, 그들의 스케일에서 나온 `rounded-md`)를 프로젝트의 토큰 클래스로 대체한다.
3. 파일 이름을 PascalCase로 바꾸고, named export, `type`, 아래의 prop 규칙으로 전환한다.
4. 디자인의 컴포넌트에 없는 variant는 제거하고, 있는 variant는 추가한다.
5. 미리보기 섹션을 추가한다.

라이브러리는 동작의 출발점이지, 시각 디자인의 출발점이 아니다.

### `cn`과 variant

`cn`(`core/ui`에 있음)은 `clsx`에 `tailwind-merge`를 더한 것이다. 테마가 커스텀 유틸리티(타입 스타일, 이름 붙은 크기, radius, 그림자)를 추가하면, `tailwind-merge`를 확장하여 각각이 어느 클래스 그룹에 속하는지 알게 하라. 그렇지 않으면 `cn('type-body', 'text-text-muted')`가 지우지 말아야 할 클래스를 지우거나, 충돌하는 두 클래스를 모두 남길 수 있다.

```tsx
const buttonVariants = cva(
  'inline-flex min-w-0 items-center justify-center gap-2 rounded-control whitespace-nowrap outline-none focus-visible:shadow-focus disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-accent text-text-on-accent hover:bg-accent-hover',
        secondary: 'border border-border-strong bg-background-surface text-text-primary',
        danger: 'bg-danger text-text-on-danger',
      },
      size: {
        small: 'min-h-control-sm px-3 type-label',
        medium: 'min-h-control-md px-4 type-label',
      },
    },
    defaultVariants: { variant: 'primary', size: 'medium' },
  },
)
```

- variant는 shadcn처럼 `cva`를 사용한다. variant 값은 디자인의 variant 이름을 camelCase로 한 것이다("Danger ghost" → `dangerGhost`). prop은 `style`이 아니라 `variant`다. `style`은 React의 style prop이기 때문이다.
- 디자인에 별도의 터치 크기 variant가 있다면, 화면이 선택할 필요가 없도록 prop보다 breakpoint variant(`phone:`)를 통해 적용하는 것을 선호하라.
- 디자인이 그리지 않는 상태(hover, 키보드 포커스)는 디자인 시스템 전체에 대해 한 번 기록해 둔 규칙에 따라 기존 토큰에서 나온다. 그것들을 위해 새 색상을 지어내지 마라. 아직 규칙이 없다면 물어보라.

---

## 토큰으로 스타일링하기

- **색상, radius, 간격, breakpoint, 타입 스타일은 오직 테마에서만 나온다.** 테마에서 Tailwind의 기본 팔레트와 스케일을 대체하여, `bg-blue-500`이 CSS를 만들어내지 않아 슬그머니 끼어들 수 없게 하라.
- **원시 값을 쓰지 마라.** 컴포넌트에 hex 색상을 쓰지 말고, `bg-[#fff]`나 `p-[13px]` 같은 임의 값도 쓰지 마라. 임의 값은 lint로 막을 수 없으므로 리뷰가 잡아낸다. 예외는 디자인이 변수 없이 그린 값으로, 해당 노드에서 가져온 것이다.
- **`dark:` variant를 쓰지 마라.** 각 토큰 클래스는 CSS 변수를 가리키며, 테마가 `prefers-color-scheme: dark` 아래에서(또는 앱에 테마 전환 기능이 있다면 테마 클래스 아래에서) 변수 값을 바꾼다. 그러면 `bg-background-surface`는 두 테마 모두에서 올바르다.
- 테마는 `core/ui`에 있다(예를 들어 `src/core/ui/theme/`). 값은 스크린샷이 아니라 디자인 도구의 변수에서 읽어라.

### 토큰 이름은 디자인에서 나온다

모든 디자인 변수와 스타일은 정확히 하나의 테마 토큰이 되며, 그 이름을 따른다. 단순하고 기계적인 규칙이 매핑을 명확하게 유지한다: `/`는 `-`가 되고, 끝에 붙은 `/default`는 버린다. 디자인 변수 없는 토큰은 없다.

| 디자인 변수 | 테마 변수 | 예시 클래스 |
|---|---|---|
| `background/surface` | `--color-background-surface` | `bg-background-surface` |
| `text/muted` | `--color-text-muted` | `text-text-muted` |
| `border/default` | `--color-border` | `border-border` |
| `accent/default`, `accent/hover` | `--color-accent`, `--color-accent-hover` | `bg-accent`, `hover:bg-accent-hover` |
| `space/12` | `--spacing-12` | `p-12`, `gap-12` |
| `radius/6` | `--radius-6` | `rounded-6` |
| `height/control-md` | `--spacing-control-md` | `min-h-control-md` |
| Effect style `Shadow/Popover` | `--shadow-popover` | `shadow-popover` |

- 라이트와 다크 값은 color-scheme 미디어 쿼리 아래의 private 변수를 통해 바뀐다. 컴포넌트는 public 토큰 클래스만 사용한다.
- 간격 토큰이 픽셀 값을 따라 이름 붙여졌다면(`p-12`는 12 px), 디자인의 단계만 존재한다. Tailwind의 스케일을 제거하면 `0`도 제거되므로, 테마에 `0` 단계를 추가하거나 0 값을 임의 값으로 작성하라. 한 번 결정하고 문서화하라.
- **컨트롤 높이는 최솟값이다**(`h-control-md`가 아니라 `min-h-control-md`). 그래서 사용자의 텍스트가 더 클 때 컨트롤이 커진다. 한 줄 레이블은 줄바꿈 대신 flex 부모에 `min-w-0`을 두고 `truncate`를 사용한다.
- 모든 토큰 변수를 내보내라(`@theme static`). 그래야 `var(--color-...)`가 인라인 스타일에서도 작동한다.

### 타입

- **원시 텍스트 스타일.** 각 디자인 텍스트 스타일은 그 이름을 딴 하나의 유틸리티가 된다(`Sans/14 Medium/140%` → `type-sans-14-medium-140`). 각각은 family, `rem` 단위 크기, weight, line height, letter spacing, case를 설정한다. 컴포넌트는 자신의 디자인 노드가 가진 스타일을 사용한다.
- **역할.** 디자인이 타입 역할(페이지 제목, 본문, 레이블, 메타데이터)을 정의한다면, 그것들도 breakpoint별 크기 변화를 포함하여 유틸리티가 된다(`type-page-title`, `type-body`). 화면은 역할을 사용한다.
- `text-*` 크기, `font-*` weight, `leading-*`을 손으로 조합하지 마라.
- 폰트는 자체 호스팅되며(예를 들어 Fontsource에서), 진입점에서 한 번 import된다.

### Breakpoint

테마는 디자인의 이름과 값으로 breakpoint variant를 정의한다(예를 들어 `phone:`, `tablet:`, `desktop:`). 숫자가 나타나는 곳은 오직 여기뿐이다.

- 아무도 실수로 사용하지 않도록 Tailwind의 기본 `sm:`, `md:`, `lg:`를 제거하라.
- 디자인이 요구하면 variant는 너비와 높이를 결합할 수 있다(가로 모드의 폰도 여전히 폰이다).
- JS가 레이아웃을 알아야 할 때는, 미디어 쿼리 문자열에 숫자를 반복하는 대신 CSS(요소의 computed style)에서 읽어라.
- breakpoint가 아직 제안 단계라면, 바꾸기 쉽도록 그 한 곳에 유지하라.

### 모션

오버레이(다이얼로그, 시트, 메뉴, 팝오버, 토스트)는 테마의 애니메이션 토큰을 사용해 `motion-safe:` 아래에서만 애니메이션되므로, 감소된 모션 설정에서는 슬라이드나 크기 변화 없이 나타난다. 스켈레톤 shimmer는 감소된 모션 설정에서 정적이다.

---

## Prop 설계

```tsx
type NoteCardProps = {
  note: Note
  isSelected: boolean
  onSelectedChange: (selected: boolean) => void
  className?: string
}
```

- **prop 순서:** 필수 데이터 먼저, 다음은 상태, 다음은 콜백, 그다음 `className`.
- **`className`은 배치를 위한 것이다.** 요소를 렌더링하는 모든 컴포넌트는 `className`을 받아 `cn`으로 외부 요소에 병합한다. 부모가 배치와 간격(margin, 너비, 그리드 위치)을 제어한다. 컴포넌트는 자신의 외형을 제어한다.
- **네이티브 요소 감싸기:** `ComponentProps<'button'>`(또는 해당 요소)를 받고 나머지를 그 요소에 펼쳐서, `type`, `aria-*`, `data-*`, 이벤트 핸들러가 통과하게 하라.
- **`ref`는 React 19에서 일반 prop이다.** `forwardRef`를 쓰지 마라. 입력 컴포넌트는 React Hook Form의 `register`가 작동하도록 `ref`를 `input`에 전달해야 한다.
- **Boolean**은 상태로 읽힌다: `isSelected`, `isLoading`. 네이티브 이름은 네이티브로 유지한다: `disabled`, `required`.
- **콜백**은 `on<Event>`다: `onClick`, `onSelectedChange`. 제어되는 값은 Radix에 맞춰 `value` + `onValueChange`(또는 `open` + `onOpenChange`)다.
- **컴포넌트가 필요로 하는 가장 작은 것을 전달하라.** 제목과 날짜를 보여주는 컴포넌트는 `title`과 `updatedAt`을 받거나, 정말로 대부분을 사용한다면 도메인 객체를 받는다. query 결과 객체나 화면 상태 전체를 절대 전달하지 마라.

### 로컬 상태

컴포넌트는 자신의 외형에만 영향을 주는 상태를 가질 수 있다: hover, 열려 있는 메뉴, 툴팁, 독립된 위젯에서 어떤 탭이 활성인지. 부모가 그것을 구동해야 할 때만 제어 컴포넌트(`open`/`onOpenChange`)로 만들어라. Radix 컴포넌트는 비제어 상태일 때 이미 자신의 열림 상태를 관리한다.

---

## 아이콘

```tsx
<Icon icon={PlusIcon} />                                    // default size, hidden from screen readers
<Icon icon={StarIcon} size={20} label={t('notes:favorite')} />
<IconButton icon={TrashIcon} label={t('notes:delete')} size="small" onClick={...} />
```

아이콘은 디자인에서 내보낸 SVG다. 디자인 자체가 아이콘 라이브러리를 사용하지 않는 한, 아이콘 라이브러리는 쓰지 않는다.

```tsx
// src/core/ui/icons/TrashIcon.tsx
export function TrashIcon(props: ComponentProps<'svg'>) {
  return (
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" strokeLinecap="round" strokeLinejoin="round" {...props}>
      <path d="..." />
    </svg>
  )
}
```

- `src/core/ui/icons/`에 아이콘당 파일 하나를 두며, 디자인의 아이콘 이름을 따서 `<Name>Icon.tsx`로 이름 짓는다. 기능이 처음 필요로 할 때 디자인에서 내보내어 아이콘을 추가하라. 다른 곳에서 아이콘을 그리거나 복사하지 마라.
- 하드코딩된 모든 fill 및 stroke 색상을 `currentColor`로 대체하라. 내보낸 `viewBox`는 유지하고, 고정된 `width`와 `height`는 제거하라.
- 아이콘은 `core/ui`의 `Icon`이나 `IconButton`을 통해 렌더링되며, 이들은 크기를 디자인이 사용하는 크기로 제한한다. 아이콘 컴포넌트를 직접 렌더링하지 마라.
- 보이는 텍스트 옆의 아이콘은 레이블이 없으며 보조 기술에서 숨겨진다.
- 아이콘만 있는 버튼은 `label`이 필요하다. `IconButton`은 이를 필수 prop으로 만들므로, 레이블이 빠지면 타입 오류가 된다.
- 아이콘 색상은 텍스트 색상(`currentColor`)을 따른다. 토큰 클래스로 부모에 색상을 설정하라.

---

## Slot

- `children`이 주 slot이다.
- 이름 있는 slot은 `ReactNode` prop이다: `leading`, `trailing`, `actions`.
- 디자인 시스템 컴포넌트를 다른 요소로 렌더링하려면 Radix의 `asChild`를 사용하라(`<Button asChild><Link to="/notes">...</Link></Button>`). 그러면 링크는 버튼 스타일을 가진 진짜 링크로 남는다.

---

## 텍스트와 번역

모든 사용자 대상 텍스트는 앱이 하나의 언어만 제공하더라도 react-i18next를 통해 번역 파일에서 나온다. 개발 전용 미리보기 페이지에서만 보이는 텍스트는 예외다. 디자인의 문구가 기본 언어 문자열의 원천이다.

```tsx
const { t } = useTranslation('notes')

<h2>{t('list.title')}</h2>
<p>{t('list.count', { count: notes.length })}</p>
<p>{t('list.updated', { date: note.updatedAt })}</p>
```

```json
{
  "list": {
    "title": "Notes",
    "count_one": "{{count}} note",
    "count_other": "{{count}} notes",
    "updated": "Updated {{date, datetime(dateStyle: medium)}}"
  }
}
```

- **기능당 namespace 하나**, 기능 이름을 따서 짓고, 공유 `common` namespace를 더한다. 기능은 자신의 JSON을 기능과 함께 추가한다.
- **key에는 타입이 있다.** i18next 타입 선언은 기본 언어의 리소스에서 파생되므로, 존재하지 않는 key는 타입 오류다.
- **문자열을 이어 붙이지 마라.** `t('a') + name + t('b')`는 어순이 다른 언어에서 깨진다. 보간을 사용하라.
- **복수형**은 `count`와 `_one` / `_other` 접미사를 사용한다. 다른 언어는 필요한 형태(`_few`, `_many`)를 추가한다.
- **날짜와 숫자**는 `Intl`과 활성 언어를 사용하는 i18next의 내장 formatter(`datetime`, `number`, `relativetime`, `list`)로 포맷한다. `t` 바깥에서는 `Intl.DateTimeFormat(i18n.resolvedLanguage, ...)`를 사용하라. 고정된 locale로 또는 손으로 포맷하지 마라.
- **`core/ui` 컴포넌트는 `t`를 호출하지 않는다.** 보이거나 접근 가능한 모든 문자열은 다이얼로그의 닫기 레이블 같은 일반적인 단어를 포함하여 prop으로 들어온다. 아이콘만 있는 컨트롤의 레이블은 필수 prop이므로, 빠지면 타입 오류다.
- **스키마 메시지는 번역 key다.** 폼 스키마의 Zod 오류 메시지는 `'notes:form.titleRequired'` 같은 key다. `core/i18n`의 `useTranslatedError()` 훅이 이를 텍스트로 바꾼다. 이것이 컴파일 타임에 알 수 없는 key를 번역하는 유일한 곳이다.
- 번역에 마크업이 있는 리치 텍스트는 `Trans` 컴포넌트를 사용하며, `dangerouslySetInnerHTML`은 절대 쓰지 않는다.

---

## 접근성

- 모든 상호작용 요소는 접근 가능한 이름을 가진다: 보이는 텍스트, `<label>`, 또는 아이콘만 있는 컨트롤의 경우 `aria-label`.
- 입력에는 `htmlFor`와 `useId`로 연결된 보이는 `<label>`이 있다. 오류 텍스트는 `aria-describedby`로 연결되며, 입력은 `aria-invalid`를 받는다.
- 포커스는 항상 보인다. `focus-visible:` 대체 없이 포커스 outline을 제거하지 마라.
- 다이얼로그, 메뉴, 팝오버, 탭, 툴팁에는 Radix 기반 컴포넌트를 사용하라. 손으로 만들지 마라.
- 상태를 전달하는 데 색상만 사용하지 마라. 아이콘이나 텍스트를 추가하라.
- 여전히 스스로를 설명해야 하는 비활성 버튼은 `disabled` 대신 `aria-disabled`와 툴팁을 사용한다.
- 디자인의 접근성 결함(대비 문제, 드래그로만 접근 가능한 동작)은 조용히 우회하지 말고 문제로 제기하라.

---

## 미리보기

모든 `core/ui` 컴포넌트는 개발 전용 디자인 시스템 미리보기 페이지에 섹션을 가진다. 그 섹션은 각 variant, 각 크기, 각 의미 있는 상태를 보여준다: 기본, 비활성, 로딩, 오류 있음, 줄바꿈되거나 잘려야 하는 긴 텍스트, 선택적 slot이 있을 때와 없을 때.

- 미리보기 페이지는 프로덕션 빌드에 포함되지 않는 두 번째 Vite HTML 진입점(예를 들어 `preview.html`)이다. 섹션은 디자인의 컴포넌트 라이브러리 순서를 따르고, 토큰을 위한 기반 섹션을 더한다. 활성 OS 테마를 보여주므로, 두 테마를 모두 확인하라.
- 기능 컴포넌트와 Screen은 미리보기를 갖지 않는다. 그들의 컴포넌트 테스트가 상태를 다룬다(**react-integration-testing** 참고).

---

## 체크리스트: 컴포넌트 만들기

- [ ] 디자인의 컴포넌트 라이브러리에 있거나 두 번째 기능이 필요로 하면 `core/ui`에, 그렇지 않으면 기능 안에 있다
- [ ] 디자인 도구에서 읽었으며, 디자인이 정의하는 variant, 크기, 상태를 정확히 갖췄다. 디자인을 읽을 수 없거나 상태가 누락되었으면 멈추고 물어봤다
- [ ] 디자인 시스템 컴포넌트는 shadcn/Radix에서 시작하여 토큰으로 스타일을 다시 입혔다
- [ ] 디자인 변수 이름을 딴 토큰 클래스만 쓰고, 원시 색상과 `dark:`는 없으며, 임의 값은 변수 없는 디자인 값에만 쓴다
- [ ] 컨트롤 높이는 `min-h-*`이고, 한 줄 레이블은 잘린다
- [ ] 외부 요소에서 `cn`으로 병합되는 `className`을 받고, 요소를 감싸는 곳에서는 네이티브 prop을 펼친다
- [ ] 디자인의 variant 이름을 딴 `cva` variant
- [ ] 아이콘은 디자인에서 내보냈고, `currentColor`이며, `Icon`/`IconButton`을 통해 렌더링되고, 아이콘만 있는 버튼에는 레이블이 있다
- [ ] 모든 텍스트는 번역 파일에서 나오고, 복수형과 포맷팅은 i18next를 거친다
- [ ] 접근 가능한 이름, 레이블, 보이는 포커스, 키보드 지원
- [ ] `core/ui` 컴포넌트는 모든 variant와 상태를 다루는 미리보기 섹션을 가진다
