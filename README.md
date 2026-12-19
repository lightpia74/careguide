# 시술안내킷 (CareGuideKit) v1.0 — 35호

피부과·에스테틱·헤어·네일·속눈썹·필라테스·PT·동물병원에서 고객마다 손으로 치던 **시술 후 주의사항(세안·음주·사우나 금지 등), 다음 방문 권장일, 홈케어 팁, 긴급 연락처**를 고객 이름과 시술만 고르면 **카톡·문자용 안내문 2종**과 **1쪽 A4 시술 안내지**로 뽑아 주는 단일 HTML 웹앱 (설치 0 · 서버 전송 0 · 외부 CDN/폰트 0 · localStorage 저장).

| 항목 | 값 |
|---|---|
| 원본 | `src/parts/{style.css, body.html, app.js}` + `src/assemble.py` → `src/index.html` (엘루 WebP 로고 data URI 주입, DEMO/PRO 섹션은 `<!--DEMO-ONLY-->` / `<!--PRO-ONLY-->` HTML 마커와 `//<DEMO-ONLY>` JS 마커, `{{DEMO}}` 토큰) |
| 빌드 | `python3 src/assemble.py && python3 build.py` → `dist/pro/index.html`(정식판 94,278B) · `dist/demo/index.html`(체험판 108,046B) / `--check` 정적 검사 (형제 링크 34) |
| 판매용 zip | `python3 tools/make_guide_pdf.py && python3 package.py` → `dist/판매용/CareGuideKit_v1.0.zip` (154,480B: index.html == dist/pro + 사용안내.txt + 사용안내.pdf) |
| QA | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/qa.py` → **134/134** · `tests/qa_report.json` |
| 실서버 | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/live_check.py` → https://lightpia74.github.io/careguide/ |
| 원고 | `listing/kmong.md` · `listing/markets.md` |
| 판매 패키지 | `docs/kmong_pack_20261219_careguide/` (이미지·업로드용 ASCII 사본·설명 원문·캡처 스크립트) |
| 스크린샷 | `screens/` · `tools/make_screens.py` |
| 브랜드 로고 | 민트 엘루(Elloo) 최종 로고 **시안 4 선명 글로시 3D 이모지**(#180767, `../assets/elloo_icon_b64.txt` 160×160 WebP data URI)을 **파비콘**(`rel=icon type=image/webp`)과 상단 흰색 라운드 배지(`border-radius:10px; background:#fff; padding:2px;` 안 `<img id="ellooImg">` 36×36, `aspect-ratio:1/1; object-fit:contain;`)에 인라인 data URI로 넣음 — 2D 인라인 SVG 아님, 외부 요청 0. `src/assemble.py`가 조립할 때마다 파일을 다시 읽는다 |

## 기능
1. **샵 정보** — 샵 이름 · 대표·담당자 · 연락처 · 주소 · 운영시간 · 예약 안내 문구(입력 즉시 localStorage 저장 · 안내문·A4 안내지 머리말 반영) · 안내지 로고 선택(**민트 엘루 캐릭터** 내장 WebP / **샵 이름 이니셜**).
2. **시술 템플릿 라이브러리** — 업종별 프리셋 **15종**: 피부·에스테틱(레이저 토닝 · 여드름 압출·진정 관리 · 물광·필러 시술) · 헤어·염색(탈색·컬러 염색 · 펌·매직 시술 · 두피 클리닉·스케일링) · 네일·속눈썹(젤네일·아트 · 젤 제거·손톱 영양 · 속눈썹 연장 · 속눈썹 펌·리프트) · 필라테스·PT(필라테스 첫 수업·근육통 · PT 근력·체형 교정 · PT 식단·체중 관리) · 반려동물 미용·접종(반려동물 미용 (컷·목욕) · 반려동물 예방접종·구충). 업종 필터 · [이 시술로 안내 만들기] · [＋ 새 템플릿](업종·시술명·권장 주기 1~365일·주의사항·홈케어 팁 한 줄씩·기본 금기사항) · [편집] · [삭제](2회 확인) · [프리셋 추가](중복 안내) · 같은 업종·같은 이름 중복 차단 · 주기 1~365 보정.
3. **고객 맞춤 시술 안내문 생성** — 고객명 · 시술일 · 담당자 · 시술 선택 · **다음 방문 권장일 자동 계산**(시술일 + 템플릿 주기, **D+7 · D+14 · D+28 · D+60** 빠른 선택, 직접 날짜 선택, `D+28 · 2027년 1월 16일 (토)` 힌트) · **금기사항 체크 19종**(세안·음주·사우나·운동·메이크업·자외선·연고·금연·문지르기·처방약·스트레칭·단백질·수면·체크인·목욕·산책·피부 관찰·사료·병원) · 맞춤 메모 → **카톡용(이모지) · 문자용(깔끔) 2종 문구** 실시간 생성 · **[📋 카톡용 복사] · [📋 문자용 복사] 원클릭 복사**(navigator.clipboard + 폴백) · 글자 수 표시 · [발송 이력에 저장](고객명 필수 · 발송 방법 카톡/문자/A4 인쇄).
4. **A4 고객용 시술 안내지** — 화면 미리보기(`#sheetPreview`)와 인쇄(`#printArea`, `@media print` A4 세로 · 여백 11mm×12mm)에 같은 안내지. ① 샵 머리말(로고·이름·연락처·주소·운영시간·출력일) ② 고객명·시술일·시술명·업종·담당·다음 방문 ③ 체크리스트형 시술 후 주의사항 ④ 꼭 지켜 주세요(금기사항) ⑤ 홈케어 팁 ⑥ 맞춤 메모 ⑦ 재방문 예약 안내란(권장 방문일·예약 문구·연락처·담당) ⑧ 꼬리말. 항목이 많은 최대 분량(금기 19개 전부 + 긴 메모)도 **1쪽 A4**. [🖨 A4 안내지 인쇄 / PDF 저장] → 인쇄 대화상자 'PDF로 저장'.
5. **고객 발송 이력 원장** — 저장일시 · 고객명 · 시술일 · 시술명 · 담당 · 다음 방문(D+n) · 발송 방법(카톡/문자/A4 인쇄). 최근 순 정렬 · 고객명·시술명·메모·담당·업종 1초 검색 · 발송 방법 필터 · [불러오기](입력칸·시술·금기·다음 방문·메모 복원) · [삭제](2회 확인) · 결과 없음 안내.
6. **CSV · JSON · 초기화** — CSV `시술안내_발송이력.csv`(12열: 번호·저장일시·고객명·시술일·시술명·업종·담당자·다음방문일·권장주기·발송방법·금기사항·맞춤메모) **UTF-8 BOM + CRLF + 수식 주입 방어**(`= + - @ \t \r` 로 시작하는 글자 셀 앞 `'`). JSON 백업 `시술안내_백업.json`(`app:'careguide'`, version 1, settings·templates·history) · 복원(정규화 — 업종 기본값 · 이름 trim · 한 줄 나눔 · 금기 정규화 · days 1~365 · days 재계산 · 채널 기본 카톡 · 빈 이름 제외 · 오류 JSON/타 앱/버전/빈 백업 거부) · [전체 초기화] **2회 확인**(4초 창) · [예시 데이터 불러오기](데이터가 있을 때는 2회 확인) · 새로고침 후 유지.
7. **체험판 vs 정식판** — 체험판: **템플릿 3개 · 발송 이력 5건 제한**(저장 차단 + localStorage 초과 주입 시 로드 절단) · 인쇄·미리보기 **워터마크 "체험판 — 시술안내킷 정식판 아님"**(`pwm`) · **CSV/JSON 잠금**(`data-lock="csv"`·`"json"` · 잠금 카드 2 · 토스트, 다운로드 0, `restoreText`/`#restoreInput`도 차단) · 대기자 폼(`entry.1834814202`, #notify) · 형제 무료 도구 **34개** · 배너. 정식판: 무제한 · 워터마크 0 · CSV·JSON · **외부 링크 0**(`http` 문자열 0) · 잠금/체험 문구 0.
8. **개인정보** — localStorage 키 `careguide_v1_templates` · `careguide_v1_history` · `careguide_v1_settings` 3개만. 서버 전송 0, fetch/XHR/sendBeacon 0, 외부 CDN·폰트 0.

## 예시 값
- 샵 정보: 미소 피부관리실 · 김지연 · 02-555-0182 · 서울 강남구 테헤란로 123 4층 · 평일 10:00–20:00 · 토 10:00–17:00 · 카카오채널 @미소피부관리실 또는 전화 예약 · 로고 민트 엘루.
- pro: 템플릿 **15개** · 발송 이력 **10건**(h1 김서연 12-15 레이저 토닝 → 2027-01-12 D+28 · h2 박준호 12-16 탈색·컬러 염색 → 2027-01-13 · h3 최유진 12-16 젤네일·아트 → 2027-01-13 · h4 정민아 12-17 레이저 토닝 → 2027-01-14 · h5 박서준 12-18 탈색·컬러 염색 → 2027-01-15 · h6 정민아 12-17 속눈썹 연장 → 2027-01-07 D+21 · h7 오세훈 12-17 PT 근력·체형 교정 → 2026-12-24 D+7 · h8 콩이 (보호자 윤아름) 12-18 반려동물 미용 → 2027-01-15 · h9 이도현 12-18 물광·필러 시술 → 2027-01-01 D+14 · h10 한지우 12-19 펌·매직 시술 → 2027-02-17 D+60).
- demo: 템플릿 **3개**(skin-toning · hair-bleach · nail-gel) · 발송 이력 **5건**(h1~h5).
- 기준 문구 예시: 김서연 · 2026-12-19 레이저 토닝 · D+28(2027-01-16) · 금기 9 · 맞춤 메모 1 → 카톡용 727자(문자용 693자). A4 안내지 1쪽(595×842pt).

## 검증
- `build.py --check` OK (금지어 0 · 미치환 토큰 0 · 외부 리소스 0 · 네트워크 호출 코드 0 · pro 체험 문구/외부 URL 0 · demo 제한 표시·data-lock·대기자 폼·형제 34 · 엘루 WebP 파비콘+배지 2곳 · 2D SVG 0 · aspect-ratio:1/1·object-fit:contain)
- `tests/qa.py` **134/134** — 정적 14 + 정식판·체험판 브라우저: 시드 15/10·3/5를 Python 독립 재선언과 전수 대조, 업종 필터, 템플릿 적용·D+7/14/28/60·자동 재계산·수동 변경, 카톡용·문자용 문구를 Python 독립 구현과 전문 일치, 금기 토글, 원클릭 복사, 발송 이력 저장·검증·검색·필터·불러오기·2회 확인 삭제, 템플릿 CRUD·중복/빈 이름 차단·기간 보정·프리셋 추가, A4 PDF 1쪽·A4·모든 항목·최대 분량 1쪽(fitz), CSV == Python 독립 구현·BOM·CRLF·수식 방어 3종·실다운로드, JSON 백업/복원/거부 4종/정규화, 전체 초기화 2회 확인·예시 복귀 2회 확인, 체험판 3/5 제한·로드 절단·워터마크 인쇄·CSV/JSON 잠금·형제 34·대기자 폼, 1440/390 가로 넘침 0, 콘솔 오류 0, 외부 요청 0.
- `tests/live_check.py` **23/23** — 실서버 HTTP 200 · SHA-256 일치 · 라이브 체험판(시드 3/5 · 배너 · 로고 · 문구 생성 · CSV 잠금 · 워터마크 PDF · 형제 34 · 1440/390 · 콘솔 0 · 외부 요청 0).

## 공개 (GitHub Pages)
- **https://lightpia74.github.io/careguide/** — 저장소 `lightpia74/careguide` (공개 · main /(root) Pages).
- `dist/demo/index.html` SHA-256 `f6a38f6fee79d5137056a5672d77e5b0b96a7e6771b92fc5253246304a4065f4` (108,046B) — 배포 후 실서버 SHA-256 일치 확인.
- 업로드 사본 `../publish_20261219o/careguide/` (index.html · README.md).

## 가격(등록 대기)
크몽 9,000원(싱글) · 크티 7,000원 · 코드마켓 10,000원 · 재능넷 9,000원 예정 — 원고 준비 완료, **미등록**. 유료 광고·결제 0원.

## 재현 메모
- `python3 src/assemble.py && python3 build.py && python3 tools/make_guide_pdf.py && python3 package.py`
- 엘루 로고: `src/assemble.py`가 `../assets/elloo_icon_b64.txt`(시안 4 선명 글로시 3D 이모지 WebP data URI)를 `{{ELLOO_FAVICON}}`·`{{ELLOO_SVG}}` 자리에 넣는다. 2D SVG를 다시 넣지 말 것(#180585 → #180643 → #180675 → #180767 최종). `aspect-ratio:1/1; object-fit:contain` 유지.
- pro/demo 분리: HTML `<!--DEMO-ONLY-->…<!--/DEMO-ONLY-->`·`<!--PRO-ONLY-->…<!--/PRO-ONLY-->`와 JS `//<DEMO-ONLY>…//</DEMO-ONLY>`를 `build.py`가 제거한다. 정식판에는 '체험·정식판·크몽·9,000원·data-lock=' 문자열이 남지 않아야 한다(build.py `--check`).
- 체험판 잠금 버튼은 `data-lock` 문서 클릭 핸들러가 가로채 토스트를 띄우고, `#csvBtn`·`#backupBtn`·`#restoreBtn` 핸들러는 `if(DEMO) return;`으로 이중 차단한다. `#restoreInput` change 핸들러도 DEMO면 토스트 후 반환.
- `applySample()`은 `seedSample()` 뒤 `renderTemplates()`를 반드시 호출한다(카운트·선택 갱신).
- 인쇄: `#printArea`는 화면에서 `display:none`, `@media print`에서 `body > *:not(#printArea){display:none}`. 워터마크 `.pwm`은 화면 `absolute`, 인쇄 `fixed`. `window.print`는 `beforeprint`에서도 `preparePrint()`.
- 글자 수(`#msgLen`)는 JS UTF-16 길이(이모지 2단위) — QA는 `js_len()`으로 대조.
- GitHub App 쓰기 403 → 브라우저 GitHub 세션 `/new`(Public+README) → `/upload/main` → Settings > Pages main /(root) → 약 50초 뒤 200. **browser_close 호출 금지**.
- Playwright `fill()`은 `input`만 발생 → date 입력은 `dispatch_event('change')`를 추가한다(`set_date`).
