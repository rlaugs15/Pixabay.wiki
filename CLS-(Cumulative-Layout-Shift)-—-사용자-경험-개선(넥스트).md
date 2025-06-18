화면에서 텍스트, 이미지, 버튼 등의 위치가 갑자기 바뀌거나 밀리는 현상

## CLS를 유발하는 요소
 - 이미지나 영상이 로드되면서 공간이 뒤늦게 확보됨
 - 웹폰트가 늦게 로드되며 글자 폭이 달라짐
 - 광고, 배너 등 동적 콘텐츠가 갑자기 삽입됨
 - 초기 렌더 시 height, aspect-ratio 없이 구성된 요소

## 주요 문제 원인
 - `<img>` 요소에 명시적 width/height 또는 aspect-ratio가 없음
 - 레이아웃이 JS 실행 이후에 잡히는 클라이언트 렌더링 중심 구조
 - 스켈레톤 등 자리 확보 없이 동적 콘텐츠가 렌더됨

## 시도할 방법
 - `<Image>`에 width, height 또는 fill + aspect-ratio 적용하여 공간 확보
 - 중요한 이미지에 `<Image priority />` 사용해 즉시 로드로 이동 최소화
 - 동적 콘텐츠는 최소 높이 확보 후 Suspense 등으로 감싸기



## 해결 방법
**지금 상황(오픈 API + Next.js 15 SSR)에서는 아래와 같은 전략 적용**  
 - `<Image>`에 priority + fill + aspect-ratio 또는 width/height 적용
 - 서버 컴포넌트에서 fetch()로 이미지 데이터를 미리 받아 렌더
 - 레이아웃이 갑자기 바뀌는 요소에 미리 높이 설정 (min-h-[...] 등)

### 주요 조합표

| 전략                                     | 위치            | 설명                                   |
| -------------------------------------- | ------------- | ------------------------------------ |
| `fetch()` + SSR                        | `HomeHero.tsx`    | 이미지 위치가 클라이언트가 아닌 서버에서 먼저 정해져 CLS 방지 |
| `<Image priority fill aspect-ratio />` | `HeroCarousel.tsx`    | 이미지가 늦게 뜨더라도 공간을 확보해 layout shift 없음 |
| Suspense fallback with min-height      | `HomeContent.tsx` | 콘텐츠 렌더 전 자리 확보, 렌더링 시 이동 없음          |



### 1. 콘텐츠 컴포넌트에 lazy-loading 적용 + 공간 확보
<img width="722" alt="Image" src="https://github.com/user-attachments/assets/17df3c0a-f2b4-45cf-ae1f-82f7f2fc73b7" />

```typescript
//HomeContent.tsx
<section className="w-full relative">
  <Suspense fallback={<div className="animate-pulse w-full min-h-[500px]" />}>
    <HomeMasonrySection data={data} type={type} />
    <div ref={observerRef} className="h-[1px]" />
  </Suspense>
</section>
```
 - Suspense fallback에도 정해진 높이를 주어 CLS 방지
 - 내부 이미지들은 <Image loading="lazy" />로 기본 처리되지만, aspect-ratio 확보 필수

### 서버 컴포넌트에서 이미지 URL fetch (리액트 시절 prefetch 대체)
```ts
//app/action/image.ts
export async function getImages(
  params: ImagesParams,
  options?: NextFetchRequestConfig
): Promise<ImagesResponse> {
  const queryString = toQueryString(params);
  const res = await fetch(
    `https://pixabay.com/api/?lang=ko&key=${process.env.NEXT_PUBLIC_PIXABAY_API_KEY}&${queryString}`,
    {
      next: {
        revalidate: 300,
        ...options,
      },
    }
  );
  return res.json();
}
```
 - 클라이언트에서 이미지 URL을 동적으로 불러오는 방식은 CLS 유발 가능
 - 서버에서 먼저 데이터 확보 → HTML 구조에 포함하면 안정적인 레이아웃 확보 가능

### 3. 배너 이미지(<Image />)에 공간 확보 + priority
```tsx
<CarouselContent>
  {images?.hits.map((image, index) => (
    <CarouselItem key={image.id} className="relative w-full h-auto aspect-[16/9]">
      <Image
        src={image.largeImageURL}
        alt="배너 이미지"
        priority={index === 0} // 첫 번째 이미지에만 priority
        fill
        className="object-cover"
        sizes="100vw"
      />
    </CarouselItem>
  ))}
</CarouselContent>
```
 - fill 사용 시 반드시 부모 요소에 aspect 비율 또는 height 지정
 - 이 방식은 이미지가 늦게 로드되더라도 공간을 미리 확보하여 CLS 발생하지 않음

____

## 어떤 요소가 CLS인지 확인 방법 (크롬 DevTools)

#### 1. 크롬 → F12 → Performance 탭
#### 2. 녹화 시작 → 페이지 새로고침
#### 3. 아래의 타임라인에서 Layout Shift 항목 클릭
#### 4. 우측에 layout shift 요소(Node) 확인