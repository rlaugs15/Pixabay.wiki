웹페이지에서 가장 큰 콘텐츠 요소가 화면에 표시되는 데 걸리는 시간

## LCP로 간주되는 요소
   - `<img>`
   - `<svg>` 안에 있는 `<image>`
   - `<video>`
   - `background-image` 속성의 `url()`로 로드되는 요소

## 주요 문제 원인

   - 느린 서버 응답 시간
   - 자바스크립트와 CSS의 렌더 블로킹
   - 느린 리소스 로딩 시간
   - 클라이언트측 렌더링

## 시도할 방법
   - **이미지 최적화: WebP, AVIF 등으로 포맷 변경(핵심)**
   - 중요 이미지에는 lazy loading 제거 또는 `loading="eager` 지정
   - 화면에 보이지 않는 이미지들은 lazy-loading 하여 불필요한 렌더링이 발생하지 않도록 시도
     - react-lazyload 등의 최적화 도구 활용
   - CDN 이미지 사용 또는 미리 렌더링된 콘텐츠 제공
   - 탠스택 쿼리의 prefetchQuery 사용
   - ~~fetch()를 통한 이미지 선요청~~

## 해결 방법
**지금 상황(오픈 API + 리액트 앱)에서는 세 가지 방법으로 제한된다고 판단**
 - 중요 이미지에 `loading="eager` 지정
 - ~~`fetch()`를 통한 이미지 선요청~~
 - 탠스택 쿼리의 prefetchQuery 사용
 - 화면에 보이지 않는 이미지들은 lazy-loading

### 1. 콘텐츠 컴포넌트에 lazy-loading 적용
<img width="722" alt="Image" src="https://github.com/user-attachments/assets/17df3c0a-f2b4-45cf-ae1f-82f7f2fc73b7" />

```typescript
<section className="w-full relative">
  <Suspense fallback={<div className="animate-pulse w-full min-h-[500px]" />}>
        <HomeMasonrySection data={data} type={type} />
        <div ref={observerRef} className="h-[1px]" />
      </Suspense>
</section>
```
 - 현재 이미지들은 한 페이지에 20개 씩 불러오는 상황
 - 콘텐츠를 보여주는 것도 중요하지만 메인 배너가 먼저 보여야 유저가 지루하지 않아 이탈율이 적을 거라고 판단

### 2. 탠스택 쿼리의 prefetchQuery 사용
```ts
//MainLayout.tsx(루트 레이아웃)
export default function MainLayout() {
  const { pathname } = useLocation();
  const isHomePage = pathname === "/";

  //배너 이미지를 미리 캐시
  const queryClient = useQueryClient();
  useEffect(() => {
    queryClient.prefetchQuery({
      queryKey: imageKeys.listWithParams({ per_page: 3 }),
      queryFn: () => api.getImages({ per_page: 3 }),
      staleTime: 1000 * 60 * 5,
    });
  }, []);
  return (
    <div className="w-screen">
      {isHomePage && <HomeHero />}
      <main className="w-full px-4">
        <Outlet />
      </main>
    </div>
  );
}
```
 - LCP 대상 이미지(API로 받아온)를 **미리 캐시에 저장**
 - 이미지를 렌더링할 때 API 지연 없이 즉시 표시되어 **LCP 개선 효과**

#### 이 방식이 LCP에 좋은 이유
 - 기존에는 HomeHero 마운트 시점에 API 호출 → 응답 지연 → `<img>` 늦게 렌더
 - prefetchQuery를 통해 **미리 데이터 준비** → <img>는 렌더 타이밍에 **즉시 렌더**

### 3. 배너 이미지에 `loading="eager` 지정
```tsx
<img
  src={image.largeImageURL}
  alt={`slide-${image.id}`}
  loading="eager" //
  fetchPriority="high"
  className="w-full h-auto aspect-[16/9] object-cover"
/>
```
 - **loading="eager"**
   - 브라우저가 해당 이미지를 지연(lazy)이 아닌 즉시 로드하게 만드는 속성
 - **fetchpriority="high"**
   - 브라우저가 해당 리소스를 최우선 순위로 가져오도록 지시

____

## 보류
### fetch() 기반 프리패치
 - **브라우저에게 이미지 파일을 먼저 요청해서, 캐시에 저장해두는 방식**
 - 나중에 `<img src="...">`가 렌더될 때 브라우저가 이미 받아둔 이미지를 바로 보여줄 수 있어서 LCP 개선에 도움

**코드 예시**
```typescript
// 이미지 URL을 받아 fetch 요청만 보내는 함수
const prefetchImage = (url: string) => {
  fetch(url, { mode: "no-cors" }) // 이미지라 CORS 설정 필요 없음
    .then(() => {
      console.log("이미지 프리패치 성공", url);
    })
    .catch((err) => {
      console.log("프리패치 실패", err);
    });
};
```
### 과정
1. `<img src="...">`는 이미지를 즉시 보여주면서 처음 다운로드  
2. `fetch("...")`는 이미지를 미리 받아놓기만 함 (화면에 보이진 않음)  
3. 브라우저는 해당 이미지를 캐시에 보관  
4. 나중에 `<img>`가 같은 URL로 렌더되면, 이미 받아놓은 걸 바로 씀  

### HomeHero 컴포넌트에서 선요청
```typescript
useEffect(() => {
  const firstImageUrl = imagesData?.hits?.[0]?.largeImageURL;

  if (firstImageUrl) {
    prefetchImage(firstImageUrl); // 첫 이미지 미리 요청
  }
}, [imagesData]);
```
 - 여러 장을 다 prefetch할 필요 없음. 가장 첫 장만 하면 됨

### 의문: 브라우저가 DOM을 렌더링한 후 useEffect가 실행되면 이미 늦은 거 아닌가?
 - useEffect의 fetch() 방식은 "진짜 LCP 대상이 마운트되기 전에 실행된다면" 유효
 - 하지만 이미 LCP 요소가 렌더된 이후에 실행된다면 효과는 거의 없음

#### 리액트의 랜더 흐름
1. 컴포넌트 렌더링 (`<img>` 포함)
2. 화면 Paint (LCP는 이 순간 기준으로 측정)
3. useEffect 실행(이 시점에 fetch가 실행되면 이미 LCP 측정은 끝났을 수 있음)

### 유효한 경우
 - 첫 렌더에는 `<img>`가 아직 없고
 - `useEffect(fetch())`가 먼저 실행돼서 이미지가 캐시에 선요청
 - 이후 `<img>`가 마운트될 때 즉시 캐시 사용

#### 유효한 경우의 예시
```typescript
const { data: imagesData } = useImages();

// 이 시점엔 DOM에 img가 아직 없음
useEffect(() => {
  if (imagesData?.hits[0]?.largeImageURL) {
    fetch(imagesData.hits[0].largeImageURL, { mode: "no-cors" });
  }
}, [imagesData]);

return (
  <div>
    {/* 이게 나중에 조건에 따라 렌더됨 */}
    {imagesData?.hits.length && (
      <img src={imagesData.hits[0].largeImageURL} />
    )}
  </div>
);
```

## 어떤 요소가 LCP인지 크롬 DevTools로 확인하는 방법

#### 1. 크롬 → F12 → Performance 탭
#### 2. 녹화 시작 → 페이지 새로고침
#### 3. 아래의 타임라인에서 LCP 항목 클릭
#### 4. 우측에서 "관련 DOM 요소(Node)" 확인 가능