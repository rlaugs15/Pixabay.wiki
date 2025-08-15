# Fixabay

## 계기
 - 라프텔 이용 중 사이트의 성능이 궁금하여 라이트하우스로 성능 측정
 - 성능이 떨어지는 부분을 내가 개선할 수 있지 않을까?라는 부분에서 시작

### Pixabay를 선택한 이유
 - 이미지 중심 서비스로서 LCP, CLS 같은 성능 지표 분석이 용이
 - 오픈 API를 제공해 클론 사이트를 빠르게 구현 가능

### Fixabay 측정 결과(개선 전)
<img width="703" alt="Image" src="https://github.com/user-attachments/assets/432e5db9-7276-42c4-ae68-f1580aa81601" />

### Fixabay 측정 결과(개선 후)
<img width="764" alt="Image" src="https://github.com/user-attachments/assets/2460f4e9-acf5-4aec-a56d-4d083c4745f2" />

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

## 개선 포인트 요약

| 지표                                    | 리액트 기반 개선 전략 (CSR)                                                                                                            | 넥스트 기반 개선 전략 (SSR + RSC)                                                                                                        |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **LCP**<br>(Largest Contentful Paint) | - `prefetchQuery()`로 이미지 URL 미리 가져오기<br>- `new Image().src`로 브라우저 프리로드<br>- `<img loading="eager" fetchpriority="high" />` 적용 | - **배너 이미지 데이터를 서버에서 fetch**<br>- `<Image priority={index === 0} />`로 **첫 이미지만 preload**<br>- `next/image`의 WebP 자동 변환          |
| **FCP**<br>(First Contentful Paint)   | - `React.lazy + Suspense`로 번들 크기 축소<br>- `h1`, `p` 같은 텍스트를 먼저 배치                                                              | - **서버 컴포넌트에서 배너 구조와 텍스트를 먼저 렌더링**<br>- HTML에 초기 콘텐츠 포함                                                                         |
| **SI**<br>(Speed Index)               | - 코드 스플리팅으로 초기 JS 줄이기<br>- `Suspense fallback`으로 뼈대 먼저 보여주기<br>- 이미지 lazy 로딩 적용                                               | - **배너 이미지를 서버에서 fetch한 뒤 캐러셀 구성 선렌더**<br>- 첫 이미지만 preload로 브라우저 Paint 시점 앞당김                                                   |
| **CLS**<br>(Cumulative Layout Shift)  | - `<img>`에 `aspect-[16/9]` 적용으로 이미지 크기 고정<br>- `Suspense fallback`에 `min-h-[...]`로 렌더 전 공간 확보                                 | - **배너 이미지 위치를 서버에서 먼저 렌더하고 크기를 고정해 화면 밀림 방지**<br>- `<Image priority fill aspect-[16/9] />` 사용<br>- `Suspense fallback`에도 최소 높이 지정 |

## 개선 포인트
### [LCP (Largest Contentful Paint) — 최우선 개선 대상(리액트)](https://github.com/rlaugs15/Pixabay/wiki/LCP-(Largest-Contentful-Paint)-%E2%80%94-%EC%B5%9C%EC%9A%B0%EC%84%A0-%EA%B0%9C%EC%84%A0-%EB%8C%80%EC%83%81(%EB%A6%AC%EC%95%A1%ED%8A%B8))
 - 오픈 API + 리액트의 한계로 인해 가장 중요한 확장자 변환(webp)과 서버 응답 속도, SSR 기반의 초기 렌더 제한
 - 구조적 한계 안에서 최대한의 LCP 최적화를 수행
   - 브라우저 캐시 선요청 및 탠스택 쿼리 캐시 미리 적재 등을 통해 렌더 타이밍 지연을 최소화하는 데 초점

### [LCP (Largest Contentful Paint) — 최우선 개선 대상(넥스트)](https://github.com/rlaugs15/Pixabay/wiki/LCP-(Largest-Contentful-Paint)-%E2%80%94-%EC%B5%9C%EC%9A%B0%EC%84%A0-%EA%B0%9C%EC%84%A0-%EB%8C%80%EC%83%81(%EB%84%A5%EC%8A%A4%ED%8A%B8))
 - next/image 컴포넌트의 WebP 자동 지원, priority 등의 기능 사용

### [CLS (Cumulative Layout Shift) — 사용자 경험 개선(리액트)](https://github.com/rlaugs15/Pixabay/wiki/CLS-(Cumulative-Layout-Shift)-%E2%80%94-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%BD%ED%97%98-%EA%B0%9C%EC%84%A0(%EB%A6%AC%EC%95%A1%ED%8A%B8))
 - 오픈 API + 리액트의 구조적 한계로 인해 이미지 크기 사전 파악 및 SSR 기반의 레이아웃 안정화에 제한
 - **구조적 한계 안에서 다음 전략을 적용해 CLS를 안정적으로 개선**
   - `<img>`에 `loading="eager"` 적용: 초기 렌더 타이밍에 이미지 공간 확보
   - `aspect-[16/9]`으로 고정 비율 설정: 콘텐츠 밀림 방지
   - `fetchpriority="high"` 지정: 이미지 지연 로딩으로 인한 위치 변경 방지

### [CLS (Cumulative Layout Shift) — 사용자 경험 개선(넥스트)](https://github.com/rlaugs15/Pixabay/wiki/CLS-(Cumulative-Layout-Shift)-%E2%80%94-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%BD%ED%97%98-%EA%B0%9C%EC%84%A0(%EB%84%A5%EC%8A%A4%ED%8A%B8))
 - 콘텐츠 이동(CLS)을 방지하기 위해 SSR 시점에 이미지 공간을 미리 확보
 - next/image의 fill + aspect-ratio 조합으로 이미지가 늦게 떠도 구조가 흔들리지 않게 처리
 - 렌더 전 자리 확보 → 렌더 후 이동 없음 → 사용자 경험 개선

### [FCP & SI (First Contentful Paint / Speed Index) — 전체적인 체감 속도 개선(리액트)](https://github.com/rlaugs15/Pixabay/wiki/FCP-&-SI-(First-Contentful-Paint---Speed-Index)-%E2%80%94-%EC%A0%84%EC%B2%B4%EC%A0%81%EC%9D%B8-%EC%B2%B4%EA%B0%90-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0(%EB%A6%AC%EC%95%A1%ED%8A%B8))
 - 구조적 한계 안에서 다음 전략을 통해 FCP & SI 점수 개선을 시도
   - React.lazy와 Suspense를 활용한 초기 번들 크기 축소
> - 여전히 SSR 기반의 서버 콘텐츠 제공이 불가능하므로, FCP/SI 점수는 구조적으로 완벽한 개선은 어려움
> - 코드 분리와 텍스트 우선 렌더링 전략을 통해 체감 성능을 어느 정도 확보

### [FCP & SI (First Contentful Paint / Speed Index) — 전체적인 체감 속도 개선(넥스트)](https://github.com/rlaugs15/Pixabay/wiki/FCP-&-SI-(First-Contentful-Paint---Speed-Index)-%E2%80%94-%EC%A0%84%EC%B2%B4%EC%A0%81%EC%9D%B8-%EC%B2%B4%EA%B0%90-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0(%EB%84%A5%EC%8A%A4%ED%8A%B8))
 - CSR에서 불가능했던 초기 HTML 콘텐츠 포함, 서버에서의 이미지 사전 패칭을 통해 FCP & SI의 속도 향상
 - 이미지 중심 서비스에서 LCP, SI 지연을 일으키던 **오픈 API 의존 문제**를 서버 컴포넌트 구조로 해결

## [리액트 성능 최적화(불필요한 리렌더링 줄이기)](https://github.com/rlaugs15/Pixabay/wiki/%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94(%EB%B6%88%ED%95%84%EC%9A%94%ED%95%9C-%EB%A6%AC%EB%A0%8C%EB%8D%94%EB%A7%81-%EC%A4%84%EC%9D%B4%EA%B8%B0))
**초기 구현 과정에서 다음과 같은 불필요한 렌더링 문제가 있었고, 이를 개선하기 위한 전략을 적용**

 - **컴포넌트로 분리**: 기능 단위로 나눠 필요한 부분만 렌더
 - **상태 범위 최소화**: 부모가 아닌 자식에서 상태를 관리해 영향 축소
 - **children props 활용**: 무거운 컴포넌트를 children으로 분리해 렌더링 최소화
 - **메모화 최소 적용**: useMemo, useCallback은 props 최적화에만 사용, 과도한 적용은 피함

## 실험 내용
 - [조건부 렌더링 vs 레이지 로딩(조건부)](https://velog.io/@rlaugs15/Lazy-loading-preload%EB%A1%9C-Component-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94%ED%95%98%EA%B8%B0#%EC%A1%B0%EA%B1%B4%EB%B6%80-%EB%A0%8C%EB%8D%94%EB%A7%81-vs-%EB%A0%88%EC%9D%B4%EC%A7%80-%EB%A1%9C%EB%94%A9%EC%A1%B0%EA%B1%B4%EB%B6%80)
 - [레이아웃 시프트](https://velog.io/@rlaugs15/%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EC%8B%9C%ED%94%84%ED%8A%B8Layout-Shift)

## 현재 구조에서의 성능 최적화 한계 -> 넥스트로 마이그레이션

성능 지표 | 현재 수치 | 구조적 한계 | 적용한 대응 | 개선 가능성
-- | -- | -- | -- | --
FCP (First Contentful Paint) | 2,593ms | CSR 구조로 HTML 초기 콘텐츠 없음 | 없음 (불가) | 어려움
SI (Speed Index) | 3,300ms | 이미지와 초기 콘텐츠 렌더 지연 | HomeHero 로딩 단순화 | 제한적
LCP (Largest Contentful Paint) | 7,536ms | 오픈 API 이미지 지연 + CSR 구조 | prefetchQuery, new Image(), loading="eager" | 일부 가능
TBT (Total Blocking Time) | 64ms | 없음 (JS 블로킹 최적화 완료) | 경량 코드, React 성능 최적화 | 매우 양호
CLS (Cumulative Layout Shift) | 0.22 | 이미지 크기 사전 정보 없음 | aspect-[16/9], eager, Skeleton | 잘 개선됨

## 후기
 - ### [레이지 로딩을 적용했더니 오히려 점수가 떨어졌다?](https://github.com/rlaugs15/Pixabay/wiki/%EB%A0%88%EC%9D%B4%EC%A7%80-%EB%A1%9C%EB%94%A9%EC%9D%84-%EC%A0%81%EC%9A%A9%ED%96%88%EB%8D%94%EB%8B%88-%EC%98%A4%ED%9E%88%EB%A0%A4-%EC%A0%90%EC%88%98%EA%B0%80-%EB%96%A8%EC%96%B4%EC%A1%8C%EB%8B%A4%3F)

 - ### [라이트하우스에서 시맨틱 태그의 중요성](https://github.com/rlaugs15/Pixabay/wiki/%EB%9D%BC%EC%9D%B4%ED%8A%B8%ED%95%98%EC%9A%B0%EC%8A%A4%EC%97%90%EC%84%9C-%EC%8B%9C%EB%A7%A8%ED%8B%B1-%ED%83%9C%EA%B7%B8%EC%9D%98-%EC%A4%91%EC%9A%94%EC%84%B1)
   - 시맨틱 태그는 SEO 뿐 아니라 라이트하우스 점수에도 영향을 미친다.

 - ### [왜 리액트 서버 컴포넌트를 쓰지 않고 넥스트JS로 바꿨나?](https://github.com/rlaugs15/Pixabay/wiki/%EC%99%9C-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%84%9C%EB%B2%84-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EB%A5%BC-%EC%93%B0%EC%A7%80-%EC%95%8A%EA%B3%A0-%EB%84%A5%EC%8A%A4%ED%8A%B8JS%EB%A1%9C-%EB%B0%94%EA%BF%A8%EB%82%98%3F)
   - SSG / ISR 지원
   - 이미지 최적화(webp)
   - 쉬운 사용법으로 인한 생산성 증가
