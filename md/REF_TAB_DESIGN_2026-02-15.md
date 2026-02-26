# 탭 디자인 레퍼런스 모음 (50+)

> 작성일: 2026-02-15
> 목적: wakta-card 사이트의 헤더 탭(인물소개)과 카테고리 탭(ALL, 고정멤버, 중간계, 크루) 디자인 개선을 위한 레퍼런스

---

## A. 언더라인(Underline) 스타일 — 12가지

활성 탭 아래에 선(라인)을 표시하는 가장 클래식한 패턴.

| # | 스타일 | 설명 | 적용 사례 |
|---|--------|------|-----------|
| 1 | 고정 언더라인 | 활성 탭 아래 2-3px 실선, 강조색 적용 | Google Material Design, YouTube |
| 2 | 슬라이딩 언더라인 | 탭 전환 시 라인이 좌우로 부드럽게 이동 (300ms ease) | shadcn/ui, Tailwind UI |
| 3 | 그라데이션 언더라인 | 라인 자체에 gradient 적용 (예: 파랑→보라) | Spotify 웹 대시보드 |
| 4 | 글로우 언더라인 | 라인에 box-shadow 글로우 효과 추가 | 게이밍 대시보드 |
| 5 | 두꺼운 언더라인 | 4-6px 두께의 강조 라인 | Medium, Notion |
| 6 | 둥근 언더라인 | border-radius가 적용된 캡슐형 라인 | Apple Developer 문서 |
| 7 | 점선 언더라인 | dotted/dashed 스타일의 라인 | 최소주의 디자인 |
| 8 | 너비 변화 언더라인 | hover 시 라인이 0% → 100% 너비로 확장 | 포트폴리오 사이트 |
| 9 | 중앙 확장 언더라인 | 가운데에서 양옆으로 확장되는 라인 | CSS 애니메이션 데모 |
| 10 | 네온 글로우 언더라인 | 밝은 네온 컬러 + 강한 글로우 번짐 | 사이버펑크 테마 UI |
| 11 | 이중 언더라인 | 가는 라인 + 아래 글로우 spread 조합 | 다크 테마 SaaS |
| 12 | 색상 변화 언더라인 | 탭마다 다른 색상의 언더라인 | 멀티 카테고리 대시보드 |

---

## B. 필(Pill) / 캡슐 스타일 — 10가지

활성 탭에 둥근 배경을 채우는 패턴. 버튼처럼 보이는 효과.

| # | 스타일 | 설명 | 적용 사례 |
|---|--------|------|-----------|
| 13 | 솔리드 필 | 활성 탭에 불투명 배경색 + 흰 텍스트 | Bootstrap Pills |
| 14 | 반투명 필 | 활성 탭에 rgba(색상, 0.15) 배경 | Tailwind UI |
| 15 | 그라데이션 필 | 캡슐 배경에 linear-gradient 적용 | Flowbite |
| 16 | 보더 + 필 | 평소 border만, 활성 시 배경 채움 | Pagedone |
| 17 | 글라스모피즘 필 | 반투명 + backdrop-blur + 미세한 보더 | iOS 스타일 |
| 18 | 네온 필 | 글로우 배경 + 강한 box-shadow | 게이밍 UI |
| 19 | 슬라이딩 필 | 배경 캡슐이 탭 간 애니메이션으로 이동 | Framer Motion 데모 |
| 20 | 그림자 필 | 활성 캡슐에 drop-shadow 추가 | Material Design Elevated |
| 21 | 아웃라인 필 | 활성 시 테두리 색상만 변경 (배경 투명) | 미니멀 대시보드 |
| 22 | 듀얼톤 필 | 비활성은 어둡고, 활성은 밝은 배경 | 다크 모드 앱 |

---

## C. 세그먼트 컨트롤(Segmented Control) — 8가지

탭들이 하나의 트랙 위에 연결되어 있는 패턴. iOS에서 대표적.

| # | 스타일 | 설명 | 적용 사례 |
|---|--------|------|-----------|
| 23 | iOS 기본 | 라운드 트랙 안에 활성 세그먼트가 슬라이드 | iOS Settings |
| 24 | 다크 세그먼트 | 어두운 트랙 + 밝은 활성 세그먼트 | 다크 모드 앱 |
| 25 | 보더 세그먼트 | 트랙에 border만, 활성 세그먼트에 배경 | FlyonUI |
| 26 | 그라데이션 세그먼트 | 활성 세그먼트에 gradient 배경 | 프리미엄 SaaS |
| 27 | 미니멀 세그먼트 | 얇은 구분선만, 활성은 볼드 텍스트 | Apple Music 웹 |
| 28 | 네오모피즘 세그먼트 | 부드러운 inner shadow + 돌출 효과 | Soft UI Dashboard |
| 29 | 글래스 세그먼트 | glassmorphism + 프로스트 효과 | macOS 스타일 |
| 30 | 아이콘 세그먼트 | 텍스트 대신 아이콘만 사용 | 지도/리스트 뷰 전환 |

---

## D. 카드형(Card Tab) 스타일 — 6가지

탭 자체가 카드처럼 독립적으로 떠있는 패턴.

| # | 스타일 | 설명 | 적용 사례 |
|---|--------|------|-----------|
| 31 | 리프트 카드 | 활성 탭이 위로 솟아오르며 배경색 변경 | 현재 wakta-card 방식과 유사 |
| 32 | 플로팅 카드 | 탭이 본문 위에 떠있는 느낌 (그림자 강조) | Material Elevated Tabs |
| 33 | 폴더 카드 | 브라우저 탭처럼 위가 둥글고 본문과 연결 | Chrome 탭 스타일 |
| 34 | 배지 카드 | 카드 위에 카운트 배지 표시 | 알림/카운트 포함 UI |
| 35 | 그라데이션 카드 | 카드 배경에 gradient + 미세한 border | 게이밍/판타지 UI |
| 36 | 보더 카드 | 활성 시 border 색상 강조, 비활성은 투명 | 대시보드 필터 |

---

## E. 게이밍/판타지 테마 — 8가지

게임 인터페이스에서 영감을 받은 탭 스타일. wakta-card와 가장 관련 높음.

| # | 스타일 | 설명 | 적용 사례 |
|---|--------|------|-----------|
| 37 | 하스스톤 스타일 | 나무/가죽 텍스처, 금속 장식, 내부 발광 | Hearthstone 컬렉션 |
| 38 | RPG 인벤토리 | 판타지 프레임 + 아이콘, 장식적 코너 | RPG UI Pack |
| 39 | 네온 사이버펑크 | 글리치 효과 + 네온 보더 + 스캔라인 | 사이버펑크 게임 UI |
| 40 | 홀로그램 탭 | 반사광 효과 + 색상 시프트 | SF 테마 게임 |
| 41 | 크리스탈 탭 | 반투명 + 굴절 효과 + 미세한 무지개 보더 | 판타지 모바일 게임 |
| 42 | 메탈 탭 | 금속 텍스처 gradient + 리벳 장식 | 스팀펑크 UI |
| 43 | 마법진 탭 | 원형/육각형 패턴 + 룬 문자 장식 | 마법 테마 게임 |
| 44 | 다크 판타지 | 어두운 배경 + 금색/파란 보더 글로우 | 현재 wakta-card 스타일 |

---

## F. 인터랙션/애니메이션 효과 — 10가지

탭 전환 시 적용할 수 있는 다양한 효과.

| # | 효과 | 설명 |
|---|------|------|
| 45 | 슬라이드 인디케이터 | 활성 표시(라인/배경)가 이전 탭에서 다음 탭으로 슬라이드 이동 |
| 46 | 페이드 전환 | 비활성 탭은 opacity 0.5 → 활성 시 1.0으로 페이드 |
| 47 | 스케일 업 | 활성 탭이 scale(1.05~1.1)로 살짝 커짐 |
| 48 | 바운스 | 클릭 시 탭이 살짝 눌렸다 올라오는 spring 효과 |
| 49 | 배경 확산 | 클릭 지점에서 ripple 효과로 배경색 확산 |
| 50 | 아이콘 모프 | 비활성 시 outline 아이콘 → 활성 시 filled 아이콘으로 변환 |
| 51 | 텍스트 웨이트 | 비활성 font-weight 400 → 활성 700 (letter-spacing 보정 필요) |
| 52 | 글로우 펄스 | 활성 탭의 글로우가 주기적으로 밝아졌다 어두워짐 |
| 53 | 파티클 효과 | 활성 탭 주변에 미세한 빛 입자 부유 |
| 54 | 언더라인 드로우 | SVG stroke-dashoffset으로 라인이 그려지는 효과 |

---

## G. 레이아웃 변형 — 5가지

탭의 배치 자체를 변형한 패턴.

| # | 스타일 | 설명 |
|---|--------|------|
| 55 | 좌측 정렬 | 탭이 왼쪽 끝에서 시작 (현재 wakta-card 방식) |
| 56 | 중앙 정렬 | 탭 그룹이 화면 중앙에 위치 |
| 57 | 풀 와이드 | 탭이 전체 너비를 균등 분할 (flex: 1) |
| 58 | 스크롤 가능 | 탭이 많을 때 좌우 스크롤 + 양쪽 화살표 |
| 59 | 드롭다운 전환 | 모바일에서 탭 목록이 드롭다운으로 변환 |

---

## 참고 링크

### 디자인 갤러리
- Dribbble 탭 디자인: https://dribbble.com/search/tabs
- Dribbble 다크 탭: https://dribbble.com/search/tabs-dark
- Dribbble 대시보드 탭: https://dribbble.com/search/dashboard-tabs
- Mobbin 세그먼트 컨트롤: https://mobbin.com/glossary/segmented-control

### 탭 UI 종합 가이드
- Setproduct 탭 디자인 가이드: https://www.setproduct.com/blog/tabs-ui-design

### 코드 참고
- Tailwind CSS Tabs (Flowbite): https://flowbite.com/docs/components/tabs/
- shadcn/ui Tabs: https://ui.shadcn.com/docs/components/radix/tabs
- FlyonUI Tabs & Pills: https://flyonui.com/docs/navigations/tabs-pills/
- Pagedone Tabs: https://pagedone.io/docs/tabs
- Material UI Tabs: https://mui.com/material-ui/react-tabs/

### Figma 리소스
- Tab UI Elements (55 variants): https://www.figma.com/community/file/1376863533362853048
- Tab Designs (6 types): https://www.figma.com/community/file/1254555787169202060
- Interactive Tabs: https://www.figma.com/community/file/1129059271972517052
- 160+ Tab Bar Components: https://www.figma.com/community/file/1312921033225014799
- Untitled UI Tabs: https://www.untitledui.com/components/horizontal-tabs

---

## 현재 wakta-card 탭 분석 및 개선 방향

### 현재 상태
- 헤더 탭(인물소개): 언더라인(금색 3px) + 고정 위치
- 카테고리 탭(ALL 등): 카드형 리프트 스타일 + border + gradient 배경

### 개선 포인트 후보
1. 헤더 탭에 슬라이딩 언더라인 효과 추가 (향후 페이지 추가 시)
2. 카테고리 탭에 슬라이딩 인디케이터 or 글로우 강화
3. 탭 전환 시 콘텐츠 페이드 트랜지션
4. 활성 탭의 글로우 펄스 애니메이션
5. hover 시 스케일 + 그림자 강화 (현재 -translate-y만 적용)
