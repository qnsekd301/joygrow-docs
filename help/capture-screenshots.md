# 문서 화면 다시 캡처하기

문서 관리자는 Playwright 자동화를 이용해 실제 JoyGrow·출석부 화면 이미지를 갱신할 수 있습니다.

## 처음 한 번 준비하세요

1. 이 저장소에서 `npm install`을 실행합니다.
2. `npx playwright install chromium`을 실행합니다.
3. `.env.docs.example`을 `.env.docs`로 복사해 `JOYGROW_SOURCE_DIR`, `ATTENDANCE_SOURCE_DIR`을 설정합니다.

## 이렇게 실행하세요

```powershell
npm run docs:capture
npm run docs:check
```

결과 이미지는 `images/student`, `images/teacher`, `images/admin`에 저장됩니다. 성공 목록과 건너뛴 사유는 `images/capture-manifest.json`에서 확인합니다.

> 기억하세요  
> 운영 계정의 비밀번호나 환경변수를 Git에 저장하지 마세요. 교사 화면은 문서 촬영 전용 DEMO 계정을 사용하세요.

## 2026년 12월 캡처 기록

이번 갱신은 저장소 소유자의 Windows PC가 아닌 Linux 작업 환경에서 진행되었습니다. 결과를 그대로 남겨 둡니다.

| 대상 | 실행 | 결과 |
|---|---|---|
| JoyGrow 학생 화면 | `next dev`(로컬 데모 모드) | **실행 불가.** Next.js 16의 네이티브 컴파일러(`@next/swc`)를 불러올 때 `SIGBUS`로 종료되어 개발·빌드 서버가 뜨지 않았습니다. 대신 저장소에 들어 있는 `public/pilgrim-review/screens`(0.6.33 앱을 가상 계정으로 촬영한 화면)로 학생 이미지를 교체했습니다. |
| JoyGrow 관리자 화면 | `next dev` | 위와 같은 이유로 재촬영 불가. `images/admin`의 JoyGrow 관리자 이미지는 2026-09-17 캡처를 유지합니다. |
| 출석부 화면 | `vite` 개발 서버 + 문서용 픽스처 | 서버는 정상 실행(HTTP 200). 다만 기존 픽스처가 3.2.109 시작 화면을 통과하지 못해 `불러오는 중`에서 멈췄습니다. 앱이 새로 요구하는 서버 함수(`/.netlify/functions/...`) 응답을 재현하지 못한 것이 원인입니다. `images/teacher`, `images/admin`의 출석부 이미지는 2026-09-17 캡처를 유지합니다. |
| 출석부 로그인 | 실제 계정 필요 | 문서 촬영 전용 DEMO 계정이 없어 시도하지 않았습니다. 운영 계정은 사용하지 않았습니다. |

다음 갱신 때 확인할 것:

1. `.env.docs`에 실제 소스 경로를 넣고 `npm run docs:capture`가 끝까지 도는지.
2. 출석부 픽스처에 `profiles`·`classes`·`students`·`attendance` 외에 **서버 함수 응답**(학생 이력, 설정)을 추가해야 하는지.
3. 학생 화면은 `public/pilgrim-review/screens`의 캡처가 최신 릴리스와 같은지(릴리스마다 검토 페이지가 갱신됩니다).
