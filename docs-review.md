# JoyGrow 설명서 최종 검수 기록

검수일: 2026-12-06 (이전 검수 2026-09-17)

## 기준 소스

- JoyGrow 앱: `songrim-point` 패키지 `0.6.33`(릴리스 104, 2026-11-29 커밋 `46516b7`)의 실제 Next.js route와 컴포넌트
- 출석부: `songrim-attendance` 패키지 `3.2.109`(빌드 349, 2026-12-01 커밋 `7502721`)의 실제 React 화면, 서버 함수, 릴리스 노트(`docs/attendance/release-*.md`)
- 운영 배포 확인(2026-12-06 07:5x, 읽기 전용): `https://songrim-point.vercel.app/release.json` → `{"name":"JoyGlow","version":"0.6.33","release":104}`, `https://songrim-attendance.vercel.app/build.json` → `build 350 / 3.2.110 / v350-birthday-survey-name-match`
- 과거 README보다 현재 실행 소스를 우선함

> 출석부 저장소의 최신 커밋은 v349(3.2.109)인데 운영 빌드는 350(3.2.110, 생일 설문 이름 대조)입니다. 350의 변경 내용은 저장소에 없어 이번 설명서에는 반영하지 못했습니다.

## 문서 결과

- GitBook Space: 4개 (`.`, `./ministry-admin`, `./attendance-admin`, `./student-guide`)
- 기본 사용자 가이드 목차: 13개 (상품권 코드 등록 추가)
- 별도 공간: 교역자 6개, 출석부 관리자 20개, 학생 5개
- 새 페이지: `student/gift-cards.md`, `admin/gift-cards.md`
- 갱신한 페이지: `README.md`, `getting-started/*`, `student/*`, `teacher/*`, `admin/*`, `help/README.md`, `attendance-admin/*`(README, overview, teacher-guide, attendance, login-and-home, sunday-report, accounts-and-permissions, absence-and-care, data-and-backup, help), `student-guide/*`, `ministry-admin/*`

## 2026-12에 반영한 핵심 변화

- 학생 홈이 **빛의 들판** 한 장면으로 바뀌고, 이번 주 할 일을 `빛`으로 주어 성경 인물을 성장시키는 구조가 됨. 홈의 `둘러보기` 메뉴와 접힌 기록 영역(말씀 여정, 상품권, 함께 자라는 이번 주, 나의 성장 기록)을 설명함
- 학생 화면 이름 **JoyGlow**, 두 앱의 새 주소(Vercel) 반영
- **상품권**이 운영 기능이 됨: 학생 코드 등록(5~6자리), 행사 `열린 코드`, 관리자 발급·학생별 포인트 예약·사용 기록
- JoyGrow 관리자 메뉴 정리: `성장 활동`이 `관제센터` 안으로 이동하고 `상품권` 메뉴가 추가됨
- 출석부 **기본 결석**(2026-11-15 이후 모든 주일)으로 출석 입력 절차가 바뀜
- **주일보고 자동 제출**(주일 14:00, 두 부서 저장 대기·재제출·상태 한 줄)
- 출석부 로그인 개편(이름+4자리, 동명 계정 선택, 게스트 둘러보기, 모든 데이터 보기 요청)과 키오스크 전체 화면 축하
- 찬양팀 도움 지급 한도(부서별 3명, 일반 교사 1장)

## 확인하지 못했거나 일부러 쓰지 않은 것

- **화면 꾸미기 6가지**: 코드에 남아 있지만 학생 UI는 `worldDesign = 'pilgrim'` 고정이고 전환 UI가 연결되어 있지 않아 기능으로 설명하지 않았다. `public/design-lab`은 검토용 정적 페이지다.
- **스티커북·라이징 게임**: 11월 중간 디자인 실험(0.6.23~0.6.29)이었고, r101(0.6.30)에서 홈이 '빛의 들판' 한 장면으로 정리되면서 별도 화면으로 남지 않았다. 현재 화면 기준으로 설명서에 넣지 않았다.
- **포인트·EXP 세부 값**: 관리자 DB의 성장 활동 값은 읽기 전용으로도 확인하지 않았다(운영 DB 접근 금지). 예배 출석 10P처럼 릴리스 노트로 확인된 값만 단정하고, 나머지는 "버튼에 표시된 값이 최종"으로 안내했다. `ministry-admin/point-policy.md`의 9월 값 표(챈트 20P·친구 전도 100P·EXP 값)는 현재 코드와 맞지 않을 수 있어 수치 표를 기록 방식 중심으로 바꿨다.
- **출석부 3.2.110(빌드 350)**: 운영에만 있고 저장소에 없어 반영하지 못했다.
- **보고 사이트 중복 제출 처리**: Google Apps Script 쪽 코드를 볼 수 없어 "같은 주일을 다시 받으면 덮어쓰는지"는 확인하지 못했다고 적었다.

## 개인정보 보호

- 학생 화면 이미지는 JoyGrow 저장소에 포함된 **가상 계정 검토용 캡처**(`public/pilgrim-review/screens`, 학생 이름 `하윤`)로 교체했다. 실제 학생 이름·연락처·가정 정보는 없다.
- 관리자·출석부 이미지는 2026-09-17 캡처(문서 전용 fixture: `기쁨이`, `믿음이`, `소망이`, `사랑이`)를 유지했다.
- 운영 DB, 운영 계정, 실제 비밀번호, API key, 환경변수는 사용하지 않았다. 이번 작업에서 운영 사이트는 `release.json`·`build.json`·리다이렉트 헤더만 읽었다.
- `.env.docs`는 Git에서 제외한다.

## 캡처 결과

| 대상 | 결과 | 사유 |
|---|---|---|
| JoyGrow 학생 화면 12장 | 교체 완료 | 저장소 내 검토용 캡처 사용. 다만 이 캡처는 0.6.2x(로비 홈) 기준이라, r101(0.6.30) 이후의 '빛의 들판' 홈과 구성이 다른 **홈 이미지는 넣지 않았다** |
| JoyGrow 관리자 화면 | 재촬영 못 함 | 이 환경에서 `@next/swc` dlopen 시 SIGBUS → `next dev`/`next build` 불가 |
| 출석부 화면 | 재촬영 못 함 | Vite 서버는 뜨지만 문서용 Supabase 픽스처가 3.2.109 시작 화면을 통과하지 못함 |
| 출석부 로그인 | 촬영 안 함 | 문서 촬영 전용 DEMO 계정 없음(운영 계정 사용 금지) |

자세한 기록은 `help/capture-screenshots.md`와 `images/capture-manifest.json`에 있다.

## 자동 검수

`npm run docs:check`는 다음을 확인한다.

1. `SUMMARY.md`의 모든 Markdown 경로
2. `docs-inventory.md`의 모든 설명서 페이지 경로
3. Markdown의 모든 로컬 링크와 이미지
4. `capture-manifest.json`의 모든 캡처 파일
5. 최신 GitBook 공식 스키마에 대한 `gitbook-docs.yaml` 유효성
6. 모든 `content.directory`의 실제 존재 여부

## 재생성

```powershell
npm install
npx playwright install chromium
npm run docs:capture
npm run docs:check
```

기본 로컬 소스 경로는 Git에 포함되지 않는 `.env.docs`에 둔다. 다른 환경에서는 `.env.docs.example`을 복사해 두 앱의 소스 경로를 지정한다.
