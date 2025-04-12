# LCP 개선: WebP 대응 최적화 컴포넌트

LCP 개선을 위해 WebP 포맷 우선 로딩을 적용하면서도,
.webp 확장자가 없는 API 이미지나 브라우저 호환성 문제에 대응하기 위한 안정적인 fallback 처리를 구성하고자 이 컴포넌트를 구현

## 문제
### 1. WebP가 모든 API 이미지에 존재하진 않음
 - Pixabay, Unsplash 등 일부 이미지에 .webp 확장자가 없을 수 있음

### 2. WebP를 브라우저가 지원하지 않는 경우도 존재
 - IE 또는 일부 구형 안드로이드 브라우저 등

### 3. JS 기반 WebP 감지는 SSR 환경에서 불안정
 - document.createElement 등은 서버사이드에서 작동하지 않음

## 적용 방식
### WebP 지원
 - `<picture>` 태그의 `<source type="image/webp">` 활용

### Fallback 처리
 - `<img src=...>` 태그와 onError 핸들러로 WebP 실패 시 원본 포맷 대체

### 퍼포먼스 최적화
 - `loading="lazy"` 기본 적용, 필요 시 eager 설정 가능

## SmartImage 컴포넌트
```tsx
// components/SmartImage.tsx
import React, { useState } from 'react';

interface SmartImageProps {
  src: string;
  alt: string;
  className?: string;
  loading?: 'lazy' | 'eager';
  width?: number;
  height?: number;
}

/**
 * WebP 우선 로딩 + 실패 시 원본 포맷으로 fallback
 */
const SmartImage: React.FC<SmartImageProps> = ({
  src,
  alt,
  className,
  loading = 'lazy',
  width,
  height,
}) => {
  const webpSrc = src.replace(/\.(jpg|jpeg|png)$/, '.webp');
  const [useFallback, setUseFallback] = useState(false);

  return (
    <picture>
      {!useFallback && (
        <source
          srcSet={webpSrc}
          type="image/webp"
          onError={() => setUseFallback(true)}
        />
      )}
      <img
        src={useFallback ? src : webpSrc}
        alt={alt}
        loading={loading}
        className={className}
        width={width}
        height={height}
        onError={() => setUseFallback(true)}
      />
    </picture>
  );
};

export default SmartImage;
```

### 사용 예시
```tsx
// 예: Pixabay 이미지 카드에서 사용
import SmartImage from '@/components/SmartImage';

export default function Card({ imageUrl }: { imageUrl: string }) {
  return (
    <div className="w-full max-w-md mx-auto">
      <SmartImage
        src={imageUrl}
        alt="Pixabay 이미지"
        className="rounded-lg object-cover w-full h-auto"
        width={400}
        height={300}
      />
    </div>
  );
}
```

## 동작 구조
```tsx
<picture>
  <source srcSet="example.webp" type="image/webp" onError={() => fallback()} />
  <img src="example.jpg" onError={() => fallback()} />
</picture>
```
 - 브라우저가 WebP를 지원하고 파일도 존재하면 .webp 사용
 - 둘 중 하나라도 실패하면 자동으로 .jpg 또는 .png 로 전환
 - 사용자는 아무 것도 신경 쓰지 않아도 최적화된 이미지 경험 가능

## 얻는 이점
### 퍼포먼스 향상
 - LCP 개선, 이미지 용량 감소 (WebP)

### UX 안정성
 - 이미지가 뜨지 않는 상황 완벽 대응

### 브라우저 호환성
 - WebP 미지원 환경에서도 자동 복구