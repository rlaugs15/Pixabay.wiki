**URL이 곧 상태다**라는 느낌으로 해보았다.  
 쿼리스트링을 잘 관리하면 사용성 + 확장성 + 유지보수성이 한꺼번에 좋아진다.

## 문제 상황

Pixabay API를 통해 **이미지 또는 영상 콘텐츠**를 보여주는 서비스를 만들고 있었다.  
사용자는 버튼을 클릭해 `"image"` 또는 `"video"`를 선택하고,  
하단 콘텐츠 영역에는 선택된 타입에 맞는 콘텐츠가 **무한 스크롤**로 나와야 했다.

### 초기 구현 (비효율적 구조)
각각의 api 패칭을 쿼리 훅으로 만들어 관리했다.

```tsx
// Home.tsx
const { type } = useQueryParamsStore();

const {
  data: imageData,
  fetchNextPage: fetchImageNextPage,
} = useInfiniteImages();

const {
  data: videoData,
  fetchNextPage: fetchVideoNextPage,
} = useInfiniteVideos();

const data = type === "video" ? videoData : imageData;
const fetchNextPage = type === "video" ? fetchVideoNextPage : fetchImageNextPage;
```

 - `useInfiniteImages`, `useInfiniteVideos` 중복
 - `type === "video"` 같은 조건 분기 반복
 - 필터(order, category) 추가 시 수정 범위 커짐
 - 컴포넌트가 뷰 + 상태 관리 + 요청 분기까지 모두 처리

---

## 리팩토링 목표

__1. 훅 통합:__ 이미지/영상 API를 하나의 훅으로 통합  
__2. 전역 상태:__ Zustand로 모든 쿼리 상태 통합  
__3. 쿼리스트링 연동:__ useSearchParams + Zustand 동기화  
__4. 조건부 파라미터:__ type에 따라 image_type 또는 video_type만 포함  
__5. 단순 컴포넌트:__ 컴포넌트는 "뷰만 담당"하도록 설계  

---

## 상태 관리 (Zustand)

```ts
// store/queryStore.ts
interface QueryParamsStore {
  type: "image" | "video";
  order: "ec" | "latest" | "popular";
  image_type: ImageType;
  video_type: VideoType;
  category: Category;
  setType: (value: "image" | "video") => void;
  setOrder: (value: "ec" | "latest" | "popular") => void;
  setImageType: (value: ImageType) => void;
  setVideoType: (value: VideoType) => void;
  setCategoty: (value: Category) => void;
  initFromSearchParams: (params: URLSearchParams) => void;
  createPixabayQueryParams: (page: number) => Record<string, any>;
}
```

### 핵심 유틸: createPixabayQueryParams
```ts
createPixabayQueryParams: (page) => {
  const { type, order, image_type, video_type, category } = get();
  return {
    per_page: 20,
    page,
    category,
    editors_choice: order === "ec" ? true : undefined,
    order: order === "ec" ? undefined : order,
    image_type: type === "image" ? image_type : undefined,
    video_type: type === "video" ? video_type : undefined,
  };
}
```

* `type`: 현재 콘텐츠 타입
* `order`: 정렬 방식 (편집자 추천, 최신순, 인기순)
* 모든 필터는 중앙에서 관리

---

## useInfiniteContents 훅

```ts
// hooks/useInfiniteContents.ts
export default function useInfiniteContents() {
  const {
    type,
    order,
    image_type,
    video_type,
    category,
    createPixabayQueryParams,
  } = useQueryParamsStore();

  return useInfiniteQuery({
    queryKey: ["contents", type, order, image_type, video_type, category],
    queryFn: ({ pageParam = { page: 1 } }) => {
      const params = createPixabayQueryParams(pageParam.page);
      return type === "video" ? api.getVideos(params) : api.getImages(params);
    },
    initialPageParam: { page: 1 },
    getNextPageParam: (_, __, lastPageParam) => ({
      page: lastPageParam.page + 1,
    }),
  });
}
```

---

## 쿼리스트링 동기화 (useSearchParams)
```ts
const setTypeParamsClick = (value: string) => {
  const type = TYPE_MAP[value] ?? "image";
  const imageType = IMAGE_TYPE_MAP[value];
  const videoType = VIDEO_TYPE_MAP[value];

  const newParams = new URLSearchParams(searchParams);
  newParams.set("type", type);
  setType(type);

  if (type === "image" && imageType) {
    setImageType(imageType);
    newParams.set("image_type", imageType);
    newParams.delete("video_type");
  }

  if (type === "video" && videoType) {
    setVideoType(videoType);
    newParams.set("video_type", videoType);
    newParams.delete("image_type");
  }

  setSearchParams(newParams); // URL 업데이트
};
```
 - 클릭 시 URL + Zustand 상태 모두 변경

## 최종 Home 컴포넌트

```tsx
// Home.tsx
const [searchParams, setSearchParams] = useSearchParams();
const { type, initFromSearchParams, setOrder } = useQueryParamsStore();

useEffect(() => {
  initFromSearchParams(searchParams);
}, [searchParams]);

const { data, fetchNextPage } = useInfiniteContents();

return (
  <>
    {data?.pages.map((page) =>
      page.hits.map((item) => (
        <img
          key={item.id}
          src={type === "video" ? item.videos.tiny.thumbnail : item.webformatURL}
          alt="콘텐츠 썸네일"
        />
      ))
    )}
  </>
);
```

---

## 리팩토링 전후 비교

| 항목      | 리팩토링 전                                   | 리팩토링 후                         |
| ------- | ---------------------------------------- | ------------------------------ |
| API 훅   | `useInfiniteImages`, `useInfiniteVideos` | `useInfiniteContents` 단일화      |
| 분기 처리   | 컴포넌트 곳곳 `if (type === ...)`              | 훅과 Zustand에서 처리                |
| 파라미터 관리 | props로 넘기거나 훅 내부 하드코딩                    | Zustand 상태 기반 유틸 함수 사용         |
| URL 관리  | 없음 또는 불완전                                | `useSearchParams` + Zustand 연동 |
| 유지보수    | 확장성 낮고 반복 많음                             | 재사용성과 가독성 모두 우수                |

---

## 후기

### 복잡한 조건부 API 요청의 해결
 - Zustand로 필터 상태 중앙 집중
 - queryKey를 상태 기반으로 설계 → 자동 캐싱 & 리패칭
 - createPixabayQueryParams()로 조건부 파라미터 처리
 - useSearchParams와 동기화하여 URL 관리도 깔끔하게

### 확장 시에도 대응이 쉬움
 - orientation, colors, min_width, safesearch 등 필터가 추가되더라도 Zustand와 createPixabayQueryParams만 수정하면 끝
 - 컴포넌트는 여전히 뷰만 책임지게 되어 변경 영향 최소화