# 8TONGOLF 결과 카드 버전 로그 (`CARD_BUILD_TAG`)

> 저장 이미지(`CARD 01` · `CARD 02`) 하단 검정 푸터 맨 구석 `8px · rgba(255,255,255,0.22)` 초소형 각인 기준.
> 업데이트할 때마다 태그를 1줄씩 올리고, 변경 내역을 여기에 누적 기록한다.

## `r261225` (2026-12-25)
- 마블 스카이 틸(`PURE ONE PLANE · 6/6`) · 마블 샴페인 골드(`PURE TWO PLANE · 6/6`) 실물 왁스 씰 투명 누끼 적용 (방울 제거)
- 순수 `6/6` 왁스 씰 바로 아래 `순수 6/6 인증` 스티커 미니 알약 태그 추가 (혼합형 미노출)
- `CARD 02` 혼합형 상단 **근거** 문구 추가:
  - `5:1` / `4:2`: 다수 단계 개수 기반 빠른 통일 근거
  - `3:3`: **2~3줄 상세 근거** — `1순위 03 백스윙 탑 높이` → `2순위 06 피니시 높이` (`인투인`: 왼쪽 회전 많음·손 낮음 / `인아웃`: 왼쪽 회전 덜함·손 높음, `"막히는 형태"` 금지)
- `CARD 02` 불일치 단계 `동작 · 체크 · 주의` 3줄 상세화 + `순수 6/6` 6줄 고정 열 정렬
- `CARD 01/02` 하단 연습법 원문(`IMG_6789`) 복구 + 2줄 푸터(`@8tongolf / 기획 · 분석 김윤택 프로` + QR)
- 결과 화면 `#resHero` 순서 통일(`Hero → 01~06 도장 → 10초 요약 → PDF 버튼 → 사진만 깔끔하게 저장`), 상단 유틸 5버튼 숨김, `localStorage 30분 TTL`, 번개 `60fps` 경량화, PDF 버튼 2곳 `8tongolf-bio/pdf.html` 연결
- 하단 검정 바 맨 구석 초소형 버전 각인(`r261225`, `8px`, `rgba(255,255,255,0.22)`) 최초 도입

### `r261225` · GA4 13항목 패치 (2026-12-25 · 2차)
- `CARD_BUILD_TAG` 값은 `r261225` 그대로 유지 — 저장 카드(`CARD 01/02`) 디자인·문구·마블 왁스 씰·근거 박스·각인 **0px 변경 없음**
- GA4(`G-6W2BTEYMS4`) 신규 이벤트 10종 추가
  - `8tongolf-bio/pdf.html`: `pdf_viewer_open`(referent `bio`/`check`/`direct`) · `pdf_viewer_page_reach`(1~4쪽 IntersectionObserver 1회씩) · `pdf_viewer_raw_download`
  - `8tongolf-check`: `intro_scroll_pill_click` · `check_step_dropoff`(pagehide/visibilitychange hidden · 미완료 단계 1~6) · `ttl_restore_hit` / `ttl_expired_reset`(30분 TTL) · `pure_seal_impression`(`plane: one|two`) · `result_dwell_bucket`(`10s`/`30s`/`60s`/`120s+` + 결과 타입)
  - 3페이지 공통: `in_app_browser_type`(`instagram`/`kakaotalk`/`naver`/`safari`/`chrome`/`other`)
- 공통 매개변수 자동 병합: `is_returning` · `visit_count` · `in_app_browser_type`(페이지별 `8ton_visit_{bio|pdf|check}`) + `build_tag`(check 모든 이벤트 = `r261225`)
- `?notrack=1` 내부 제외 스위치(로컬 저장 `8ton_notrack` · `?notrack=0` 해제) + `navigator.webdriver` · 봇 UA 원천 차단 (제외 대상이면 gtag.js 로드 자체를 막아 `g/collect` 0건)
- 기존 이벤트 27종 이름·의미 불변 · 화면/이미지 UI 변경 0px
