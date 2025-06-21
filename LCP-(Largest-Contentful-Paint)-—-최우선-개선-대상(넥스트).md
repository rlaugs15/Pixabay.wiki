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
 - next/image 컴포넌트 사용: WebP 자동 지원, priority 등의 기능
 - 서버 컴포넌트에서 이미지 사전 fetch: HTML과 함께 초기 렌더에 포함

## 해결 방법

### 1. next/image 컴포넌트 사용 및 priority 속성 사용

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

#### next/image 컴포넌트 사용
 - WebP 포맷으로 변환: 더 가볍게 로딩
 - next.config.js의 images.domains 설정을 통해 외부 이미지도 자동 최적화
 - lazy loading 기본 적용: `priority`가 없으면 자동으로 `loading="lazy"` 처리되어 **첫 화면이 아닌 이미지의 불필요한 로딩을 방지**

#### priority 속성
 - LCP 대상 이미지를 우선 로드하게 하여 실제로 Paint 타이밍 앞당김
 - LCP 대상인 첫 이미지만 preloading
