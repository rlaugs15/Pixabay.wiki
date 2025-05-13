## 문제 원인
<img width="271" alt="Image" src="https://github.com/user-attachments/assets/7dd8d5df-8f39-4796-800e-0091c9ba89fa" />

 - 이미지나 광고가 로드되면서 콘텐츠가 밀려나는 현상 발생

## 시도할 방법
 - `<img>`에 `loading="eager"` 및 `fetchpriority="high"`를 함께 명시해 LCP와 CLS를 동시에 개선
 - 고정된 높이의 컨테이너를 미리 렌더링 (예: whith, heigh 설정)
 - 동적 콘텐츠(예: 배너, 폰트, 광고 등)는 애니메이션 없이 공간 확보 후 로드
 - 이미지 컴포넌트화할 때 스타일로 크기 고정해주기
 - 이미지를 정적 자산으로 대체하거나 SSR 처리

## 해결 방법
 - `<img>`에 `loading="eager"` 적용

## 결과
<img width="360" alt="Image" src="https://github.com/user-attachments/assets/f9b62b24-cd13-4d81-82e3-30ba2e71e0cd" />

 - HomeHero 컴포넌트의 슬라이드 이미지에 loading="eager" 옵션을 명시한 뒤, CLS 점수가 0.17 → 0.00으로 개선

>### loading="eager"란?
> - 브라우저가 해당 이미지를 **지연(lazy)이 아닌 즉시 로드**하게 만드는 속성
> - 일반적으로 LCP 후보(슬라이드, 히어로 이미지 등)는 eager로 설정하는 것이 최적

### 왜 loading="eager"만으로 개선되었을까?
핵심은 **브라우저가 이미지를 언제 로드하느냐에 따라 레이아웃이 바뀔 수 있다는 것**

 - 기본적으로 <img>는 loading="lazy"가 적용되면, **화면에 보일 때까지 로딩을 미룬다.**
 - 이 과정에서 **초기 렌더 시 이미지 영역이 비어 있게 되어**, 이미지가 나중에 로드되면 콘텐츠가 "밀려나는" 일이 발생한다.
 - loading="eager"는 브라우저가 **초기 렌더링 시점에 이미지를 바로 불러오도록 강제**하므로, 레이아웃 구조가 처음부터 안정적으로 잡힌다.

>즉, 브라우저가 "이미지 크기를 모르고 있다가 나중에 알게 되는 것"이 CLS의 주 원인이고, eager는 이걸 사전에 해결해주는 안전장치 역할을 한다

### 적용 코드
```tsx
<img
  src={image.largeImageURL}
  alt={`slide-${image.id}`}
  loading="eager" // CLS 개선 핵심
  className="w-full h-auto object-cover object-center"
/>
```

## 추가사항
`loading="eager"`만으로도 CLS가 상당히 개선되었지만 `fetchpriority="high"`를 적용해보았다.
 - `<img>`에 `loading="eager"` 및 `fetchpriority="high"`를 함께 명시해 LCP와 CLS를 동시에 개선

>#### fetchpriority="high"란?
> - 브라우저가 해당 리소스를 **최우선 순위**로 가져오도록 지시
> - eager와 함께 쓰면 특히 **LCP 이미지의 지연 현상 및 레이아웃 이동이 크게 줄어듦**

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

