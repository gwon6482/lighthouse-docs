# Lighthouse 프로젝트 개요

> 서브 프로젝트가 공유하는 진행상황 및 설계 문서.
> 각 Claude는 작업 시작 시 이 문서를 참조하고, 작업 완료 시 업데이트합니다.
> 최종 갱신: **2026-11-17**
>
> 개발일지는 `devlog/` 목록에서 **가장 최근 날짜 파일**을 볼 것 — 특정 날짜 URL을 박아두지 말 것
> (파일명이 `YYYY-MM-DD.md`라 사전순 = 시간순).

## 프로젝트 구조

네이밍은 `lighthouse-<역할>` **kebab-case**로 통일(2026-06-15). 정본 매핑은 프로젝트 루트 `NAMING.md`.

| 역할 | 레포 / 로컬 dir | 내용 | 상태 |
|---|---|---|---|
| **API** | `lighthouse-api` | 백엔드 REST API (Express + MongoDB Atlas) | ✅ 운영 중 |
| **FE 모노레포** | `lighthouse-test` | pnpm workspaces. 사용자 앱 코드 일원화 | 🟡 개발 중 |
| **Admin** | `lighthouse-admin` | 어드민 대시보드 (Next.js) | ✅ 운영 중 |
| **랜딩** | `lighthouse-landing` | 랜딩페이지 (Nuxt SSG) | ✅ 운영 중 |

> ⚠️ 구 이름 `lighthouse_DB_API` / `LightHouse_app` / `lightHouse_admin`은 **폐기**. 구 `lighthouse-app` 레포도 코드 일원화로 사용하지 않음.

### FE 모노레포 구조 (2026-06-24 전환)

한 코드베이스(`packages/core` = 기능모듈 + shared)에 **두 개의 셸**:

| 셸 | 용도 | 도메인 | 배포 트리거 |
|---|---|---|---|
| `apps/test` | 워크벤치(전체 기능) — 스테이징 | test.lighthouse.career | `main` push |
| `apps/app` | 프로덕션 본서비스(완성 기능만) | app.lighthouse.career | `v*` 태그 push |

- `@` alias = `packages/core/src`
- **승격** = `apps/app` 라우터(`shared/router/app.ts`)에 모듈 import 추가 (현 정책: v1은 전체 모듈 노출)
- app 진입가드: 토큰 無 → `/onboarding` / plan 無 → `/main/before` / plan 有 → `/career-achievement`

## 서비스 목적

진로 적성검사 + 진로 탐색 + 진로 계획 + 실행 종합 플랫폼

- **자기이해 검사**: T1(성격) + T21(재능) + T22(흥미) + T23(가치관) + T3(업무환경)
- **진로백과**: 537개 직업 탐색, 매칭 점수, 후기
- **진로설계**: 목표 진로 설정 → 프로젝트 구성 → 타임라인 → 루틴
- **진로달성**: 데일리 실행·인증사진·주간 리뷰·주간 일정 (**설계 후 메인이 곧 이 화면**)

## 기술 스택

| 레이어 | 기술 |
|---|---|
| Backend | Node.js 20 + Express + Mongoose (MongoDB Atlas) |
| Frontend | Vue 3.5 + TypeScript 5.9 + Vite 7.3 + Pinia + Capacitor 8 |
| Admin | Next.js + NextAuth v5 |
| 랜딩 | Nuxt (SSG, `npm run generate`) |
| 인증 | JWT Bearer Token (90일 + `GET /api/auth/me` 때 연장 — 자동로그인 2026-11-04, API `25f8a85`) |

## 배포 인프라 (2026-06-25 클라우드 이전 완료)

| 대상 | 방식 |
|---|---|
| **API** | `main` push → GitHub Actions → Docker → **Lightsail 자체 이미지 저장소**(2026-11-17~, 그 전 ghcr) → **AWS Lightsail 컨테이너**(ap-northeast-2, nano, port 8080). 레포는 2026-11-17부터 비공개 |
| **Admin** | `main` push → **Vercel** Git 연동 자동 빌드/배포 |
| **FE test** | `main` push → S3 `lighthouse-career-fe` → CF `EYU43VZ4GPE7Q` |
| **FE app** | `v*` 태그 → S3 `lighthouse-career-app` → CF `E3LGZIV007TKVC` |
| **랜딩** | `main` push → generate → S3 `lighthouse-www-landing` → CF 무효화 · `dev` push → 비공개 미리보기 S3 `lighthouse-landing-preview` → CF(2026-12-14~) |
| **고정 출구 IP** | Lightsail 인스턴스 `lighthouse-egress` + 고정 IP **54.117.34.116** — 외부 기관(잡코리아 등)에 등록할 서버 IP. API 컨테이너는 고정 IP 불가(2026-10-16) |

> ⚠️ **브랜치 관례가 레포마다 다르다.** `dev`는 `lighthouse-test`(FE 모노레포)와
> `lighthouse-landing`(2026-09-04 신설)에만 있다. API·Admin은 `main` 하나뿐.
> 랜딩은 **`main` push가 곧 프로덕션 배포**다. `dev` push는 비공개 미리보기 `preview.lighthouse.career`(열쇠 링크로만 열림, 2026-12-14~)로 나가니 `dev`에 먼저 쌓고 확인한 뒤 옮길 것.
>
> `LighthouseProject/`는 **모노레포가 아니다**. git 레포도 아닌 그냥 폴더이고 안에 독립 레포 4개가
> 나란히 있을 뿐이다. "FE 모노레포"는 `lighthouse-test` **한 레포 안**의 pnpm workspaces를 말한다.

> ⚠️ **홈서버 PM2 방식은 전부 폐기됨**(구 port 3000/3010). API=Lightsail, Admin=Vercel로 서로 다른 플랫폼.
> env: API는 GitHub Secrets(레포 시크릿), Admin은 Vercel 프로젝트 env.

## 도메인 구성

| 도메인 | 용도 | 상태 |
|---|---|---|
| `www.lighthouse.career` | 랜딩페이지 | ✅ 운영 중 |
| `app.lighthouse.career` | 본서비스(프로덕션) | ✅ 운영 중 |
| `test.lighthouse.career` | 스테이징 워크벤치 | ✅ 운영 중 |
| `api.lighthouse.career` | API | ✅ 운영 중 |
| `admin.lighthouse.career` | Admin 패널 | ✅ 운영 중 |
| `lighthouse.career` (루트) | → www 301 리다이렉트 | ✅ |
| `preview.lighthouse.career` | 랜딩 비공개 미리보기(`dev`, 열쇠 링크·noindex) | ✅ 2026-12-14~ |

> 랜딩에 **`/privacy`(개인정보처리방침)·`/terms`(이용약관)** 이 있다(2026-09-23~25 신설).
> 구글 OAuth 동의화면 게시의 **필수 조건**이었다. 푸터·`sitemap.xml` 에 연결돼 있다.
>
> ⚠️ 랜딩 서브페이지는 CloudFront Function `lighthouse-landing-index-rewrite` 가 있어야 열린다.
> S3 REST 오리진은 `/` 에만 index 를 해석해서, 함수가 없으면 `/privacy` 등이 **전부 403**이다.
>
> **검색 노출(SEO, 2026-11-12~)** — 목표는 '라이트하우스' 한 단어 검색에 서비스가 나오는 것. 브랜드 표기는 어디서나 한글 '라이트하우스'가 먼저다.
> 랜딩: 홈 h1·canonical(`plugins/canonical.ts`)·JSON-LD(`pages/index.vue`)·공유 그림(`/og-image.png`)·`sitemap.xml`, 배포 뒤 네이버·빙 자동 알림(IndexNow).
> 앱(app.)은 한글 제목·설명·공유 카드, 스테이징(test.)·어드민은 **noindex**. 검색엔진 등록(네이버·구글·다음, 사이트맵 제출)은 2026-11-12 끝. 남은 일(공식 채널·외부 링크)은 랜딩 `BACKLOG.md` 1번.

## DB 구성 (MongoDB Atlas)

| DB명 | 용도 |
|---|---|
| `user_data` | 유저 계정(인증·북마크·목표진로·추천직업), 진로계획, 진로달성 기록 |
| `survey_questions` | 설문 질문 데이터 (T1~T3) — **문항 텍스트는 코드가 아닌 여기에만 존재** |
| `survey_data` | 응답 결과 및 통계 |
| `job_data` | 직업 정보 537건 + 후기 |
| `reference_data` | 공통 참조 코드 (설문 요소, 진로백과 속성, T1 유형) |
| `admin_data` | 어드민 일정관리(2026-11-02~) — `team_schedule_items`(기록·개발일정·향후 계획·할 일)·`team_members`(담당자). 서비스 사용자 데이터가 아니라 따로 둔다(API `models/TeamSchedule.js`) |

## 공통 규칙

- API 기본 URL: `https://api.lighthouse.career`
- 응답 형식: `{ success: true/false, data: ..., error: ... }`
- 설문 영역 코드: `T1` 성격 / `T21` 재능 / `T22` 흥미 / `T23` 가치관 / `T3` 업무환경
- 관리자 API(`/api/admin` 등)는 `x-admin-key` 필요 — Admin 앱의 서버 프록시가 주입(2026-07-31~)

## 로드맵

| 순서 | 항목 | 설명 |
|---|---|---|
| 1 | ~~워크넷 API 채용정보~~ | **완료(2026-10-15)** — `GET /api/job/:jobCode/recruitment`(API `411b019`, 고용24 채용정보·공채속보). 앱 채용 탭 `RecruitmentTab.vue` 운영 `v0.1.18`(공채 섹션 `v0.1.19`) |
| 2 | ~~직업 준비정보 API~~ | **완료(2026-11-15)** — `GET /api/job/:jobCode/preparation` 이 진로계획 라이브러리(직업 537개의 예시 진로설계)를 내준다. API 운영 반영, 앱 준비과정 탭·진로설계 템플릿·도우미 추천은 2026-11-16 운영 `v0.1.25` |
| 4 | 진로달성 피드 | 사용자 인증 기록 모아보기 |
| 5 | SNS 로그인 | **카카오·구글 모두 프로덕션 완료** (카카오 v0.1.9~ / 구글 **v0.1.11**, 2026-09-25 구글 동의화면 프로덕션 게시). Apple 미구현 |

> 구 로드맵의 "진로달성 생성"·"메인페이지 종합"·"랜딩+도메인 정리"는 완료되어 제외.
> **"회원가입 진로답변 서버 저장"도 2026-09-09 완료**되어 제외했다(`User.onboarding`).
> 읽는 곳: 어드민 '가입 설문' 분포 화면(`/dashboard/onboarding`, 2026-09-17)·회원 상세 팝업(2026-09-26),
> 앱 '내 진로상황'이 가입 때 고른 지금 상황(Q1)으로 학교 칸을 미리 채운다(`GET /api/user/career-profile` 의 `onboardingStatus`, 2026-11-16 `v0.1.26`).
> (예전에 "저장만 되고 읽는 곳은 아직 없다"고 적혀 있었다 — 2026-11-17 바로잡음)

## 📌 문서 신뢰도 주의

각 progress.md의 "미완성" 목록은 실제 코드보다 뒤처지는 일이 잦다.
착수 전 **코드/프로덕션 실측으로 확인**할 것. (2026-08-07에 3건이 이미 완료된 상태로 잘못 남아있는 것을 발견해 정정함.
2026-08-17에는 "백엔드 미구현"으로 적힌 preparation/recruitment가 실제로는 **FE가 호출조차 하지 않는 경로**임을 확인해 정정함.
그 뒤 두 경로 모두 구현됨 — 채용 2026-10-15, 준비과정 2026-11-15. 2026-11-17에는 '스테이징·미출시'로 남은 항목을 운영 태그 이력과 대조해 바로잡음)
