# 전북대 한 끼 작업 인수인계

작성일: 2026-12-18 (한국 시간). 사용자가 요청한 파일명 `handiff.md`를 사용한다.

## 1. 프로젝트와 현재 기준

- 사용자: 최재완 / 202422572, 초급프로젝트 일반 분반 개인 과제.
- 프로젝트: 전북대학교 주변 메뉴 추천, 지도 탐색, 개인 식사 계획·최근 식사 기록 서비스.
- 저장소: https://github.com/FromLAtoNY-wodhksqq/BP_TP
- 배포 주소: **http://113.198.66.75:21218/**
- 원래 작업 경로: `/Users/jaewan/Documents/Codex/2026-12-13/x20/outputs/jbnu-campus`
- 현재 문서 수정 전 HEAD: `b6a9c710c4a0ef339a74b22c120fc1f82f4a2681`.
- 앱 기능 최종 반영 커밋: `74260437399a1576efd68203b673a812f649f7f7`.
- `b6a9c71`은 JCloud 주소를 README와 보고서에 반영한 문서 변경이다. 이 인수인계 문서는 그 다음 변경이며 정확한 최신 SHA는 `git rev-parse HEAD`로 확인한다.
- 안내문 마감은 2026-12-15 23:59 KST였다. LMS 제출 완료 여부, 실제 제출 SHA, 영상 링크는 이 대화에서 최종 확인되지 않았다. 이후 변경을 마감 전 제출 코드라고 설명하지 않는다.

## 2. 사용자의 요청과 확정된 방향

1. 딱딱한 글꼴을 바꾸고 식당 이름과 메뉴 이름의 크기 균형을 개선한다.
2. 큰 특성이 화면 밖으로 사라지지 않고 한눈에 보이게 한다.
3. 행성처럼 공전하는 구체 디자인을 요청했다가 철회했다. **최종 방향은 행성 구현 전의 원형 사진 선택 UI**다. 네모 카드로 다시 바꾸거나 공전하는 행성을 복원하지 않는다.
4. 움직임 멈춤 버튼은 제거한다. 시스템의 모션 감소 설정은 존중한다.
5. 큰 특성 세 가지와 각 세부 특성을 조합해 추천받는 시연 흐름을 만든다. 선택 개수 0~2개로 직접 다음 단계에 가는 동작도 기존 구현에 있다.
6. 선택한 후보 중 무작위로 한 곳을 고르고, 식당 클릭 시 현재 위치와의 거리를 확인한다.
7. 지도 팝업에서 네이버 지도로 이동한다. 가상 식당은 비슷한 실제 메뉴·업종 검색으로 연결한다. 실재하지 않는 식당의 공식 네이버 상세 페이지라고 속이지 않는다.
8. 로그인, 계획 CRUD, 먹었어요 완료 처리, 최근 식사 목록, 최근 먹은 메뉴 제외 추천을 구현한다.
9. 시연 계정 A·B를 준비하고 Firebase 연동·권한을 검증한다. 사용자는 시연 영상을 촬영했다고 말했다.
10. 지정한 GitHub 저장소를 사용하고 JCloud에서 외부 접속 가능하게 배포한다. 보고서·README·LMS 제출 정보를 정리한다.
11. 마지막 요청은 다른 컴퓨터에서 이어갈 수 있도록 요청·완료 작업·파일·실행법·남은 일·마지막 오류를 이 문서에 남기는 것이다.

## 3. 완료한 작업

### 화면·추천·지도

- React/Vite 기반 전체 화면, 신정문 야경에서 지도로 진입하는 흐름.
- Gowun Dodum 한글 폰트를 로컬 파일로 제공한다. 원형 음식 사진 10개를 화면 안에 배치한다.
- 큰 특성 → 세부 특성 → 추천 결과 단계, 예산·지역·제외 조건 및 일치순·가격순 정렬.
- 식당 100곳·메뉴 305개. 90곳은 가상 식당이며 가격·특성·좌표 등은 시연 데이터다.
- 초기 추천 8곳, 식당별 다른 메뉴 선택, 지도 표시 후보 선택, 선택 후보 무작위 선택.
- MapLibre / Esri World Imagery / OpenStreetMap, 식당 팝업, 직선거리 계산, 네이버 지도 검색 링크.
- 직선거리는 도보 거리나 소요 시간이 아니다. 위치 권한을 거절하면 거리 안내가 제한된다.

### 인증·개인 기록

- 실제 Firebase 프로젝트 `jbnu-hankki-2026`, 이메일·비밀번호 로그인과 회원가입.
- Firestore 기본 DB, `asia-northeast3`, 경로 `users/{uid}/mealPlans/{YYYY-MM-DD}_{lunch|dinner}`.
- 계획 등록·조회·수정·삭제, 동일 날짜·끼니 중복 방지, 실시간 구독.
- `completedAt`으로 식사 완료·취소 처리, 최근 7일 식사 기록과 동일 메뉴명 제외 추천.
- 미래 식사 완료, 완료한 계획의 직접 수정, 비로그인 및 타인 데이터 접근을 Rules에서 거절한다.
- 테스트 계정 A·B 생성 및 시연 식사 기록 준비. 비밀번호는 공개 저장소에 넣지 않았다.

### 검증·문서

- 도메인 자동 테스트 12개, Firestore 권한 통합 테스트, 빌드가 기존 작업에서 통과했다.
- 실제 Firebase에서도 CRUD, 재로그인 후 유지, 중복·비로그인·타인 접근 거절을 검증했다.
- 기능 커밋 `7426043`의 GitHub Actions 통과 기록: https://github.com/FromLAtoNY-wodhksqq/BP_TP/actions/runs/49567949697
- 최종 보고서 `docs/report.pdf` 5페이지. 서비스·구조·패턴 8종·코드 위치·검증·자료 활용을 설명한다.
- 2026-12-16 README·PDF에 직접 JCloud 주소와 외부 HTTP 확인 결과를 반영했다. PDF 4·5쪽 렌더링 확인 완료.
- 2026-12-18 인수인계 작성 시에도 JCloud 주소의 HTTP 200과 로컬 `dist/index.html` 일치를 다시 확인했다. 이번 확인에서 브라우저 전체 로그인 흐름이나 모든 테스트를 재실행한 것은 아니다.

## 4. 주요 파일과 변경 이력

최초 저장소 스냅샷은 `386d503`, 최근 식사 기능은 `47572ca`, 시연 로그인·지도·보고서 마무리는 `7426043`, 배포 주소 문서화는 `b6a9c71`이다.

| 파일 | 역할 / 변경 내용 |
| --- | --- |
| `src/main.jsx` | 인증 상태, 개인 기록 구독, 최근 메뉴 제외 조건과 화면 연결 |
| `src/DiningPanel.jsx` | 원형 특성 선택, 세부 조건, 추천 결과, 로그인 진입, 무작위 선택 |
| `src/criterionLayout.js` | 화면 안에서 원형 요소가 겹치지 않도록 하는 배치 |
| `src/diningFlow.js` | 선택·결과 단계 상태 전이 |
| `src/dining.js` | 추천 필터·정렬·동일 메뉴 제외 |
| `src/PlansPanel.jsx` | 로그인·가입, 계획 CRUD, 완료·취소, 최근 기록 |
| `src/mealPlan.js` | 계획 검증·ID·실행 명령 |
| `src/plansRepository.js` | Firestore CRUD·트랜잭션·실시간 구독·완료 처리 |
| `src/firebaseClient.js` | 실제 Firebase / 에뮬레이터 설정과 인증 어댑터 |
| `src/CampusMap.jsx` | 지도·팝업·현재 위치·거리·네이버 검색 |
| `src/CampusIntro.jsx`, `src/campus.js`, `src/mapStyle.js` | 도입 화면·캠퍼스 정보·지도 구성 |
| `src/styles.css`, `src/dining-panel.css` | 글꼴·크기·팝업·모달·원형 선택 디자인 |
| `src/menuCatalog.js`, `src/demoRestaurants.js` | 식당·메뉴 시연 데이터 |
| `public/`, `src/fonts/` | 사진·지도 형상·폰트와 라이선스 |
| `firestore.rules` | 소유권·필드·중복 슬롯·완료 상태 관련 권한 |
| `firebase.json`, `.env.example`, `vite.config.js` | Firebase 설정·예시·실제 배포 빌드 검증 |
| `tests/dining.test.js`, `tests/firestore.rules.test.js` | 도메인·Rules 검증 |
| `.github/workflows/ci.yml` | Node 24, Java 25, 테스트·Firestore 에뮬레이터·일반 빌드 |
| `README.md`, `docs/report.pdf` | 실행·배포·출처·보고서. 실제 접속 주소 반영 완료 |
| `handiff.md` | 이 인수인계 문서 |

## 5. 다른 컴퓨터에서 준비할 것

```sh
git clone https://github.com/FromLAtoNY-wodhksqq/BP_TP.git
cd BP_TP
git log -5 --oneline
npm ci
```

- Node.js 24 권장, 에뮬레이터용 Java 21 이상. CI는 Java 25를 사용한다.
- Git에는 `node_modules`, `dist`, `.env.*`가 없으며 `.env.example`만 들어 있다.
- 실제 Firebase 설정은 Firebase 콘솔에서 다시 받거나 아래 로컬 파일을 안전하게 별도 전송한다.
- SSH 개인 키와 계정 비밀번호를 공개 Git, PDF, 이 문서에 추가하지 않는다.

기존 컴퓨터에만 있는 파일:

| 위치 | 다른 컴퓨터로 이전할 내용 |
| --- | --- |
| 프로젝트의 `.env.jcloud.local` | 실제 Firebase 배포용 웹 설정. Git 제외 |
| 프로젝트의 `.env.development.local` | 개발 서버도 실제 Firebase에 연결하도록 만든 설정. Git 제외 |
| `/Users/jaewan/Downloads/cjw.pem` 또는 `/Users/jaewan/Desktop/cjw.pem` | 본인 JCloud SSH 키. 안전하게 전송 후 권한 600 |
| `/Users/jaewan/Documents/Codex/2026-12-13/x20/work/시연계정.txt` | A·B 비밀번호. 기존 파일의 localhost 주소 대신 현재 JCloud 주소 사용 |
| 같은 `work/`의 `jbnu-hankki-grader-accounts.json` | 비공개 시연 계정 정보 |
| 같은 `work/`의 `render_submission_report.py` | PDF 원본 생성 스크립트. 저장소에는 아직 없음 |
| 같은 `work/`의 `jbnu-hankki-web-config.json` | 기존 Firebase 웹 앱 설정 사본 |
| 사용자의 Desktop 영상 파일 | 최종 시연 영상. Git에 포함되지 않음 |

PDF 생성기는 기존 x20 디렉터리에서 `python3 work/render_submission_report.py`로 실행한다. ReportLab을 사용하며 출력 경로가 `outputs/jbnu-campus/docs/report.pdf`로 고정돼 있다. AppleGothic 시스템 폰트를 사용하므로 다른 OS에서는 출력 경로와 폰트 경로를 수정해야 한다. PDF 결과물은 저장소에서 바로 받을 수 있다.

## 6. 로컬 실행

### A. 로컬 에뮬레이터 사용

새 clone에서 환경 파일을 만들지 않았다면 `npm run dev`는 기본적으로 에뮬레이터를 사용한다. 기존 실제 Firebase 환경 파일을 가져왔다면 먼저 그 설정과 충돌하지 않도록 `.env.development.local`을 조정한다.

```dotenv
VITE_USE_FIREBASE_EMULATORS=true
```

터미널 1:

```sh
npm run emulators
```

터미널 2:

```sh
npm run dev -- --host 127.0.0.1 --port 5173
```

브라우저에서 http://127.0.0.1:5173/ 접속. Auth는 9099, Firestore는 8080. 실제 A·B 계정은 클라우드 계정이므로 로컬 에뮬레이터에서는 별도 회원가입이 필요하다. 기본 에뮬레이터 기록은 종료 시 유지되지 않는다.

### B. 실제 Firebase로 실행 / 배포 빌드

```sh
cp .env.example .env.jcloud.local
```

`.env.jcloud.local`의 API key, auth domain, project ID, app ID를 실제 웹 앱 값으로 채운다. `VITE_USE_FIREBASE_EMULATORS=false`, 프로젝트 ID는 `jbnu-hankki-2026`을 사용한다. 일반 `npm run dev`에도 같은 클라우드를 쓰려면 동일한 설정을 `.env.development.local`에 넣고 Vite를 재시작한다.

```sh
npm run build:jcloud
npm run preview -- --host 127.0.0.1 --port 4173
```

http://127.0.0.1:4173/ 접속. `npm run build:jcloud`는 실제 설정이 없거나 에뮬레이터 설정이면 의도적으로 실패한다. 일반 `npm run build`만 실행하면 실제 Firebase 환경 파일이 자동 적용되는 것은 아니므로 배포에는 `build:jcloud`를 사용한다.

### 테스트

```sh
npm test
npx --yes firebase-tools@15.40.0 emulators:exec --only firestore --project demo-jbnu-campus "npm run test:rules"
npm run build
```

이미 Firestore 에뮬레이터를 실행 중이면 두 번째 명령 대신 `FIRESTORE_EMULATOR_HOST=127.0.0.1:8080 npm run test:rules`를 사용한다. 동일 포트의 에뮬레이터를 중복 실행하지 않는다. 실제 설정으로 빌드하려면 별도로 `npm run build:jcloud`를 확인한다.

## 7. JCloud 구성과 재배포

- 인스턴스: `202422572_cjw`, 내부 IP `10.0.1.218`, Ubuntu 24.04.
- SSH: `ubuntu@s.jedutools.io`, 외부 포트 **11218**. `19032`는 강의 예시 포트이며 이 인스턴스의 SSH 포트가 아니다.
- HTTP: `http://113.198.66.75:21218/` → `10.0.1.218:80`. 배포 HTML 일치로 본인 서버임을 확인했다.
- 기존 강의의 `18xxx` 규칙으로 추정한 `18218`은 현재 본인 사이트에 연결되지 않았다. 현재 확인된 `21218`을 사용한다.
- Nginx는 시작 시 자동 실행. 사이트 설정 `/etc/nginx/sites-available/jbnu-hankki`, `sites-enabled`에 링크.
- 웹 루트 `/var/www/jbnu-hankki`는 `jbnu-hankki-release.*` 디렉터리를 가리키는 심볼릭 링크.
- SSH 터미널을 닫아도 서비스는 유지된다. JCloud 인스턴스는 켜두어야 한다.

접속 예시(키를 현재 컴퓨터의 해당 경로에 옮긴 후):

```sh
chmod 600 ~/Downloads/cjw.pem
ssh -i ~/Downloads/cjw.pem -p 11218 ubuntu@s.jedutools.io
```

재배포는 로컬 프로젝트 디렉터리에서 실행한다. 이 명령은 새 릴리스 디렉터리를 만들고 웹 루트 링크를 교체한다. 먼저 변경 코드와 설정을 검증한다.

```sh
npm run build:jcloud
tar -C dist -czf - . | ssh -i ~/Downloads/cjw.pem -p 11218 ubuntu@s.jedutools.io 'set -eu; dest="$(sudo -n mktemp -d /var/www/jbnu-hankki-release.XXXXXXXX)"; sudo -n tar --no-same-owner -xzf - -C "$dest"; sudo -n chmod 755 "$dest"; sudo -n ln -sfnT "$dest" /var/www/jbnu-hankki; curl -fsS http://127.0.0.1/ >/dev/null'
curl -fI http://113.198.66.75:21218/
```

macOS tar가 Apple 확장 속성 경고를 내면 `COPYFILE_DISABLE=1 tar --no-xattrs -C dist -czf - .`를 사용한다. macOS 전용 옵션을 Linux tar에 그대로 붙이지 않는다.

Firebase 규칙 변경 시에는 별도 로그인이 필요하다. 실제 데이터에 영향을 주는 규칙 변경은 테스트 후 배포한다.

```sh
npx --yes firebase-tools@15.40.0 login
npx --yes firebase-tools@15.40.0 deploy --only auth,firestore:rules --project jbnu-hankki-2026
```

## 8. 마지막 오류와 해결 상태

| 증상 | 원인 / 처리 |
| --- | --- |
| `Permission denied (publickey)`, `Permissions 0644 ... too open` | Desktop의 `cjw.pem` 권한이 넓어 SSH가 키를 무시했다. `chmod 600` 후 올바른 키 경로로 접속한다. 기존 자동 배포는 권한 600인 별도 키 사본을 사용했다. |
| `node -v`에서 `libsimdjson.33.dylib` 누락 | 기존 Mac의 Homebrew Node 26 런타임 문제. 설치돼 있던 Node 24를 `export PATH="/opt/homebrew/opt/node@24/bin:$PATH"`로 우선 사용했다. 다른 컴퓨터에서는 정상적인 Node 24를 설치한다. |
| 로그인 시 인증 서버 연결 불가 | 개발 서버가 실제로 켜져 있지 않은 Auth 에뮬레이터 9099를 사용했다. 기존 Mac의 `.env.development.local`에 실제 Firebase 설정을 넣어 해결했다. 다른 컴퓨터에서 에뮬레이터 사용 시 Auth·Firestore 둘 다 실행한다. |
| 유동 IP 생성 `PolicyNotAuthorized`, `create_floatingip is disallowed by policy` | 할당량 부족으로 확인된 것이 아니라 프로젝트 정책에 의한 거절이다. 기존 HTTP 포워딩 `21218`을 발견해 유동 IP 없이 외부 접속을 해결했다. |
| 임시 Cloudflare 주소 DNS 조회 실패 | 생성 직후 발생했으며 이후 응답을 확인했다. 현재 제출 주소는 해당 임시 주소가 아닌 직접 JCloud 주소다. |
| 직접 HTTP에서 현재 위치 거리 표시 제한 | 미해결 제한. 브라우저 Geolocation은 일반 외부 HTTP에서 보통 허용되지 않는다. 로그인·추천·계획과 별개로 현재 위치 기능에는 HTTPS 구성이 필요하다. |

이 문서 작성 시 직접 JCloud 주소는 HTTP 200이며 배포 HTML도 일치했다. 현재 확인된 서버 접속 장애는 없다. 전체 브라우저 기능이 지금도 모두 정상이라는 뜻은 아니며 필요한 시연 흐름을 재확인한다.

## 9. 남은 일 / 다음 컴퓨터의 우선순위

1. 저장소 clone 후 필요한 환경 설정·SSH 키·시연 계정을 안전하게 별도 이전한다.
2. JCloud 직접 주소에서 로그인 → 추천 → 계획 저장·수정·완료 → 새로고침 → 로그아웃 및 B 계정 분리를 브라우저로 확인한다. 이전 작업에서는 CUA 브라우저 자동화가 사용 불가여서 마지막 외부 검증은 HTTP 수준이었다.
3. LMS 작성란의 주소가 `http://113.198.66.75:21218/`인지, 최신 PDF를 첨부했는지 사용자와 확인한다. 시연 영상은 촬영됐으나 업로드 링크·열람 권한·실제 제출 완료 여부는 확인되지 않았다.
4. 필요하면 고정 도메인과 유효한 인증서를 포함한 HTTPS를 구성해 현재 위치 기능을 복구한다. 미리 설정된 HTTPS 포트가 있다고 추측만으로 완료 처리하지 않는다.
5. 과거 임시 연결용 `jbnu-hankki-tunnel.service`가 서버에 설치·자동 실행돼 있다. 직접 주소는 이에 의존하지 않는다. 기존 LMS에 임시 주소를 남겨뒀는지 확인한 뒤 필요 없는 서비스를 정리한다. 이번 인수인계에서는 중단하지 않았다.
6. 보고서 생성기를 다른 컴퓨터에서도 수정해야 한다면 위 비추적 Python 파일을 이전하고 폰트·출력 경로를 정리한다.
7. README에 ‘선택 원의 움직임은 상단에서 멈출 수 있다’라는 오래된 문장이 남아 있다. 실제 멈춤 버튼은 사용자 요청으로 제거됐다. 기능 변경 없이 문구를 정정할 수 있다.
8. 패턴 8종은 보고서에 설명돼 있지만 상태 reducer와 단순 팩토리를 교수가 어떻게 인정하는지는 평가 판단이다. 8종 만점을 보장하지 않는다.

LMS 필수 작성 정보는 이름·학번, 개인/팀 정보, GitHub URL, 제출 기준 SHA, JCloud URL, 시연 로그인 정보, 1~3분 영상 링크이며 보고서 PDF를 첨부한다. A·B 비밀번호는 LMS에만 제공한다.

## 10. Git 상태와 이어서 작업할 때 주의

- 이 문서 작성 직전 추적 파일의 미커밋 변경은 없었다.
- `docs/초급프로젝트_보고서_초안.pdf`는 기존 미추적 파일이다. 최종본은 `docs/report.pdf`이며 초안을 실수로 제출·추가하지 않는다.
- 실제 Firebase 설정, SSH 키, 영상, 보고서 생성기 등은 clone만으로 복원되지 않는다.
- 기존 Mac에서는 GitHub 계정이 여러 개였고 지정 저장소 권한은 `FromLAtoNY-wodhksqq` 계정으로 사용했다. 다른 컴퓨터에서 올바른 계정의 push 권한을 설정한다. 저장소를 임의로 다른 계정 아래 새로 만들지 않는다.
- 비밀번호·개인 키·로그인 토큰을 출력하거나 커밋하지 않는다. 공개 repo의 Firebase 클라이언트 설정과 실제 비밀 자격 증명을 혼동하지 않는다.
- 동작·디자인을 임의로 되돌리지 않고 사용자의 마지막 확정 요청을 따른다. 새 배포 주소는 실제 본인 HTML과 일치하는지 검증 후 안내한다.
