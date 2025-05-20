### LCP (Largest Contentful Paint) — 최우선 개선 대상
웹페이지에서 가장 큰 콘텐츠 요소가 화면에 표시되는 데 걸리는 시간

 - __LCP로 간주되는 요소__
   - `<img>`
   - `<svg>` 안에 있는 `<image>`
   - `<video>`
   - `background-image` 속성의 `url()`로 로드되는 요소

 - __주요 문제 원인__
   - 느린 서버 응답 시간
   - 자바스크립트와 CSS의 렌더 블로킹
   - 느린 리소스 로딩 시간
   - 클라이언트측 렌더링
 - __해결 방법__
   - 이미지 최적화: WebP, AVIF 등으로 포맷 변경
   - 중요 이미지에는 lazy loading 제거 또는 `loading="eager"` 지정
   - 화면에 보이지 않는 이미지들은 lazy-loading 하여 불필요한 렌더링이 발생하지 않도록 시도
     - react-lazyload 등의 최적화 도구 활용
   - CDN 이미지 사용 또는 미리 렌더링된 콘텐츠 제공
   - [WebP 대응 최적화 컴포넌트](https://github.com/rlaugs15/Pixabay/wiki/LCP-%EA%B0%9C%EC%84%A0:-WebP-%EB%8C%80%EC%9D%91-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)