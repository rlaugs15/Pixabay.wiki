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
   - 브라우저 이미지 프리로드 (new Image() 전략)

## 해결 방법
**지금 상황(오픈 API + 리액트)에서는 네 가지 방법으로 제한된다고 판단**
 - 중요 이미지에 `loading="eager` 지정
 - 브라우저 이미지 프리로드 (new Image() 전략)
 - 탠스택 쿼리의 prefetchQuery 사용
 - 화면에 보이지 않는 이미지들은 lazy-loading

### 주요 조합표

전략 | 위치 | 설명
-- | -- | --
prefetchQuery() | MainLayout | 이미지 URL 등 API 데이터를 먼저 가져옴
브라우저 이미지 프리로드 (new Image() 전략) | HomeHero | 브라우저가 이미지를 미리 다운로드하게 만듦
`<img loading="eager" fetchPriority="high">` | HomeHero | 해당 이미지를 가장 먼저 렌더하도록 브라우저에 힌트 줌


### 1. 콘텐츠 컴포넌트에 lazy-loading 적용
<img width="722" alt="Image" src="https://github.com/user-attachments/assets/17df3c0a-f2b4-45cf-ae1f-82f7f2fc73b7" />

```typescript
//HomeHero.tsx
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

### 3. 배너 이미지(HomeHero)에 `loading="eager` 지정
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

### 4. 브라우저 이미지 프리로드 (new Image() 전략)
 - 이미지를 미리 **브라우저 수준에서 다운로드**
 - 이미지가 실제로 `<img>`로 렌더되기 전에 브라우저 캐시에 미리 저장

```tsx
const { data } = useQuery({
  queryKey: imageKeys.listWithParams({ per_page: 3 }),
  queryFn: () => api.getImages({ per_page: 3 }),
});

useEffect(() => {
  if (data?.[0]?.largeImageURL) {
    const preloadImage = new Image();
    preloadImage.src = data[0].largeImageURL;
  }
}, [data]);
```
#### 작동 방식
1. `new Image()` 객체를 만들고
2. src에 이미지 URL을 넣으면
3. 브라우저는 해당 이미지를 다운로드해서 **캐시에 저장**
4. 이후 같은 URL의 `<img>`가 렌더되면 **네트워크 요청 없이 바로 캐시에서 불러온다.**

#### 장점
 - 브라우저가 이미지를 **진짜로 다운로드** 하기 때문에 LCP 개선에 실질적인 효과
 - `<img>` 렌더 이전이라면 즉시 효과 발현

#### 주의점
 - useEffect가 너무 늦게 실행되면 이미 `<img>`가 렌더되었을 수 있음
 - **이미지가 조건부로 렌더되는 경우에 가장 효과적**

>[**new Image()란?**](https://inpa.tistory.com/entry/JS-%F0%9F%93%9A-%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EA%B0%9D%EC%B2%B4-%EC%82%AC%EC%9A%A9%EB%B2%95)
> - 이미지 객체를 동적으로 생성할 때 사용
> - HTML에 `<img>` 태그를 넣지 않고도 자바스크립트 코드에서 이미지를 만들고, 불러오고, 조작할 수 있게 해주는 기능
> - **주요 활용처**
>   - 이미지 프리로드: 웹 페이지에 보여주기 전에 이미지를 먼저 불러와서, 사용자에게 더 빠르게 보여주기
>   - 이미지가 로딩되었는지 확인: `onload`, `onerror` 이벤트로 이미지가 잘 불러와졌는지 확인
>   - src 속성을 나중에 설정 가능: `img.src = "..."`로 나중에 이미지 경로를 설정 가능
____

## prefetchQuery와 브라우저 이미지 프리로드 (new Image() 전략)의 차이점과 역할

전략 | 작동 위치 | 목적 | 대상 | 작동 시점
-- | -- | -- | -- | --
prefetchQuery() | React Query 레벨 (JS 메모리) | 이미지 URL을 포함한 API 데이터 미리 가져오기 | JSON, URL, 텍스트 등 | 컴포넌트 마운트 전 (예: MainLayout)
new Image().src | 브라우저 네트워크 레벨 | <img>가 사용하기 전 브라우저가 이미지를 먼저 다운로드하게 함 | 실제 이미지 파일 | <img> 렌더링 전에 실행될 때

### 둘을 함께 쓰는 이유
1. 이미지 URL이 외부 API를 통해 동적으로 제공  
2. 이걸 먼저 가져오려면 prefetchQuery()로 API 응답을 메모리에 저장 필요  
3. 가져온 image.largeImageURL을 new Image().src에 넣어야 브라우저가 그 이미지를 **미리 다운로드** 가능
____

## 어떤 요소가 LCP인지 크롬 DevTools로 확인하는 방법

#### 1. 크롬 → F12 → Performance 탭
#### 2. 녹화 시작 → 페이지 새로고침
#### 3. 아래의 타임라인에서 LCP 항목 클릭
#### 4. 우측에서 "관련 DOM 요소(Node)" 확인 가능