웹페이지에서 가장 큰 콘텐츠 요소가 화면에 표시되는 데 걸리는 시간

## LCP로 간주되는 요소
   - `<img>`
   - `<svg>` 안에 있는 `<image>`
   - `<video>`
   - `background-image` 속성의 `url()`로 로드되는 요소

## 주요 문제 원인
<img width="349" alt="Image" src="https://github.com/user-attachments/assets/6d0b8998-09ea-4f20-ab33-03951bfb6d46" />

   - 느린 서버 응답 시간
   - 자바스크립트와 CSS의 렌더 블로킹
   - 느린 리소스 로딩 시간
   - 클라이언트측 렌더링

## 시도할 방법
   - 이미지 최적화: WebP, AVIF 등으로 포맷 변경
   - 중요 이미지에는 lazy loading 제거 또는 `loading="eager` 지정
   - 화면에 보이지 않는 이미지들은 lazy-loading 하여 불필요한 렌더링이 발생하지 않도록 시도
     - react-lazyload 등의 최적화 도구 활용
   - CDN 이미지 사용 또는 미리 렌더링된 콘텐츠 제공
   - [WebP 대응 최적화 컴포넌트](https://github.com/rlaugs15/Pixabay/wiki/LCP-%EA%B0%9C%EC%84%A0:-WebP-%EB%8C%80%EC%9D%91-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)
   - fetch()를 통한 이미지 선요청

## 해결 방법
지금 상황(오픈 API + 리액트 앱)에서는 두 가지 방법으로 제한된다고 판단
 - 중요 이미지에 `loading="eager` 지정
 - `fetch()`를 통한 이미지 선요청
 - 화면에 보이지 않는 이미지들은 lazy-loading

### fetch() 기반 프리패치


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

## 어떤 요소가 LCP인지 크롬 DevTools로 확인하는 방법

#### 1. 크롬 → F12 → Performance 탭
#### 2. 녹화 시작 → 페이지 새로고침
#### 3. 아래의 타임라인에서 LCP 항목 클릭
#### 4. 우측에서 "관련 DOM 요소(Node)" 확인 가능

