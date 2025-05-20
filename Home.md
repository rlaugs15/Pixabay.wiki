# Fixabay

## 계기
 - 라프텔 이용 중 사이트의 성능이 궁금하여 Lighthouse Scoring Calculator로 측정
 - 성능이 떨어지는 부분을 내가 개선할 수 있지 않을까?

### Fixabay 측정 결과
<img width="703" alt="Image" src="https://github.com/user-attachments/assets/432e5db9-7276-42c4-ae68-f1580aa81601" />

### 개선이 필요한 항목
#### SI (Speed Index)
페이지 콘텐츠가 얼마나 빠르게 보이는지의 전체적인 체감 속도
- **값**: 3,529ms 
- **중요도**: 10%  
- **설명**: 콘텐츠가 단계적으로 나타나는 속도를 정량화한 지표  
→ 중간 수준이지만 여전히 개선 여지 있음. LCP 및 TBT 개선 시 함께 향상될 수 있음

#### LCP (Largest Contentful Paint)
가장 큰 콘텐츠(예: 큰 이미지나 텍스트 블록)가 화면에 보이기까지 걸린 시간  
- **값**: 7,241ms
- **중요도**: 25%  
- **설명**: 사용자에게 가장 중요한 시각적 요소가 보이기까지의 시간  
→ **매우 느림**, 전체 성능 저하의 주범. 즉시 개선 필요

#### FCP (First Contentful Paint)
첫 번째 콘텐츠(텍스트나 이미지 등)가 화면에 나타나는 데 걸리는 시간 
- **값**: 2,566ms
- **중요도**: 10%
- **설명**: 사용자가 페이지가 로드되기 시작했다는 신호를 받는 시점
→ 느린 편. 첫 요소가 빠르게 렌더링되도록 리소스 최적화 필요

#### CLS (Cumulative Layout Shift)
페이지 요소가 예기치 않게 움직이는 정도
- **값**: 0.17
- **중요도**: 25%
- **설명**: 콘텐츠가 로딩 도중 밀리거나 이동해 사용자가 실수로 클릭할 수 있는 현상
→ 기준(0.1)을 초과함. 이미지/광고 등 사이즈 명시 필요

## 개선 포인트
### [LCP (Largest Contentful Paint) — 최우선 개선 대상](https://github.com/rlaugs15/Pixabay/wiki/LCP-(Largest-Contentful-Paint)-%E2%80%94-%EC%B5%9C%EC%9A%B0%EC%84%A0-%EA%B0%9C%EC%84%A0-%EB%8C%80%EC%83%81)

### [CLS (Cumulative Layout Shift) — 사용자 경험 개선](https://github.com/rlaugs15/Pixabay/wiki/CLS-(Cumulative-Layout-Shift)-%E2%80%94-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%BD%ED%97%98-%EA%B0%9C%EC%84%A0)

### FCP & SI (First Contentful Paint / Speed Index) — 전체적인 체감 속도 개선
 - __문제 원인__
   - 렌더링 차단 리소스(JS, CSS), 느린 폰트 로딩 등으로 콘텐츠가 늦게 보임
 - __해결 방법__
   - __코드 스플리팅:__ React.lazy + Suspense로 초기 로딩 줄이기
   - __렌더링 차단 JS/CSS 최소화:__ 불필요한 외부 JS 제거, 스타일 최소화
   - __폰트 최적화:__ `font-display: swap` 적용하여 빠르게 텍스트 보이도록
   - __크리티컬 CSS 인라인:__ 가장 먼저 보여야 할 스타일은 <style>로 직접 삽입
   - 가능하다면 React SSR 또는 React 19의 서버 컴포넌트 활용 고려

## 실험 내용
 - [조건부 렌더링 vs 레이지 로딩(조건부)](https://velog.io/@rlaugs15/Lazy-loading-preload%EB%A1%9C-Component-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94%ED%95%98%EA%B8%B0#%EC%A1%B0%EA%B1%B4%EB%B6%80-%EB%A0%8C%EB%8D%94%EB%A7%81-vs-%EB%A0%88%EC%9D%B4%EC%A7%80-%EB%A1%9C%EB%94%A9%EC%A1%B0%EA%B1%B4%EB%B6%80)
 - [레이아웃 시프트](https://velog.io/@rlaugs15/%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EC%8B%9C%ED%94%84%ED%8A%B8Layout-Shift)

## 트러블 슈팅 대상
### 탠스택 쿼리 키에 undefined 파라미터가 포함되는 문제
#### 문제 상황
 queryKey를 만들 때 params 객체 전체를 그대로 넣었는데, 대부분의 파라미터가 undefined인 경우가 많음.
```typescript
queryKey: imageKeys.listWithParams({
  query,
  image_type,
  orientation,
  category,
  page,
  per_page,
}),
```

이렇게 하면 다음과 같이 캐시 키가 불필요하게 달라질 수 있음
```typescript
// 두 키는 사실상 같은 요청이지만, 캐시는 다르게 동작함
['images', 'list', { query: 'cat', image_type: undefined, category: undefined }]
['images', 'list', { query: 'cat' }]
```

#### 해결 방법
undefined 값을 가진 파라미터를 필터링해서 queryKey에 포함되지 않도록 수정
```typescript
const cleanedParams = useMemo(() => {
  return Object.fromEntries(
    Object.entries(params).filter(([_, v]) => v !== undefined)
  );
}, [params]);

useQuery({
  queryKey: imageKeys.listWithParams(cleanedParams),
  queryFn: () => api.getImages(cleanedParams),
});
```

#### 결과
 - queryKey가 __의미 있는 값만 포함__되도록 정리됨
 - 동일한 요청은 동일한 키로 캐싱 → __캐시 낭비 없이 일관된 결과 제공__
 - `invalidateQueries`, `prefetchQuery`에서도 __정확한 키 매칭이 가능해짐__

####  이력서에 쓸 한 줄 요약
 - 탠스택 쿼리의 쿼리 키에 undefined 파라미터가 포함되어 캐시가 중복되는 이슈를 정제 로직으로 해결하여, 캐싱 효율과 쿼리 일관성 향상

 -  [useSearchParams Zustand를 통한 쿼리스트링 관리](https://github.com/rlaugs15/Pixabay/wiki/useSearchParams---Zustand%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%BF%BC%EB%A6%AC%EC%8A%A4%ED%8A%B8%EB%A7%81-%EA%B4%80%EB%A6%AC)

## 후기
## 라이트하우스 점수가 높으면 무조건 좋은 사이트일까?
사용자 입장에서 생각하여 레이지로딩을 적용 도중 의문이 들었다.

### 콘텐츠 컴포넌트에 lazy-loading 적용
<img width="722" alt="Image" src="https://github.com/user-attachments/assets/17df3c0a-f2b4-45cf-ae1f-82f7f2fc73b7" />

```typescript
const HomeContent = lazy(() => import("@/features/home/components/HomeContent"));

export default function Home() {
  const [searchParams, setSearchParams] = useSearchParams();
  const type = useQueryParamsStore((state) => state.type);

  return (
    <div className="w-full">
      <FillterTabSection searchParams={searchParams} setSearchParams={setSearchParams} />
      <HomeContent type={type} />
    </div>
  );
}
```
 - 현재 이미지들은 한 페이지에 20개 씩 불러오는 상황
 - 콘텐츠를 보여주는 것도 중요하지만 메인 배너가 먼저 보여야 유저가 지루하지 않아 이탈율이 적을 거라고 판단

### 하지만 결과는?
 - CLS: 0.15 -> 0.44로 하락

### 왜 이런 현상이 발생했을까?
 - HomeContent 내부의 이미지가 가장 큰 콘텐츠이기 때문이다.
 - LCP 요소가 lazy 되면 LCP 지표가 나빠진 것

>**나는 배너가 빨리 보여야 유저가 지루해하지 않을 거라 판단하므로 LCP 점수를 높이기 위해 레이지 로딩을 제거하는 건 옳지 못하다고 생각한다.**

## 시맨틱 태그의 중요성

 - **[LCP (Largest Contentful Paint)](https://web.dev/articles/lcp?hl=ko)**
   - 가장 큰 시각적 콘텐츠가 렌더링되는 시간
   - `<img>`, `<video>`, `<h1>~<h6>`, `<picture>`, `background-image`(조건부)

 - **[FCP (First Contentful Paint)](https://web.dev/articles/fcp?hl=ko)**
   - 첫 텍스트나 이미지 등 콘텐츠가 브라우저에 표시되는 시간
   - `<p>`, `<img>`, `<svg>`, `<canvas>`, `<h1>` 등 최초 렌더링 가능한 요소

 - **[CLS (Cumulative Layout Shift)](https://web.dev/articles/cls?hl=ko)**
   - 레이아웃이 얼마나 불안정한지를 측정
   - `<img>` (너비/높이 미지정 시), 동적 `<div>/<section>` 등이 원인

 - **[INP (Interaction to Next Paint)](https://web.dev/articles/inp?hl=ko)**
   - 사용자의 입력(클릭 등) 이후 반응 속도
   - `<button>`, `<input>`, `<a>`, `onclick` 핸들러 포함 요소 전반

 - **[TTFB (Time to First Byte)](https://web.dev/articles/ttfb?hl=ko)**
   - 서버에서 첫 바이트를 받는 시간
   - 직접적인 DOM 요소는 없지만, 서버 응답과 관련 있음 (SSR 영향 큼)

### 각 요소가 중요한 이유
 - **`<img>`**
   - 가장 빈번한 LCP 원인 요소
   - `loading="lazy"` 사용 시 오히려 LCP 지연, 중요한 이미지는 `eager`로 처리

 - **`<video>`**
   - `poster` 속성이 있을 경우 LCP 대상이 될 수 있음

 - **`<h1>`, `<h2>` 등**
   - 크기가 크고 위쪽에 있다면 LCP로 잡힐 가능성 있음

 - **`<div>`, `<section>` 등**
   - 내부 콘텐츠 변화로 인한 레이아웃 시프트(CLS) 유발 가능

 - **`<button>`, `<input>`, `<a>`**
   - NP 지표에서 클릭/입력 후 반응 시간 측정 대상