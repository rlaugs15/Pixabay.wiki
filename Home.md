# Fixabay

## 계기
 - 라프텔 이용 중 사이트의 성능이 궁금하여 Lighthouse Scoring Calculator로 측정
 - 성능이 떨어지는 부분을 내가 개선할 수 있지 않을까?

### 측정 결과
![Image](https://github.com/user-attachments/assets/0173f1eb-cf04-44a6-aba5-af2cb271738c)

### 개선이 필요한 항목
#### SI (Speed Index)
페이지 콘텐츠가 얼마나 빠르게 보이는지의 전체적인 체감 속도
- **값**: 3,170ms  
- **중요도**: 10%  
- **설명**: 전체적으로 페이지가 완전히 보이기까지 걸리는 시간을 수치화한 것이다.  
→ 느린 편이며 개선 필요.

#### LCP (Largest Contentful Paint)
가장 큰 콘텐츠(예: 큰 이미지나 텍스트 블록)가 화면에 보이기까지 걸린 시간  
- **값**: 10,043ms  
- **중요도**: 25%  
- **설명**: 사용자가 페이지에서 가장 중요하게 여기는 콘텐츠가 보이기까지의 시간  
→ **매우 느림**, 가장 큰 문제 중 하나임.

#### TBT (Total Blocking Time)
페이지가 로딩되는 동안 사용자의 입력(스크롤, 클릭 등)을 막는 시간의 합  
- **값**: 1,008ms  
- **중요도**: 30% (가장 비중 큼)  
- **설명**: JS가 오래 실행되면 버튼이 눌리지 않거나 렉처럼 느껴질 수 있음  
→ **매우 좋지 않음**, **JS 최적화** 필요.

### 개선 포인트
  - LCP 콘텐츠가 너무 늦게 렌더링됨 → 이미지 최적화, lazy loading  
  - JS 처리 시간이 너무 김 → 코드 분할, 필요한 스크립트만 불러오기  
  - Speed Index 개선 → 위 둘을 해결하면 같이 좋아질 수 있음

## LCP 개선
 - [WebP 대응 최적화 컴포넌트](https://github.com/rlaugs15/Pixabay/wiki/LCP-%EA%B0%9C%EC%84%A0:-WebP-%EB%8C%80%EC%9D%91-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)

## 컨벤션
### 반응형
#### md: 
 - 로고
 - 콘텐츠 이미지(1열)
 - 비디오 Paid Images iStock 섹션 이미지(2열)
#### lg: 
 - 콘텐츠 이미지(3열)
 - 비디오 Paid Images iStock 섹션 이미지(3열)

## 실험 내용
 - [조건부 렌더링 vs 레이지 로딩(조건부)](https://velog.io/@rlaugs15/Lazy-loading-preload%EB%A1%9C-Component-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94%ED%95%98%EA%B8%B0#%EC%A1%B0%EA%B1%B4%EB%B6%80-%EB%A0%8C%EB%8D%94%EB%A7%81-vs-%EB%A0%88%EC%9D%B4%EC%A7%80-%EB%A1%9C%EB%94%A9%EC%A1%B0%EA%B1%B4%EB%B6%80)
 - [레이아웃 시프트](https://velog.io/@rlaugs15/%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EC%8B%9C%ED%94%84%ED%8A%B8Layout-Shift)

## 트러블 슈팅 대상
### 탠스택 쿼리 키에 undefined 파라미터가 포함되는 문제
#### 문제 상황
 queryKey를 만들 때 params 객체 전체를 그대로 넣었는데, 대부분의 파라미터가 undefined인 경우가 많음.
```typescript
queryKey: imageKeys.listWithParams({
  query,
  image_type,
  orientation,
  category,
  page,
  per_page,
}),
```

이렇게 하면 다음과 같이 캐시 키가 불필요하게 달라질 수 있음
```typescript
// 두 키는 사실상 같은 요청이지만, 캐시는 다르게 동작함
['images', 'list', { query: 'cat', image_type: undefined, category: undefined }]
['images', 'list', { query: 'cat' }]
```

#### 해결 방법
undefined 값을 가진 파라미터를 필터링해서 queryKey에 포함되지 않도록 수정
```typescript
const cleanedParams = useMemo(() => {
  return Object.fromEntries(
    Object.entries(params).filter(([_, v]) => v !== undefined)
  );
}, [params]);

useQuery({
  queryKey: imageKeys.listWithParams(cleanedParams),
  queryFn: () => api.getImages(cleanedParams),
});
```

#### 결과
 - queryKey가 __의미 있는 값만 포함__되도록 정리됨
 - 동일한 요청은 동일한 키로 캐싱 → __캐시 낭비 없이 일관된 결과 제공__
 - `invalidateQueries`, `prefetchQuery`에서도 __정확한 키 매칭이 가능해짐__

####  이력서에 쓸 한 줄 요약
 - 탠스택 쿼리의 쿼리 키에 undefined 파라미터가 포함되어 캐시가 중복되는 이슈를 정제 로직으로 해결하여, 캐싱 효율과 쿼리 일관성 향상

 -  [useSearchParams Zustand를 통한 쿼리스트링 관리](https://github.com/rlaugs15/Pixabay/wiki/useSearchParams---Zustand%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%BF%BC%EB%A6%AC%EC%8A%A4%ED%8A%B8%EB%A7%81-%EA%B4%80%EB%A6%AC)