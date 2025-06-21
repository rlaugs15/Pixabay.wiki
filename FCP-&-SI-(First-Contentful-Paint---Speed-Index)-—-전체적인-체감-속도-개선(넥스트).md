## FCP & SI로 간주되는 주요 요소

* 최초 화면에 보여지는 텍스트, 로고, 배경 이미지
* 스타일이 적용된 레이아웃 (헤더, 배너, Hero 섹션 등)
* 사용자 눈에 먼저 보이는 구성요소의 렌더링 시점

## 주요 문제 원인 (CSR 기반 구조 대비)

* **이미지 API 의존도**: 이미지가 늦게 로드됨 (LCP 지연)
* **CSR 중심 구조**: HTML에 콘텐츠 없음 → FCP, SI 지연
* **초기 번들 크기 증가**: 클라이언트 전용 컴포넌트로 인한 JS 부하

## 넥스트JS 구조에서 시도할 방법

(React와는 다른 접근 가능)

### 1. **서버 컴포넌트로 초기 콘텐츠 HTML 선렌더**

* 텍스트, 레이아웃, 이미지 등을 서버 컴포넌트에서 작성
* Hero 섹션을 클라이언트 컴포넌트가 아닌 서버 컴포넌트로 구성

### 2. **서버 컴포넌트 또는 Route Handler에서 처리**

```tsx
// HomeHero 컴포넌트 (서버 컴포넌트)
const images = await getImages({ per_page: 3 }, { revalidate: 3600 });
return <HeroCarousel images={images} />;
```
 - 배너를 보여주는 캐러셀에 이미지를 서버 컴포넌트에서 패칭 후 클라이언트 컴포넌트로 내려줌

### 3. **이미지 프리로드 + eager 로딩**

* `<Image>` 태그에 `priority` 혹은 `loading="eager"` 설정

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
 - 첫 이미지에만 preloading을 적용하여 빠른 렌더링
 - 첫 이미지 등장속도 향상