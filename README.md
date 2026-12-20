# 깨비짱픽 · AI 비서 꿀템 저장소

인스타그램 `@kkaebijjang.pick` 프로필에 연결하는 전용 멀티링크 페이지입니다.

- 공개 주소: https://goeun1174.github.io/kkaebijjang-pick/
- 파일: `index.html` (페이지 본체), `profile.png` (프로필 이미지)

## 꿀템 링크 추가하는 법

`index.html` 안의 `LINKS` 배열에 객체를 하나씩 추가하면 됩니다.

```js
const LINKS = [
  {
    id: 1,
    category: "건강·차량",        // "건강·차량" | "겨울·방한" | "디지털·IT" | "살림·주방" | "육아"
    emoji: "🧣",
    title: "상품 이름",
    desc: "한 줄 소개",
    price: "9,900원",
    url: "https://link.coupang.com/..."  // 실제 발급받은 쿠팡 파트너스 링크만
  },
];
```

- `url`이 `http(s)://`로 시작하지 않는 항목은 화면에 표시되지 않습니다.
- 아직 발급되지 않은 링크를 임시(가짜) 주소로 채우지 마세요.
- 검색창은 제목·소개·카테고리·이모지에서 찾고, 카테고리 탭과 함께 동작합니다.

## 꼭 유지할 것

- 맨 위와 맨 아래의 공정위 대가성 고지 문구
  (`이 페이지의 링크를 통해 구매 시 쿠팡 파트너스 활동의 일환으로 일정액의 수수료를 제공받습니다.`)
- 상품 카드의 `rel="sponsored noopener noreferrer"` 속성
