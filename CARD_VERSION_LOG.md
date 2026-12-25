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

### `r261225` · 상단하단 공식 정본 워드마크 + 스윙 조합 정본 이론 + STEP 390×660 한 화면 (2026-12-25 · 3차 · 수정)

- `CARD 01/02` 하단 푸터: 옛 이탤릭 `@8tongolf` 텍스트 → **공식 정본 순백 벡터 워드마크(8TONGOLF, `assets/logo_wordmark_white.png`)** + 깔끔한 `@8tongolf` 핸들. 2줄 푸터(`8TONGOLF · @8tongolf` / `기획 · 분석 김윤택 프로`) · QR · 빌드 각인(`r261225`) · 마블 왁스 씰 · `순수 6/6 인증` 태그 불변. 워드마크 로드 실패 시 기존 이탤릭 텍스트 자동 폴백.
- `CARD 01/02` 상단 리본: 공식 정본 순백 워드마크 유지(2차 적용분) 확인 (canvas trace `mast-brand` `img:true` 실측).
- 스윙 조합 정본 이론(2026-12-25 16:39 KST) 반영
  - `01 어드레스`: 원플 `양어깨 수평 + 상체 더 숙임` / 투플 `원플레인보다 서 있음 · 척추 우측 살짝 기울임`
  - `03 백스윙 탑`: 원플 `왼어깨가 낮아지는 턴` / 투플 `왼어깨 높은 포지션 턴 · 어깨면과 왼팔면 분리`
  - `04 다운스윙`: 원플 `왼어깨가 열리는 조합` / 투플 `왼어깨가 열리지 않는 조합 · 우측 공간 인아웃(in-out)`
  - 혼합 충돌: `원플레인 낮은 어깨턴 + 투플레인 → 다운스윙 왼어깨 열림 → 턴이 섞여 얼리익스텐션(Early Extension)이 생기는 가장 큰 이유` / `투플레인 높은 어깨턴 + 낮은 탑(원플레인 탑) → 왼어깨 열리지 않음 + 과한 플랫 스윙 → 큰 훅·큰 슬라이스 원인`
  - 적용 위치: `STEPS` 01·03·04 `pts`·`mix`, `VER_DIFF` 01·03·04, `VER_3L`(CARD 02 3줄) 01·03·04, `#mixedNote` 자주 섞이는 조합 TOP 2
- 상단 중복 장식 숨김(CSS `display:none`, DOM 유지): 리본 `VOL. 01`(`.ribbon .vol`), `.mast-sub` 행
- STEP 01~06 `390×660`(인스타 인앱) 한 화면 압축: `STEP 01 / 06` + 진행바 + `01 어드레스` 한 줄(`.step-bar`) · 안내 필/확인 질문 박스 여백 축소 · 760px 이하에서 `터치해서 선택` 바를 사진 바로 아래로(`order`) · 사진·터치 배지·선택 바 모두 스크롤 없이 노출
- `CARD_BUILD_TAG = r261225` 불변 · `3:3` 동률 기준(1순위 03 백스윙 탑 높이 / 2순위 06 피니시 높이) 불변 · 금지어 0 · 출처 표기 추가 0
