## FCP & SI로 간주되는 주요 요소
 - 초기 렌더링에 나타나는 텍스트, 로고, 배경 이미지 등
 - 스타일이 적용된 구조(헤더, 네비게이션, 배너)
 - 사용자 시야에 들어오는 콘텐츠의 시각적 구성 요소

## 주요 문제 원인
 - **렌더링 차단 리소스:** 외부 JS, 무거운 CSS
 - **웹폰트 로딩 지연:** 텍스트가 늦게 표시됨 (FOIT/FOUT 현상)
 - **초기 번들 크기 과다:** 불필요한 컴포넌트까지 한 번에 로딩
 - **클라이언트 렌더링(CSR):** HTML 콘텐츠가 늦게 나타남

## 시도할 방법
 - **코드 스플리팅:** React.lazy + Suspense로 초기에 필요한 컴포넌트만 로딩
 - **렌더링 차단 리소스 제거:** 외부 JS, 불필요한 CSS import 제거
 - **폰트 최적화:** `font-display: swap` 지정, 시스템 폰트 대체 검토
 - **크리티컬 CSS 인라인:** 초기 화면 스타일을 직접 `<style>`에 삽입
 - **텍스트 콘텐츠 우선 배치:** FCP 후보로 `h1`, `p` 태그 등을 상단에 배치

## 해결 방법
**지금 상황(오픈 API + 리액트 SPA)에서는 네 가지 방법으로 제한된다고 판단**
 - React.lazy와 Suspense를 사용해 콘텐츠 컴포넌트 분리

### 1. 코드 스플리팅 적용
```tsx
const HomeMasonrySection = lazy(() => import("./HomeMasonrySection"));

<Suspense fallback={<div className="animate-pulse w-full min-h-[500px]" />}>
  <HomeMasonrySection data={data} type={type} />
</Suspense>
```
 - 초기 렌더에서 사용되지 않는 콘텐츠 컴포넌트는 lazy로 분리
 - 체 JS 번들 사이즈를 줄여 초기 렌더링 속도 개선

#### 코드 스플리팅이 SI에 미치는 영향
![Image](https://github.com/user-attachments/assets/c86b85c1-1526-41ef-ac28-4e390ed0ac92)

A,B페이지 모두 로딩시간이 동일하다고 했을 때 B페이지가 더 빨리 로드 된것으로 계산되며 더 높은 점수를 받는다.

초기 JS가 작아지면서 브라우저 Paint 시점이 빨라짐  
 - Suspense fallback: 콘텐츠가 늦게 로딩되더라도 **보이는 화면**을 먼저 구성