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
    ├── radius.ts     # border-radius 토큰
    └── shadow.ts     # box-shadow 토큰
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
  padding: 12px 24px;
  background: ${({ theme }) => theme.colors.primary.main};
  color: ${({ theme }) => theme.colors.common.white};
  border-radius: ${({ theme }) => theme.radius.md};
  font-size: ${({ theme }) => theme.font.size.md};
  font-weight: ${({ theme }) => theme.font.weight.bold};
  border: none;
  cursor: pointer;
  transition: background 0.2s ease;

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
  padding: 24px;
  font-size: ${({ theme }) => theme.font.size.md};

  ${media.mobile} {
    padding: 16px;
    font-size: ${({ theme }) => theme.font.size.sm};
  }

  ${media.tablet} {
    padding: 20px;
  }
`;
```

### Breakpoint 기준

| 미디어 쿼리          | 범위                | 용도        |
| -------------------- | ------------------- | ----------- |
| `media.mobile`       | `max-width: 768px`  | 모바일 기기 |
| `media.tablet`       | `768px ~ 1024px`    | 태블릿      |
| `media.desktop`      | `min-width: 1024px` | 데스크톱    |
| `media.desktopLarge` | `min-width: 1440px` | 큰 데스크톱 |

### 반응형 예시

```typescript
export const Grid = styled.div`
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;

  ${media.tablet} {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }

  ${media.mobile} {
    grid-template-columns: 1fr;
    gap: 12px;
  }
`;
```

## 📝 현재 프로젝트의 스타일 구조

### 1. **Theme 기반 중앙 관리**

- 모든 색상, 폰트, 간격 값이 `theme.ts`에 정의됨
- 일관성 있는 디자인 시스템 유지
- 테마 변경 시 한 곳만 수정하면 전체 적용

### 2. **Token 기반 디자인**

- `tokens/` 폴더에 재사용 가능한 디자인 토큰 정의
- `radius.ts`: border-radius 값
- `shadow.ts`: box-shadow 값
- 확장 가능한 구조

### 3. **TypeScript 타입 안정성**

- `styled.d.ts`에서 theme 타입 정의
- 자동완성 지원
- 잘못된 경로 사용 시 컴파일 에러

### 4. **반응형 우선 설계**

- `media.ts`로 미디어 쿼리 중앙 관리
- 모바일 퍼스트 접근
- 일관된 breakpoint 사용

### 5. **컴포넌트별 스타일 분리**

- 각 컴포넌트마다 `.styles.ts` 파일
- 스타일과 로직 분리
- 재사용성 향상

## ✅ 베스트 프랙티스

### 1. Theme 값 사용 필수

```typescript
// ✅ 좋은 예
color: ${({ theme }) => theme.colors.text.primary};

// ❌ 나쁜 예
color: "#222";
```

### 2. Props 네이밍 규칙

```typescript
// ✅ 좋은 예 ($ 접두사 사용)
export const Button = styled.button<{ $isActive?: boolean }>`
  background: ${({ $isActive }) => ($isActive ? "blue" : "gray")};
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
  padding: 24px;

  ${media.mobile} {
    padding: 16px;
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

### 5. 새로운 토큰 추가 시

1. `tokens/` 폴더에 파일 생성 또는 기존 파일 수정
2. `theme.ts`에서 import 및 추가
3. `styled.d.ts`에 타입 정의 추가

```typescript
// 1. tokens/spacing.ts 생성
export const spacing = {
  xs: "4px",
  sm: "8px",
  // ...
};

// 2. theme.ts에 추가
import { spacing } from "./tokens/spacing";
export const theme = {
  // ...
  spacing,
};

// 3. styled.d.ts에 타입 추가
export interface DefaultTheme {
  // ...
  spacing: {
    xs: string;
    sm: string;
  };
}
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
  height: ${({ $isScrolled }) => ($isScrolled ? "64px" : "80px")};
  padding: 0 40px;
  background: ${({ theme }) => theme.colors.common.white};
  border-bottom: 1px solid ${({ theme }) => theme.colors.border.light};
  box-shadow: ${({ $isScrolled, theme }) =>
    $isScrolled ? theme.shadow.sm : "none"};

  ${media.mobile} {
    padding: 0 16px;
    height: ${({ $isScrolled }) => ($isScrolled ? "56px" : "64px")};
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
  padding: 16px;
  box-shadow: ${({ theme }) => theme.shadow.md};
  transition: transform 0.2s ease, box-shadow 0.2s ease;

  &:hover {
    transform: translateY(-4px);
    box-shadow: ${({ theme }) => theme.shadow.lg};
  }
`;
```

## 📚 참고 자료

- 추후 추가 (...)

## 🐛 문제 해결

### 타입 에러가 발생하는 경우

1. `styled.d.ts`에 타입이 정의되어 있는지 확인
2. `theme.ts`에 값이 추가되어 있는지 확인
3. TypeScript 서버 재시작

### 스타일이 적용되지 않는 경우

1. `ThemeProvider`로 감싸져 있는지 확인 (`main.tsx`)
2. `GlobalStyles`가 import되어 있는지 확인
3. 브라우저 개발자 도구에서 스타일 확인

---

**마지막 업데이트**: 2025.11.24