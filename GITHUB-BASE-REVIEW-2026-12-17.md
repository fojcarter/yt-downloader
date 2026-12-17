# GitHub 기반 코드 검토 — 2026-12-24 성탄 포토부스

- 작성: 2026-12-17 (KST)
- 검토 대상: MIT 라이선스 필터로 다시 찾은 후보 6개
- 클론 위치: `downloads/repos/darly-photobooth`, `manekinekko-photobooth`, `open-photo-booth`, `photobooth-website`, `prismo-photo`, `tedy69-photobooth`
  (`photobooth`라는 이름이 겹치는 저장소가 둘이라 소유자 이름을 붙여 폴더를 나눴다)

---

## 0. 결론 (먼저 답)

**기반 코드 1개: `robert-schmidt/open-photo-booth` (MIT).**

1. 후보 중 **유일하게 빌드 없이 평범한 `<script>` 태그 18개로 도는 바닐라 JS**다. 단일 HTML 한 파일로 합치는 일이 "복사 + 연결" 수준이고, 아이패드 사파리에 그대로 올릴 수 있다.
2. `layout.js`(110줄, 순수 함수, 외부 의존 0)가 **1200×1800 격자 → 컷 크롭 → `@page{margin:0}` 인쇄 CSS**까지 계산해 준다. 이번에 크로미움에서 실제로 돌려 **우리 사양(46/542×723/24) 템플릿이 4칸으로 파싱되고 `printPage(4,6)`이 4in×6in(101,600×152,400µm) CSS를 내는 것**을 확인했다(§4).
3. `compose()`가 캔버스에 요소를 순서대로 그리고 **글자를 박스 폭에 맞춰 자동 축소**한다. 하단 띠 두 줄(행사명·날짜)에 그대로 쓸 수 있는 로직이다.
4. Electron 의존이 `preload.js`의 `booth.*` 20여 개 호출에 몰려 있어 **뜯어낼 경계가 명확**하다. `layout.js`·`fx.js`·`enhance.js`·`events.js`·`local-share.js`는 `booth.` 참조가 0이다.
5. MIT + `THIRD_PARTY_NOTICES.md`로 라이선스가 깨끗하고, **얼굴 바꾸기(PolyForm 비상업)와 MediaPipe는 버리면 의무가 통째로 사라진다**(§6).

단, 잃지 말아야 할 판정: **이 저장소를 "앱 전체의 뼈대"로 삼는 것은 12/24에 못 맞춘다.** 가져올 것은 4,600줄 중 300~350줄(기하·크롭·합성·인쇄 CSS·카운트다운)이고, 우리 흐름(6컷→15초 안에 4컷 선택)은 **6개 후보 중 어디에도 없다**(§5). 즉 "기반"은 교체가 아니라 **이식**이다.

---

## 1. 라이선스 실사 (실제 LICENSE 파일 확인)

| 저장소 | LICENSE 파일 | 저작권 표기 | 판정 |
|---|---|---|---|
| darly/photobooth | `LICENSE` = MIT | **Copyright (c) 2015 Minko Gechev** (상위 템플릿 `mgechev/angular-seed`) | ⚠️ **탈락** — 파일은 MIT지만 저작권자가 앱 작성자가 아니라 상위 스캐폴드이고, 사진부스 앱 코드에 대한 별도 표기가 없다. `package.json`도 `"name": "angular-seed"` |
| manekinekko/photobooth | `LICENSE.md` = MIT | Copyright (c) 2021 Wassim Chegham | ✅ 통과 |
| LanishaThomas/photobooth-website | `LICENSE` = MIT | Copyright (c) 2026 Lanisha Thomas (2026-02-17 커밋으로 추가) | ✅ 통과 |
| yunkhngn/prismo-photo | `LICENSE` = MIT | Copyright (c) 2025 Khoa Nguyen | ✅ 통과 |
| tedy69/photobooth | `LICENSE` = MIT | Copyright (c) 2025 Tedy Fazrin | ✅ 통과 (앞서 "라이선스 미표기"로 본 것은 오판 — LICENSE 파일이 있다) |
| robert-schmidt/open-photo-booth | `LICENSE` = MIT | Copyright (c) 2026 Open Photo Booth contributors | ✅ 통과, 단 **구성요소별 라이선스 주의**(§6) |

→ 라이선스만으로는 5개가 남고, **darly 1개가 빠진다.**

---

## 2. 후보 비교표

| 항목 | darly/photobooth | manekinekko/photobooth | open-photo-booth | photobooth-website | prismo-photo | tedy69/photobooth |
|---|---|---|---|---|---|---|
| 기술 | Angular 2.4 + SystemJS + gulp, `webcamjs` | Angular 12 + Teams SDK + tfjs | **바닐라 JS(ES2017)**, Electron 셸 | React 19 + Vite + html2canvas + react-router | Next.js 16 + React + Fabric 6 + Zustand | Next.js 16(standalone) + React + Fabric 7 + jspdf |
| 빌드 필요 | **필요**(gulp 3, TS 2.0 — 현대 Node에서 사실상 불가) | 필요(Angular CLI 12) | **불필요** | 필요(Vite) | 필요(Next) | 필요(Next + Node ≥22) |
| 서버 필요 | 없음(정적) | 없음(정적) | 데스크톱 앱(Electron 메인 = 로컬 서버). 브라우저 단독 실행은 IPC 없어 불가 | 없음(정적) | 없음(정적 export 가능). 단 듀오 모드는 PeerJS 시그널링 필요 | **있음** — `output:"standalone"`, `node .next/standalone/server.js` |
| 카메라 접근 | webcamjs(getUserMedia 폴백) | getUserMedia 1280×720 | **getUserMedia ideal 3840×2160**, 실패시 기본 카메라 폴백 | getUserMedia | getUserMedia 1280×720, facingMode:user | getUserMedia(스튜디오 카메라 컴포넌트) |
| 4×6·2×2 / 스트립 | 3컷 세로 스트립 | 없음(폴라로이드 1장) | **`grid` 템플릿 = 1200×1800 4칸**, `classic-strip` = 600×1800 4칸 | 3컷 세로 스트립 | **`2x2-grid` = 1200×1800**, `1x4` 스트립 | 한국식 네컷·스트립·콜라주 22종+ |
| 프레임 자산 구조 | 없음 | 없음 | `templates/<id>/template.xml` + 같은 폴더 자산(`ImagePath`), 화면에서 레이아웃 편집기로 생성 | 테마 배경 JPG 5 + 스티커 PNG 51 | `lib/frames.js` + 사용자 업로드 프레임 | `lib/frames.ts` + `public` 에셋 + SVG sanitize |
| 인쇄 | `window.print()` (치수 미지정) | `@media print` + `@page size:100mm 148mm landscape` | **`Layout.printPage(w,h)`가 `@page{margin:0}` + 4in×6in CSS 생성**, Electron 인쇄 | 없음(다운로드만) | 없음(다운로드만) | **인쇄 전용 PDF(jspdf) + 4x6/5x7 페이지 배치·PPI 계산** |
| 필터 | Caman 프리셋 다수 | **WebGL 셰이더 25+** | 6종 CSS 필터 + WebGL(glam/LUT) | 없음 | 있음(선택 UI), 캔버스 합성에는 미적용 | 다수(`engine/filters`) |
| 웹 공유(Web Share) | 없음 | 없음(Teams 공유) | 없음(QR·LAN 링크) | 없음 | 없음 | **있음(`navigator.share`, 클립보드, ZIP, GIF)** |
| 마지막 커밋 | 2017-04-25 | 2022-01-28 | **2026-12-11** | 2026-02-17 | 2026-07-04 | 2026-12-04 |
| 코드 규모 | src/client 1,857줄 / ts 27 | ts 73개 · 약 5,070줄 | **JS 19개 · 4,636줄**(index.html 556 포함) | jsx 8 + css 5 · 1,652줄 | jsx 37 · 4,597줄 | ts/tsx 151개 · **28,277줄** |

---

## 3. "단일 HTML 한 파일로 뜯어낼 수 있는가" (가장 중요한 기준)

| 저장소 | 판정 | 근거 |
|---|---|---|
| **open-photo-booth** | ✅ **가능** | `index.html`이 `<script src>` 18개로 앱을 조립한다(537–554행). 번들러·모듈 없음. 빼야 할 건 `booth.*`(설정·템플릿·저장·인쇄 IPC)뿐이고, 그 자리는 상수 객체 + `localStorage` + `navigator.share` + `window.print()`로 대체된다. 얼굴·필터 모듈(MediaPipe, WebGL)을 버리면 파일이 5개로 줄어든다 |
| photobooth-website | ⚠️ 반쪽 | Vite라 빌드는 되지만 **소스가 깨져 있다**: `Booth.jsx`가 import 없는 `<StickerTray />`를 렌더하고(39행), 필수 prop `stickers` 없이 `CameraStrip`을 부르며(38행 — 내부에서 `stickers.map` 호출), `CameraStrip`을 두 번 렌더한다(34·37행). 화면이 런타임에 죽는다. base도 `/photobooth-website/` 하드코딩 |
| prismo-photo | ❌ | Next.js. `next/headers`·route.ts는 없어 정적 export는 가능하지만 산출물이 **여러 청크 파일**이라 한 파일이 안 된다. 2×2 좌표(525×700)는 매력적이나 필터가 "MVP라 건너뛴" 주석 상태 |
| tedy69/photobooth | ❌ | 28,000줄 + Next standalone(Node 서버 필수). 기능은 최고 수준이지만 "서버 없는 단일 HTML" 요구와 정면 충돌. 7일 안에 뜯어낼 양이 아니다 |
| manekinekko | ❌ | Angular 12 번들 + Teams SDK. 필터 실험 앱 성격이고 4×6 레이아웃이 없다 |
| darly | ❌ | Angular 2.4 + SystemJS. gulp 3·TS 2.0은 현대 Node에서 빌드가 사실상 불가(라이선스 문제와 별개로도) |

---

## 4. open-photo-booth 실행 검증 (이번에 실제로 돌린 것)

`layout.js`를 raw.githubusercontent에서 받아 **크로미움(Chrome)에서 실행**하고, 우리 사양의 `template.xml`을 넣어 확인했다.

- 우리 템플릿 파싱 결과: `1200×1800`, `dpi 300`, **`shots 4`**, 요소 6개(사진 4 + 텍스트 2)
- `Layout.cover(1920, 1440, 542, 723)` → 크롭 `1079.5×1440`, 종횡비 **0.7497 = 542/723** (컷 비율과 정확히 일치)
- `Layout.printPage(4, 6)` →
  - css: `@page{margin:0}html,body{margin:0;height:100%;overflow:hidden}img{width:4in;height:6in;transform-origin:0 0;transform:translateX(6in) rotate(90deg);object-fit:contain;display:block}`
  - pageSize(µm): **101,600 × 152,400** (= 4in × 6in)

주의해서 볼 점 하나: `printPage(4,6)`은 4×6을 **가로 용지(6in 폭)** 로 잡고 그림을 90° 돌려 넣는 정책이다(다이서브 프린터 대응, 주석에 issue #2로 명시). 우리 요구는 `@page size:4in 6in; margin:0`이므로 **이 함수는 참고만 하고 인쇄 CSS는 우리 것을 유지**하는 게 맞다. `cover()`·`contain()`·`fillText()`는 그대로 쓸 수 있다.

---

## 5. 이미 해결되는 것 / 버릴 것 / 고칠 것

### 5-1. open-photo-booth가 이미 해결해 주는 것

| 우리 요구 | 저장소가 주는 것 | 그대로 쓸 수 있나 |
|---|---|---|
| 2×2 4×6(1200×1800) 합성 | `templates/grid/template.xml`(1200×1800, 4칸 550×700) + `compose()` | 좌표만 우리 값(46/542×723/24)으로 바꾸면 됨 |
| 컷 3:4 크롭 | `Layout.cover()` — 초점(얼굴) 기준 크롭 | 그대로 |
| 촬영 카운트다운·플래시·연속 촬영 | `shoot()`(카운트다운 1초 단위), `startSession()`(컷 수만큼 반복, 컷 사이 간격), `grab()`(거울 반전) | 그대로, 컷 수·간격만 설정값으로 |
| 흰 바탕·검정 글자 하단 띠 | `compose()`의 Text 요소 — 박스 폭에 맞춰 폰트 자동 축소, `{event}`·`{date}` 치환 | 그대로(우리는 치환 없이 고정 문자열) |
| 인쇄 CSS | `Layout.printPage()` | **부분** — 회전 정책이 달라 우리 CSS 유지 |
| 카메라 화질 | getUserMedia ideal **3840×2160** + 폴백 | 그대로 (우리 v0은 1920×1440) |
| 필터(1.1 범위) | 6종 CSS 필터 + WebGL LUT | 나중에 |

### 5-2. 버릴 것 (가져오지 않음)

- **Electron 전체**: `main.js`, `preload.js`, `camera-helper/`(Sony·Nikon·libgphoto2 SDK), `package.json`의 `build`/`electron-builder`
- **얼굴 바꾸기**: `swap.js`, `vendor/faceswap/` — **PolyForm Noncommercial(비상업)**, 모델은 InsightFace 별도 허가. 행사가 무료여도 우리 저장소에 넣을 이유가 없다
- **MediaPipe**(`ai.js`, `models/face_landmarker.task` 3.8MB, `selfie_segmenter.tflite` 244KB) — Apache-2.0이지만 4MB 자산과 초기화 비용. 얼굴 크롭·눈 감김 방지는 v1.1
- **QR·LAN 공유**(`local-share.js`, `qrcode-generator`), **레이아웃 편집기**(`editor.js`), **다국어**(`i18n.js`), **게스트 정보·설문**(`guests.js`), **이벤트/세션 로그**(`events*.js`), **자동 업데이트**(`update*.js`)
- **템플릿 XML 파서 중 `parse()`** — `DOMParser` 기반이라 쓰려면 XML 문자열을 넣어야 한다. 우리는 템플릿이 하나뿐이므로 `fromNodes()`에 상수 배열을 넘기거나, `Layout.element()`로 직접 만드는 편이 가볍다

### 5-3. 고칠 것 (이식할 때 반드시)

1. `layout.js`에서 `QRCode` 타입·`{event}`/`{date}` 치환·`contain()`/`rotate` 처리 제거 → 4칸 + 텍스트 2줄만 남긴다
2. `printPage()` 대신 우리 인쇄 CSS(`@page{size:4in 6in;margin:0}`) 유지, 인쇄용 이미지는 **JPEG 대신 PNG**로 뽑아 글자 계단현상 방지(우리 v0은 JPEG 0.95)
3. `compose()`의 `ctx.filter`(CSS filter 문자열) 미지원 대비 — 아이패드 사파리는 되지만 실패 시 원본 유지하도록 `try`
4. 텍스트 폰트: `Georgia` 기본값 → `-apple-system, "Apple SD Gothic Neo"`로 교체(한글 자동 축소 계산이 폰트 메트릭에 의존)
5. `cover()`의 초점 기본값(0.5, 0.5)은 **아이 키 기준으로는 위쪽**이 맞다. 우리는 초점 y를 0.42 근처로 고정(지금 v0과 같은 값)
6. 설정·저장 경로: `booth.getSettings/savePhoto/listTemplates` → 상수 + `localStorage` + `navigator.share`

### 5-4. 우리 v0(`photobooth/index.html`, 432줄)와 대조 — 저장소를 기반으로 삼는 실익

v0은 이미 요구의 대부분을 갖고 있다: 6컷(3초/2초)·플래시·점 진행표시, 3×2 선택 그리드 + 15초 자동 채움, 정확한 기하(46/24/542×723/238), 단색 텍스트, Web Share + 다운로드 폴백, `@page size:4in 6in`.

그래서 **저장소에서 얻는 것은 "앱"이 아니라 "정확도"** 다. 대조에서 드러난 v0의 실제 구멍(고칠 것, 근거 행):

| v0의 문제 | 근거 | 저장소에서 얻을 해법 |
|---|---|---|
| 날짜가 `new Date()` — **행사일이 아니라 사용일이 찍힌다** | `compose()` 안 `var d = new Date()` | 고정 문자열 `'2026.12.24'` (저장소 템플릿의 `{date}` 대신 상수) |
| 카운트다운이 "3초"인데 실제 **2.3초** | `countdownFrom(3)` = 3 × (620ms+150ms) | `shoot()`처럼 컷당 정확히 1000ms |
| 카메라가 1920×1440 ideal, 크롭 초점 y=0.42 **고정** | `openCamera()`, `grab()`의 `sy = (vh-sh)*0.42` | `Camera.open`(3840×2160) + `cover()` |
| 스트림이 죽어도(화면 잠금·앱 전환) **복구 로직 없음** | `openCamera()`만 있고 `track.onended` 처리 없음 | 참고: `Camera`의 재시작 경로(그대로는 Electron 의존) — 우리가 직접 짧게 추가 |
| 결과 화면에서 **처음으로 돌아가는 버튼이 없다**(다음 사람이 못 들어옴) | `#scr-done` 버튼은 다시찍기/저장/인쇄뿐 | 저장 후 자동으로 시작 화면 복귀(저장소의 idle 복귀 패턴) |
| JPEG로 저장 → 글자 테두리 번짐 | `toBlob(..., 'image/jpeg', 0.94)` | PNG |

---

## 6. 라이선스 의무 (MIT) — 우리 저장소에 올릴 때

**의무는 하나다**: "위 저작권 고지와 이 허가 고지를 소프트웨어의 모든 복제물 또는 상당 부분에 포함할 것". 코드 일부(수백 줄)를 이식하면 "상당 부분"에 해당할 수 있으므로 다음을 함께 둔다.

1. `LICENSE-OPEN-PHOTO-BOOTH` — 원본 `LICENSE` 전문 그대로(파일명을 바꿔 우리 LICENSE와 구분)
2. `NOTICE.md`(또는 `THIRD_PARTY_NOTICES.md`) — 한 줄:
   `Portions of index.html are derived from Open Photo Booth (https://github.com/robert-schmidt/open-photo-booth), Copyright (c) 2026 Open Photo Booth contributors, licensed under the MIT License.`
3. `index.html` 상단 주석 — 위와 같은 3줄(파일이 단독으로 돌아다녀도 고지가 따라가게)
4. 원본 커밋 해시를 적어 두면 나중에 diff 추적이 쉽다: `c6cfda6b352af58506bf95ba3661605c26b9fe05` (2026-12-11, v0.5.2)

**포함하지 않으면 고지 의무가 없는 것**(우리가 버리는 것): 얼굴 바꾸기(`browser-inswapper`, PolyForm Noncommercial 1.0.0 — 상업 사용 불가), InsightFace 모델, MediaPipe(Apache-2.0), Sony/Nikon SDK, libgphoto2(LGPL). 버린다는 사실을 NOTICE에 한 줄로 적어 두면 나중에 "왜 없나"를 묻지 않는다.

**다른 후보에서 아이디어만 참고**(tedy69의 인쇄 PPI 계산, prismo의 2×2 좌표 감각)한 경우 코드를 복사하지 않았다면 의무는 없다. 복사하면 각 저장소의 MIT 고지를 같은 방식으로 추가해야 한다.

---

## 7. 미확인·리스크 (행사 전 반드시 실기기 확인)

1. **아이패드에서 `file://`로 연 페이지의 카메라** — WebKit 버그 트래커에 "getUserMedia is also not available with the file:/// protocol"(2017), WKWebView 관련 2025년 답변도 file:// 불가다. 사파리 자체 동작은 확인하지 못했다. **HTTPS 정적 호스팅(깃허브 페이지 등)이 확실한 경로**이고, 이건 서버·QR·클라우드 저장을 쓰지 않는다는 요구와 충돌하지 않는다(페이지 배포 방식일 뿐). → 배포 방식 결정 필요
2. **iOS 사파리 인쇄가 `@page size:4in 6in`을 지키는지** — iOS 인쇄 시트가 페이지 크기를 무시하는 사례가 있다. 인쇄 1회 실측 필요
3. **C3070의 4mm 여백** — 세이프 46px을 지켜도 프린터가 밀어내는 양은 실인화로만 확인된다(스펙 §5의 인화 테스트 3장과 같은 작업)
4. **7일 안에 "저장소 기반으로 다시 짓기"는 불가** — 근거: 후보 중 우리 흐름(6→4, 15초)을 가진 것이 없고, 가장 가까운 open-photo-booth도 Electron 셸·설정 IPC·템플릿 로더를 걷어내는 작업이 선행돼야 한다

---

## 8. 다음 단계 (권고)

1. **결정**: 기반 = open-photo-booth 이식(권고) / 아니면 v0 자체 개선. 어느 쪽이든 §5-4의 6개 구멍은 고쳐야 한다
2. 이식한다면 순서: `layout.js`(cover·element·fromNodes만) → `compose()` → `shoot()`/`grab()` → 단일 HTML 조립 → 아이패드 실기기 카메라·인쇄 테스트
3. 배포 방식(HTTPS 정적 호스팅 vs 파일) 확정 — 1번 리스크 때문에 실기기에서 file://를 먼저 5분 테스트해 보는 것이 가장 싸다
4. 인화 테스트 3장(C3070, 4×6) → 밝기·여백 실측 후 고정 보정값 확정
