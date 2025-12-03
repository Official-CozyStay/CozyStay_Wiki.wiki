# CozyStay 스타일 가이드

이 문서는 CozyStay 프로젝트의 스타일 시스템 사용 방법과 구조를 설명합니다.

## 📁 파일 구조

```
src/styles/
├── theme.ts          # 테마 설정 (색상, 폰트, radius, shadow)
├── GlobalStyles.ts   # 전역 스타일
├── styled.d.ts       # TypeScript 타입 정의
├── media.ts          # 반응형 미디어 쿼리 유틸리티
├── fonts.css         # 폰트 정의
└── tokens/
    ├── spacing.ts    # 간격 (padding, margin, gap) 토큰
    ├── radius.ts     # border-radius 토큰
    ├── shadow.ts     # box-shadow 토큰
    ├── typography.ts # 폰트 크기, 굵기, 줄간격 토큰
    ├── layout.ts     # 레이아웃 관련 토큰
    └── zIndex.ts      # z-index 토큰
```

## 🎨 스타일 시스템 개요

이 프로젝트는 **styled-components**를 사용하여 스타일을 관리합니다. 모든 스타일 값은 `theme` 객체를 통해 중앙 관리되며, TypeScript 타입 안정성을 보장합니다.

## 🚀 기본 사용 방법

### 1. 컴포넌트 스타일 파일 생성

각 컴포넌트는 별도의 `.styles.ts` 파일에서 스타일을 정의합니다.

```typescript
// components/Button/Button.styles.ts
import styled from "styled-components";

export const Button = styled.button`
  padding: ${({ theme }) => theme.spacing.md} ${({ theme }) => theme.spacing.xl};
  background: ${({ theme }) => theme.colors.primary.main};
  color: ${({ theme }) => theme.colors.common.white};
  border-radius: ${({ theme }) => theme.radius.md};
  font-size: ${({ theme }) => theme.font.size.md};
  font-weight: ${({ theme }) => theme.font.weight.bold};
  border: none;
  cursor: pointer;
  transition: ${({ theme }) => theme.transition.colors.normal};

  &:hover {
    background: ${({ theme }) => theme.colors.primary.hover};
  }
`;
```

### 2. 컴포넌트에서 사용

```typescript
// components/Button/Button.tsx
import { Button } from "./Button.styles";

const MyButton = () => {
  return <Button>클릭하세요</Button>;
};
```

### 3. Props를 활용한 조건부 스타일

```typescript
export const Button = styled.button<{ $variant?: "primary" | "secondary" }>`
  background: ${({ theme, $variant }) =>
    $variant === "primary"
      ? theme.colors.primary.main
      : theme.colors.border.primary};
  // 주의: styled-components의 props는 $ 접두사를 사용합니다
  // 이는 DOM에 전달되지 않도록 하는 관례입니다
`;
```

## 🎯 Theme 사용 가이드

### Spacing (간격)

```typescript
// ✅ 올바른 사용
padding: ${({ theme }) => theme.spacing.md};
margin: ${({ theme }) => theme.spacing.xl} 0;
gap: ${({ theme }) => theme.spacing.lg};

// ❌ 잘못된 사용 (직접 px 값 사용)
padding: "12px"; // 사용 금지!
```

#### 사용 가능한 Spacing

| 토큰   | 값     | 용도                    |
| ------ | ------ | ----------------------- |
| `xxs`  | `2px`  | 매우 작은 간격          |
| `xs`   | `4px`  | 작은 간격                |
| `sm`   | `8px`  | 작은 요소 간격           |
| `md`   | `12px` | 기본 간격                |
| `lg`   | `16px` | 표준 간격                |
| `xl`   | `24px` | 큰 간격                  |
| `2xl`  | `32px` | 매우 큰 간격             |
| `3xl`  | `40px` | 섹션 간격                |
| `4xl`  | `48px` | 큰 섹션 간격             |
| `5xl`  | `64px` | 헤더 높이, 큰 여백       |
| `6xl`  | `80px` | 페이지 섹션 간격         |

### 색상 (Colors)

```typescript
// ✅ 올바른 사용
background: ${({ theme }) => theme.colors.primary.main};
color: ${({ theme }) => theme.colors.text.primary};
border: 1px solid ${({ theme }) => theme.colors.border.primary};

// ❌ 잘못된 사용 (직접 색상 값 사용)
background: "#345342"; // 사용 금지!
```

#### 사용 가능한 색상

| 경로                              | 용도                 | 예시      |
| --------------------------------- | -------------------- | --------- |
| `theme.colors.primary.main`       | 주요 액션 버튼, 링크 | `#345342` |
| `theme.colors.primary.hover`      | 호버 상태            | `#2a4335` |
| `theme.colors.primary.light`      | 연한 배경            | `#e8f5e9` |
| `theme.colors.text.primary`       | 주요 텍스트          | `#222`    |
| `theme.colors.text.secondary`     | 보조 텍스트          | `#7b7b7b` |
| `theme.colors.border.primary`     | 기본 테두리          | `#afb0af` |
| `theme.colors.border.light`       | 연한 테두리          | `#eee`    |
| `theme.colors.background.default` | 페이지 기본 배경     | `#F5EFE6` |
| `theme.colors.common.white`       | 흰색                 | `#fff`    |
| `theme.colors.common.black`       | 검정색               | `#000`    |

### Border Radius

```typescript
// ✅ 올바른 사용
border-radius: ${({ theme }) => theme.radius.sm};
border-radius: ${({ theme }) => theme.radius.full}; // 원형

// ❌ 잘못된 사용
border-radius: "8px"; // 사용 금지!
```

#### 사용 가능한 Radius

| 토큰   | 값       | 용도                 |
| ------ | -------- | -------------------- |
| `xs`   | `4px`    | 작은 요소            |
| `sm`   | `8px`    | 기본 버튼, 입력 필드 |
| `md`   | `12px`   | 카드, 모달           |
| `lg`   | `16px`   | 큰 카드              |
| `xl`   | `24px`   | 섹션                 |
| `full` | `9999px` | 원형 버튼, 배지      |

### Shadow

```typescript
// ✅ 올바른 사용
box-shadow: ${({ theme }) => theme.shadow.sm};
box-shadow: ${({ theme }) => theme.shadow.lg};

// ❌ 잘못된 사용
box-shadow: "0 2px 4px rgba(0,0,0,0.1)"; // 사용 금지!
```

#### 사용 가능한 Shadow

| 토큰 | 값                             | 용도                 |
| ---- | ------------------------------ | -------------------- |
| `sm` | `0 2px 4px rgba(0,0,0,0.08)`   | 작은 카드, 버튼 호버 |
| `md` | `0 6px 12px rgba(0,0,0,0.12)`  | 카드, 입력 필드      |
| `lg` | `0 10px 24px rgba(0,0,0,0.18)` | 모달, 큰 카드        |

### Font

```typescript
// ✅ 올바른 사용
font-size: ${({ theme }) => theme.font.size.md};
font-weight: ${({ theme }) => theme.font.weight.bold};
line-height: ${({ theme }) => theme.font.lineHeight.normal};
```

#### Font Size

| 토큰      | 값     | 용도              |
| --------- | ------ | ----------------- |
| `xs`      | `12px` | 작은 텍스트, 배지 |
| `sm`      | `14px` | 보조 텍스트       |
| `md`      | `16px` | 본문, 기본 텍스트 |
| `lg`      | `20px` | 소제목            |
| `xl`      | `24px` | 제목              |
| `xxl`     | `32px` | 큰 제목           |
| `display` | `40px` | 히어로 섹션 제목  |

#### Font Weight

| 토큰        | 값    | 용도        |
| ----------- | ----- | ----------- |
| `regular`   | `400` | 기본 텍스트 |
| `medium`    | `500` | 강조 텍스트 |
| `bold`      | `700` | 제목, 버튼  |
| `extrabold` | `800` | 큰 제목     |

#### Line Height

| 토큰      | 값    | 용도      |
| --------- | ----- | --------- |
| `tight`   | `1.2` | 제목      |
| `normal`  | `1.5` | 본문      |
| `relaxed` | `1.7` | 긴 텍스트 |

## 📱 반응형 디자인

### 미디어 쿼리 사용

```typescript
import { media } from "@/styles/media";

export const Container = styled.div`
  padding: ${({ theme }) => theme.spacing.xl};
  font-size: ${({ theme }) => theme.font.size.md};

  ${media.mobile} {
    padding: ${({ theme }) => theme.spacing.lg};
    font-size: ${({ theme }) => theme.font.size.sm};
  }

  ${media.tablet} {
    padding: ${({ theme }) => theme.spacing.md};
  }
`;
```

### Breakpoint 기준

| 미디어 쿼리          | 범위                | 용도        |
| -------------------- | ------------------- | ----------- |
| `media.mobile`       | `max-width: 767px`  | 모바일 기기 |
| `media.tablet`       | `768px ~ 1023px`    | 태블릿      |
| `media.desktop`      | `min-width: 1024px` | 데스크톱    |
| `media.desktopLarge` | `min-width: 1440px` | 큰 데스크톱 |

**주의**: breakpoints는 중첩되지 않도록 설계되었습니다. 각 breakpoint는 명확한 범위를 가집니다.

### 반응형 예시

```typescript
export const Grid = styled.div`
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: ${({ theme }) => theme.spacing.xl};

  ${media.tablet} {
    grid-template-columns: repeat(2, 1fr);
    gap: ${({ theme }) => theme.spacing.lg};
  }

  ${media.mobile} {
    grid-template-columns: 1fr;
    gap: ${({ theme }) => theme.spacing.md};
  }
`;
```

## 📖 토큰 vs 컴포넌트 상수 사용 가이드

프로젝트에서는 **토큰**과 **컴포넌트 상수**를 적절히 구분하여 사용합니다. 이는 디자인 시스템의 일관성을 유지하면서도 각 컴포넌트의 독립성을 보장하기 위한 전략입니다.

### 토큰을 사용해야 하는 경우

1. **디자인 시스템의 기본 값**
   - `spacing`, `radius`, `colors`, `shadow` 등
   - 프로젝트 전반에서 일관되게 사용되어야 하는 값

2. **2개 이상의 컴포넌트에서 사용**
   - 여러 곳에서 재사용되는 값
   - 예: 공통 버튼 크기, 공통 카드 패딩 등

3. **테마 변경 시 함께 변경되어야 하는 값**
   - 다크모드, 브랜드 변경 등에 영향받는 값

### 컴포넌트 상수를 사용해야 하는 경우

1. **해당 컴포넌트에서만 사용되는 값**
   - 컴포넌트 특정적인 크기, 너비 등
   - 예: `CARD_WIDTH`, `SEARCH_BAR_MAX_WIDTH`

2. **컴포넌트의 독립성을 유지해야 하는 경우**
   - 다른 컴포넌트와 무관하게 변경될 수 있는 값

3. **토큰 시스템을 과도하게 비대하게 만들지 않기 위해**
   - 모든 값을 토큰으로 만들면 관리가 어려워짐

### 사용 예시

```typescript
// ✅ 컴포넌트 상수 사용 예시 (MainPage.styles.ts)
export const CARD_WIDTH = "300px";
const CARD_WIDTH_MOBILE = "260px";

export const CardList = styled.div`
  > * {
    width: ${CARD_WIDTH};
  }

  ${media.mobile} {
    > * {
      width: ${CARD_WIDTH_MOBILE};
    }
  }
`;

// ✅ 토큰 사용 예시
export const Card = styled.article`
  padding: ${({ theme }) => theme.spacing.lg};
  border-radius: ${({ theme }) => theme.radius.md};
  box-shadow: ${({ theme }) => theme.shadow.md};
  background: ${({ theme }) => theme.colors.common.white};
`;
```

### 결정 가이드라인

| 상황                           | 사용 방법           | 예시                    |
| ------------------------------ | ------------------ | ----------------------- |
| 여러 컴포넌트에서 사용         | 토큰               | `theme.spacing.lg`      |
| 1개 컴포넌트에서만 사용        | 컴포넌트 상수      | `CARD_WIDTH = "300px"`  |
| 디자인 시스템 기본 값          | 토큰               | `theme.colors.primary`  |
| 컴포넌트 특정 크기             | 컴포넌트 상수      | `SEARCH_BAR_MAX_WIDTH`  |
| 테마 변경 시 함께 변경 필요    | 토큰               | `theme.spacing.*`       |
| 컴포넌트 독립적으로 변경 필요  | 컴포넌트 상수      | 컴포넌트 내부 상수      |

## 📝 현재 프로젝트의 스타일 구조

### 1. **Theme 기반 중앙 관리**

- 모든 색상, 폰트, 간격 값이 `theme.ts`에 정의됨
- 일관성 있는 디자인 시스템 유지
- 테마 변경 시 한 곳만 수정하면 전체 적용

### 2. **Token 기반 디자인**

- `tokens/` 폴더에 재사용 가능한 디자인 토큰 정의
- `spacing.ts`: 간격 값 (padding, margin, gap)
- `radius.ts`: border-radius 값
- `shadow.ts`: box-shadow 값
- `typography.ts`: 폰트 크기, 굵기, 줄간격
- `layout.ts`: 레이아웃 관련 값 (maxWidth 등)
- `zIndex.ts`: z-index 값
- 확장 가능한 구조

### 3. **TypeScript 타입 안정성**

- `styled.d.ts`에서 theme 타입 정의
- 자동완성 지원
- 잘못된 경로 사용 시 컴파일 에러

### 4. **반응형 우선 설계**

- `media.ts`로 미디어 쿼리 중앙 관리
- 모바일 퍼스트 접근
- 일관된 breakpoint 사용
- breakpoints는 숫자로 관리되어 유지보수 용이

### 5. **컴포넌트별 스타일 분리**

- 각 컴포넌트마다 `.styles.ts` 파일
- 스타일과 로직 분리
- 재사용성 향상

### 6. **유틸리티 함수 활용**

- `utils/spacing.ts`: spacing 값 파싱 및 계산 유틸리티
- 단위 변환에 유연하게 대응 (px, rem, em 등)

## ✅ 베스트 프랙티스

### 1. Theme 값 사용 필수

```typescript
// ✅ 좋은 예
color: ${({ theme }) => theme.colors.text.primary};
padding: ${({ theme }) => theme.spacing.lg};

// ❌ 나쁜 예
color: "#222";
padding: "16px";
```

### 2. Props 네이밍 규칙

```typescript
// ✅ 좋은 예 ($ 접두사 사용)
export const Button = styled.button<{ $isActive?: boolean }>`
  background: ${({ $isActive, theme }) =>
    $isActive ? theme.colors.primary.main : theme.colors.border.primary};
`;

// ❌ 나쁜 예 (DOM에 전달됨)
export const Button = styled.button<{ isActive?: boolean }>`
  // ...
`;
```

### 3. 반응형은 항상 고려

```typescript
// ✅ 좋은 예
export const Container = styled.div`
  padding: ${({ theme }) => theme.spacing.xl};

  ${media.mobile} {
    padding: ${({ theme }) => theme.spacing.lg};
  }
`;

// ❌ 나쁜 예 (고정 크기)
export const Container = styled.div`
  padding: 24px; // 모바일에서 너무 큼
`;
```

### 4. 전역 스타일은 GlobalStyles에

```typescript
// ✅ GlobalStyles.ts에 추가
export const GlobalStyles = createGlobalStyle`
  a {
    color: ${({ theme }) => theme.colors.primary.main};
  }
`;

// ❌ 컴포넌트 스타일에서 전역 스타일 정의 금지
```

### 5. 하드코딩된 값 피하기

```typescript
// ✅ 좋은 예
height: ${({ theme }) => theme.spacing["4xl"]};
border-radius: ${({ theme }) => theme.radius.md};

// ❌ 나쁜 예
height: "48px";
border-radius: "12px";
```

**예외**: 1px divider 같은 경우는 하드코딩 허용 (주석으로 명시)

```typescript
// 1px divider는 border로 처리하기 어려워 하드코딩 유지
width: 1px;
```

### 6. 새로운 토큰 추가 시

1. `tokens/` 폴더에 파일 생성 또는 기존 파일 수정
2. `theme.ts`에서 import 및 추가
3. `styled.d.ts`에 타입 정의 추가

```typescript
// 1. tokens/spacing.ts 수정
export const spacing = {
  xs: "4px",
  sm: "8px",
  // 새로운 값 추가
  "7xl": "96px",
};

// 2. theme.ts에 이미 추가되어 있음 (자동 반영)
import { spacing } from "./tokens/spacing";
export const theme = {
  spacing,
  // ...
};

// 3. styled.d.ts에 타입 추가
export interface DefaultTheme {
  spacing: {
    xs: string;
    sm: string;
    "7xl": string; // 새로 추가
  };
}
```

### 7. Spacing 값 계산이 필요한 경우

숫자 연산이 필요한 경우 `utils/spacing.ts`의 유틸리티 함수를 사용:

```typescript
import { sumSpacingValues } from "@/utils/spacing";

// 여러 spacing 값을 더할 때
const scrollThreshold = sumSpacingValues(
  theme.spacing["5xl"],
  theme.spacing["2xl"]
);
```

## 🔍 실제 사용 예시

### Header 컴포넌트

```typescript
// components/Header/Header.styles.ts
import styled from "styled-components";
import { media } from "@/styles/media";

export const HeaderContainer = styled.header<{ $isScrolled?: boolean }>`
  position: fixed;
  top: 0;
  height: ${({ $isScrolled, theme }) =>
    $isScrolled ? theme.spacing["4xl"] : theme.spacing["5xl"]};
  padding: 0 ${({ theme }) => theme.spacing["3xl"]};
  background: ${({ theme }) => theme.colors.common.white};
  border-bottom: 1px solid ${({ theme }) => theme.colors.border.light};
  box-shadow: ${({ $isScrolled, theme }) =>
    $isScrolled ? theme.shadow.sm : "none"};

  ${media.mobile} {
    padding: 0 ${({ theme }) => theme.spacing.lg};
    height: ${({ $isScrolled, theme }) =>
      $isScrolled ? theme.spacing["3xl"] : theme.spacing["4xl"]};
  }
`;
```

### Card 컴포넌트

```typescript
// components/Card/Card.styles.ts
import styled from "styled-components";

export const Card = styled.article`
  background: ${({ theme }) => theme.colors.common.white};
  border-radius: ${({ theme }) => theme.radius.lg};
  padding: ${({ theme }) => theme.spacing.lg};
  box-shadow: ${({ theme }) => theme.shadow.md};
  transition: ${({ theme }) => theme.transition.all.normal};

  &:hover {
    transform: translateY(-4px);
    box-shadow: ${({ theme }) => theme.shadow.lg};
  }
`;
```

### 반응형 Grid

```typescript
// components/Grid/Grid.styles.ts
import styled from "styled-components";
import { media } from "@/styles/media";

export const Grid = styled.div`
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: ${({ theme }) => theme.spacing.xl};

  ${media.tablet} {
    grid-template-columns: repeat(2, 1fr);
    gap: ${({ theme }) => theme.spacing.lg};
  }

  ${media.mobile} {
    grid-template-columns: 1fr;
    gap: ${({ theme }) => theme.spacing.md};
  }
`;
```

## 📚 참고 자료

- [styled-components 공식 문서](https://styled-components.com/)
- [TypeScript와 styled-components](https://styled-components.com/docs/api#typescript)

## 🐛 문제 해결

### 타입 에러가 발생하는 경우

1. `styled.d.ts`에 타입이 정의되어 있는지 확인
2. `theme.ts`에 값이 추가되어 있는지 확인
3. TypeScript 서버 재시작

### 스타일이 적용되지 않는 경우

1. `ThemeProvider`로 감싸져 있는지 확인 (`main.tsx`)
2. `GlobalStyles`가 import되어 있는지 확인
3. 브라우저 개발자 도구에서 스타일 확인

### Spacing 값 계산 시 주의사항

- spacing 값을 숫자로 변환해야 할 때는 `utils/spacing.ts`의 유틸리티 함수 사용
- 직접 `parseInt`나 `replace`를 사용하지 않도록 주의
- 단위가 변경되어도 동작하도록 유틸리티 함수 활용

---

**마지막 업데이트**: 2025.12.03