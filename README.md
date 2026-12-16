# 포스터 자판기 (poster-3cut)

동서대학교 교수학습개발센터 홍보물(포스터) 메이커 앱의 기본 틀입니다.

## 구성

- `HANDOFF.md` — 작업 인수인계 문서 (다음 작업자·Claude가 먼저 읽을 것: 규칙, 앱 구조, 테스트·영상 제작 방법, 작업 기록)
- `index.html` — "포스터 자판기" 웹앱 (구 DSU 3분 컷 포스터) (단일 HTML 파일, 브라우저에서 바로 열기)
- `demo/index.html` — 시연 영상 페이지 (GitHub Pages: https://poster-3cut.ax.dongseo.ac.kr/demo/)
- `demo/포스터자판기_시연영상.mp4` — 2분 시연 영상 (정보 입력 → 디자인 추천 → 배치 시안 → 수정·저장, 다일형·단계형, 형식 변경, 보관함)
- `design/project/` — Claude Design에서 만든 앱 화면 시안
  - `Main` 홈 · `Input` 정보 입력(1/4) · `Recommend` 디자인 추천(2/4) · `Layout` 배치 시안(3/4) · `Edit` 다듬기(4/4) · `Library` 보관함
  - `PcWork`, `PcLibrary` — PC 화면
  - `canvas.json` — 디자인 캔버스 배치 정보

> `design/` 의 `.dc.html` 파일은 Claude Design 런타임(`support.js`)용 형식이라 단독으로 열면 레이아웃만 보입니다.
