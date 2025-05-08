## 문제 원인
<img width="271" alt="Image" src="https://github.com/user-attachments/assets/7dd8d5df-8f39-4796-800e-0091c9ba89fa" />

 - 이미지나 광고가 로드되면서 콘텐츠가 밀려나는 현상 발생

## 시도할 방법
 - `<img>`에 `loading="eager"` 및 `fetchpriority="high"`를 함께 명시해 LCP와 CLS를 동시에 개선
 - 고정된 높이의 컨테이너를 미리 렌더링 (예: min-height)
 - 동적 콘텐츠(예: 배너, 폰트, 광고 등)는 애니메이션 없이 공간 확보 후 로드
 - 이미지 컴포넌트화할 때 스타일로 크기 고정해주기

## 해결 방법
 - `<img>`에 `loading="eager"` 적용

## 결과
<img width="360" alt="Image" src="https://github.com/user-attachments/assets/f9b62b24-cd13-4d81-82e3-30ba2e71e0cd" />

 - HomeHero 컴포넌트의 슬라이드 이미지에 loading="eager" 옵션을 명시한 뒤, CLS 점수가 0.17 → 0.00으로 개선

### loading="eager"란?
 - 브라우저가 해당 이미지를 __지연(lazy)이 아닌 즉시 로드__하게 만드는 속성
 - 일반적으로 LCP 후보(슬라이드, 히어로 이미지 등)는 eager로 설정하는 것이 최적

### 적용 코드
```tsx
<img
  src={image.largeImageURL}
  alt={`slide-${image.id}`}
  loading="eager" // CLS 개선 핵심
  fetchpriority="high" // LCP까지 함께 최적화 (선택 사항)
  className="w-full h-auto object-cover object-center"
/>
```