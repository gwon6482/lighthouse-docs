# Frontend 진행상황

**프로젝트**: `lighthouse-test` (pnpm 모노레포 — 구 `lighthouse_FE` / `LightHouse_app` 명칭은 폐기)
**스택**: Vue 3 + TypeScript + Vite
**상태**: 🟡 개발 중
**구조**: `packages/core`(기능모듈+shared) + 두 셸 — `apps/test`(스테이징, main push → test.lighthouse.career) / `apps/app`(프로덕션, `v*` 태그 → app.lighthouse.career)

> 자동로그인(2026-11-04 `8e7e608`, 운영 `v0.1.21` 2026-11-12): `auth.fetchMe()` → 'ok'|'invalid'|'offline'|'none'. 서버가 준 연장 토큰 저장, **로그아웃은 401·404 때만**(연결 실패로 로그아웃하지 않음). 루트 가드는 offline 이면 진로달성 홈

> 테스트 셸 진입(2026-11-04, `13798e1`): test.lighthouse.career `/` 도 app 셸과 같은 진입 분기(`shared/router/entryGuard.ts`) — 홈 화면에 추가한 테스트 앱이 온보딩부터 열린다. **워크벤치(전체 기능 목록) 홈은 `/dev`**

> 결과지 직무 추천(2026-11-09 `08d49c9`, 운영 `v0.1.21` 2026-11-12): `SurveyResultBody` 5구역 = **'나에게 맞는 직무 3가지'**(`GET /api/job/recommend-groups`, 로그인 필요). 카드 = 막대 3개(대표 직업 3개 평균) · 이유 한 문장(핵심어 굵은 색 글씨 + 회색 영역 괄호 '지적 추구(가치관)', 2개까지, `9710fdc`) · 대표 직업 · '직업 N개 모두 보기'(제자리 펼침) · '채용 공고'(`/career-encyclopedia/group/:code/recruitment`, RecruitmentTab 에 `groupCode`). 총점 % 없음. 예전 Top 5 는 아래 '직업 순위 보기'. 직무를 못 받으면 Top 5 로 대체(404 로 로그아웃 안 됨). 온보딩 결과는 `recruit-link=false`. PDF 4쪽 — 4쪽에 직무 3가지 + 직업 순위 Top 5 요약 띠(순위·직업·매칭도, `SecJobsStrip`) + 안내(`65b255f`, 시안 비교 후 사용자 선택). 직무 실패 시 같은 자리에 예전 Top 5 표. **랜딩 결과지(www /survey, 정본)에도 같은 날 반영**(랜딩 `75ba003` — 직업 줄은 글씨만, 채용 공고는 고용24 검색 새 탭)

## ⚠️ main 에 고쳐져 있어도 프로덕션은 옛 번들일 수 있다 (2026-09-17)

프로덕션은 `main` push 가 아니라 **`v*` 태그**로만 나간다. 그래서 "코드는 고쳐졌는데
사용자에게는 여전히 옛 동작"인 구간이 길게 생긴다. 실제로 **2026-09-09 에 고친
가입 진로답변 서버 전송(`42d433c`)이 v0.1.8 뒤 커밋이라, 9/17 까지 프로덕션에서는
저장 경로가 끊겨 있었다**(v0.1.9 로 해소). 다행히 그 사이 신규 가입이 없어 실제 유실은 0건이었다.

> **소스·`git log` 로는 못 잡는다. 배포된 번들을 받아서 확인할 것.**
> ```
> curl app.lighthouse.career/ | grep -o 'assets/index-[A-Za-z0-9_-]*\.js'
> # 그 청크에서 SignupWizardPage-*.js 이름을 뽑아 받고
> grep -c selfAwareness    # 0 이면 미반영
> ```
> 브라우저로 본 화면은 **서비스워커 캐시** 때문에 옛 번들일 수 있다(2026-09-11 에 실제로 오인).
> 판단은 curl 로 받은 청크 기준으로 한다.

현재 프로덕션 태그와 `main` 의 차이는 `git log <최신태그>..origin/main` 으로 확인한다.

> 폰 테스트(2026-11-03): `pnpm dev` 후 폰에서 `http://<맥 이름>.local:5173`(allowedHosts '.local'). 비보안 연결이라 `crypto.randomUUID` 금지 → `@/shared/utils/uid`. 개발 서버도 PWA manifest 를 내보낸다(홈 화면 앱 범위 '/')

## 기술 스택

| 항목 | 기술 |
|------|------|
| 프레임워크 | Vue 3.5 (Composition API) |
| 빌드 도구 | Vite 7.3 |
| 언어 | TypeScript 5.9 |
| 라우터 | Vue Router 4.6 |
| 상태 관리 | Pinia (useAuthStore 운영 중) |
| HTTP | Axios 1.13 |
| 스타일 | SCSS (Pretendard 폰트) |
| PWA | vite-plugin-pwa |
| 모바일 | Capacitor 8 (iOS / Android 하이브리드) |
| 배포 | S3 + CloudFront. test=`lighthouse-career-fe`/CF `EYU43VZ4GPE7Q`, app=`lighthouse-career-app`/CF `E3LGZIV007TKVC` |

## 구현된 페이지

| 페이지 | 경로 | 상태 |
|--------|------|------|
| 홈 | `/` | ✅ |
| 설문 소개 | `/self-understanding` | ✅ |
| 설문 유형 선택 | `/self-understanding/select` | ✅ |
| 설문 진행 | `/self-understanding/test` | ✅ |
| 설문 결과 보고서 | `/result/:survey_id` | ✅ |

> 검사결과 디자인(2026-11-02~ `0b9acc9`, 운영 `v0.1.21`): **정본은 랜딩 `components/survey/ResearchResult.vue`**. 앱 `SurveyResultBody.vue` 가 같은 마크업·스타일(scoped)을 쓴다 — 한쪽을 고치면 다른 쪽도. 앱 전용: 업무 환경 항목 아이콘·관문 배지·직업 누르기
> 예외 — 직무 카드 '대표 직업' 목록은 **일부러 다르게** 간다(2026-11-16): 랜딩은 누를 곳이 없어 글씨 목록(연노랑 상자 #fffdf0 · 금색 라벨 · 노란 점 · 14px·500·#333, 랜딩 `65fc821`), 앱은 진로백과로 가는 버튼이라 누를 수 있어 보이는 모양을 따로 잡는다(앱 쪽은 아직 손대지 않음 — 다음 작업)
> 비로그인 직접 진입: 운영 셸 가드가 `/self-understanding/*` 를 토큰 없으면 /onboarding 으로(`shared/router/authBoundary.needsLogin`, 2026-11-02). 검사→회원가입 흐름을 열 땐 거기서 뺄 것 → 2026-11-12 `v0.1.21` 부터 운영 빌드도 `features.guestEntry` 가 켜져 `needsLogin` 이 막지 않는다 — 검사는 비로그인으로 열린다(아래 '비회원 진입 경로')
| 마이페이지 | `/mypage` | ✅ |
| 직업 검색 홈 | `/career-encyclopedia` | ✅ |
| 추천 직업 목록 | `/career-encyclopedia/recommended` | ✅ 리디자인 완료 |
| 직업 상세 | `/career-encyclopedia/job/:jobCode` | ✅ |
| 진로계획 메인 | `/career-design` | 🟡 개발 중 |
| 진로계획 작성 | `/career-design/plan/new` | 🟡 개발 중 |

> 프로젝트 분류 5개(2026-10-25): 자격요건 #1DB95A · 분야지식 #F47820 · 직무기술 #A855F7 · 포트폴리오 #4480F5 · **실무경험 #F0507E**(인턴·현장실습·대외활동, 아이콘 `public/career-design/icon-experience.svg`). ⚠️ 색·라벨 표가 18곳에 복제돼 있다 — 분류를 바꿀 땐 `grep -rn "experience"` 로 전부 찾을 것(공용화 과제)
> 프로젝트 진행 방식(2026-10-27~ `70823ff`, 운영 `v0.1.21`): `composables/projectMethods.ts` — 영역별 방식(학습 수단은 여러 영역 공용, 모두 기타), 방식별 입력·완료 기준. 작성 화면 필수, 목록·템플릿·도우미 표시, 방식 없는 프로젝트 '진행 방식을 정해주세요'. ⚠️ 커리큘럼 저장(saveProject)은 필드를 골라 담는다 — Project 필드를 늘리면 거기도. 템플릿 단계는 비전공·전공('이직' 제거)
> 진로백과 검색·둘러보기(2026-11-14, 운영 `v0.1.24`): 검색은 넓은 검색(`searchJobsWide`) — 시작할 때 이전 결과를 비우고, 검색어가 들어간 분류를 '분류로 찾기' 칩으로(`SearchResult`, 1차는 모두·2차는 직업 2개 이상), 누르면 그 분류의 직업 전체. 검색 상태는 `useEncyclopedia` 의 searchGroups·searchScope·scopeResults·searchFailed·isSearching(직업 상세의 isLoading 과 분리). 둘러보기는 `/api/job/explore` 무작위 5개 + '다른 직업 보기'(모듈 상태라 직업을 눌렀다 돌아와도 같은 목록, 못 받으면 예전 3개), 카드는 직업 이름 → 하는 일(최대 두 줄) → 직무 이름·관문 배지 한 줄. 진로정보 탭은 노란 '진로백과 바로가기' 버튼(`.ci-enc`). 직업 상세 '되는 길'은 `work24.waySource` 가 오면 '라이트하우스가 정리한 내용이에요' 표시
> 직업 진입 관문 배지(2026-10-28~, 운영 `v0.1.21`): `shared/jobGates/`(gateBadges.ts 배지 5개 정의 한 곳 · jobGates.data.ts 111개 · useJobGate). 직업이 나오는 모든 화면에 배지(최대 2), 진로백과 '이 직업이 되려면', 템플릿 '이렇게 준비해요'. 데이터는 앱 정적 → 평가 후 서버
> 자체 아이콘(2026-10-28~, 운영 `v0.1.21`): `public/icons/*.svg`(24×24 currentColor) → `pnpm icons` → `shared/icons/icons.generated.ts` → `<AppIcon name size>`. 이모지·기호 → 139종 교체 완료(0~5단계). ⚠️ 아이콘은 글자색을 따른다 — 어두운 배경·큰 그림은 color 를 지정할 것. 이모지를 새로 쓰지 말 것 — 필요하면 아이콘 키로 요청. 펼침 토글은 ui-chevron-down 회전(.chevron-toggle)
> 진로달성 개편(2026-10-28~30, 2026-11-03 스테이징 반영 → **운영 `v0.1.21`(2026-11-12)**. 하단 탭 화면 글씨 기준 $tw-* 700/600/500/400): 하단 탭 5개(진로정보 `/career-info`·로드맵 `/career-achievement/roadmap`·홈·로그 `/career-achievement/records`·마이), 홈 재구성(계산은 `career-achievement/lib/planBoard.ts`), 주간 일정 조정(수정하기/취소), **주간결산 5단계** `/career-achievement/review/:step`(성과·성장·평가·템포=속도 변경 시 남은 프로젝트 재배치·다음 주) + 팝업(시작 요일 전날/시작일) + 모아보기 `/career-achievement/reviews`(지나간 주 전체·최신순, 결산 건너뛴 주는 기록으로 계산해 '결산 안 함' 표시 — 2026-11-04). 집중모드 `/career-achievement/start/:type/:id` 2026-11-04 개편(C안 '채움'·L1 크림 — 목표 시간 설정→전체 화면 타이머→판정 없는 완료, 다른 시안은 레포 docs/design/focus-mode-mockup.html). ~~⚠️ 스테이징 main 의 진로달성 메인은 팀원 하드코딩 더미 — 운영 태그 전에 이 브랜치 병합 필요~~ → 2026-11-03 병합(`2e9cc14`, 팀원 더미를 `3620dad` 화면으로 대체)되어 v0.1.21 로 나감(2026-11-17 바로잡음)
> ⚠️ **주 경계 = 계획 시작 요일(reviewDay)부터 7일**(2026-10-30, `cc8175e`). 2026-08-28~10-30 은 월~일 고정이었다(화면 안내와 불일치). 주 계산 함수는 마지막 인자 start(없으면 월). 기존 사용자는 저장된 주간 일정 없는 지난 날의 '그날 할 일'이 다시 계산돼 연속 달성 수치가 바뀔 수 있다
| 진로달성 메인 | `/career-achievement` | ✅ (단계 1) |
| 진로달성 집중 모드 | `/career-achievement/start/:type/:id` | ✅ (단계 2) |
| 진로달성 기록 작성 | `/career-achievement/complete/:type/:id` | ✅ (단계 2) |

## API 연동 현황

```
GET  /api/survey/form                       ✅ 연동됨
POST /api/survey/response                   ✅ 연동됨
GET  /api/survey/analysis/:survey_id        ✅ 연동됨 (결과 보고서)
POST /api/survey/report                     🔴 미연동 (현재 /analysis 사용 중)
GET  /api/job/:jobCode                      ✅ 연동됨
GET  /api/job/search?name=                  ✅ 연동됨
GET  /api/job/recommend/:survey_id          ✅ 연동됨 (경로 수정 완료)
GET  /api/job/recommend-t2/:survey_id       ✅ 연동됨 (T2 추천)
GET  /api/job/:jobCode/reviews              ✅ 연동됨
GET  /api/job/:jobCode/preparation          ✅ 연동됨 (2026-11-15 — 준비과정 탭·진로설계 템플릿·도우미 추천. 11-16 지원 자격·과정 표시. 운영 `v0.1.25`)
GET  /api/job/:jobCode/recruitment          ✅ 연동됨 (채용 탭 RecruitmentTab.vue — 2026-10-15 de7e1ba·7e4db1d, 운영 v0.1.18·v0.1.19)
GET  /api/user/profile                      ✅ 연동됨
GET  /api/user/survey-results               ✅ 연동됨
GET  /api/user/bookmarks                    ✅ 연동됨
POST /api/user/bookmarks/:jobCode           ✅ 연동됨
DELETE /api/user/bookmarks/:jobCode         ✅ 연동됨
GET  /api/user/target-career               ✅ 연동됨 (2026-05-21)
PUT  /api/user/target-career               ✅ 연동됨 (2026-05-21)
GET  /api/reference/survey-elements         🔴 미연동
GET  /api/reference/career-attributes       ✅ 연동됨 (2026-10-05 a4a180f — 진로백과 속성 칩 설명, useCareerAttributes.ts, 운영 v0.1.16)
```

> ✅ **지금(2026-11-17 확인): 두 탭 모두 API 를 쓴다.** 채용 = `GET /api/job/:jobCode/recruitment`(API `411b019`, 앱 `RecruitmentTab.vue` 운영 `v0.1.18`),
> 준비과정 = `GET /api/job/:jobCode/preparation`(앱 `PreparationTab.vue` 운영 `v0.1.25`). 하드코딩 맵은 없다. 아래는 그 전 기록이다.
>
> ⚠️ **진로백과 준비과정·채용 탭 주의 (2026-08-17 정정 — 당시 상태)**
> 두 탭은 API를 **호출하지 않았다**. 데이터는 컴포넌트 내 jobCode 하드코딩 맵에 있었다.
> - 준비과정 = `PreparationTab.vue`의 `SAMPLE_JOURNEYS_BY_JOB`
> - 채용 = `RecruitmentTab.vue`의 `SAMPLE_POSTINGS_BY_JOB`
>
> `encyclopedia.api.ts`에 preparation/recruitment 호출 함수가 있었으나 **어떤 컴포넌트도 쓰지 않는
> dead code**였고 API는 두 경로 모두 404였다. 기존에 "백엔드 미구현"으로 적혀 있던 항목의 실체가 이것이다.
> 당시 데이터가 들어 있던 jobCode는 **013601, 024101** 둘뿐이었다.
>
> **2026-09-28 후속** — 고용24 공식 API 에도 **대응 데이터가 없다**(전환해도 못 채운다).
> 지우는 대신 제목을 "준비과정 **예시**"로 바꾸고 예시 배지를 달았다(`9ec019f`).
> 기관명 일반화·`現` 표기 제거. 채용 탭은 그대로 남아 있다.
>
> **2026-10-16 채용 탭 실데이터 전환** — 가짜 공고 제거(v0.1.17) 후 `GET /api/job/:jobCode/recruitment` 를 호출한다(`de7e1ba`).
> 고용24 최근 공고 10건 + 출처별 '전체 N건 보기'. 응답은 출처 공통 모양이라 사람인·잡코리아가 붙어도 화면 수정 없음.
> 위 '채용 = SAMPLE_POSTINGS_BY_JOB' 설명은 더 이상 사실이 아니다(이때 준비과정은 아직 하드코딩 — 2026-11-12 더미 삭제, 11-15 API 전환).
>
> **2026-11-15 준비과정 탭 실데이터 전환** — `GET /api/job/:jobCode/preparation`(진로계획 라이브러리)을 호출한다(`30d3dcc`, 2026-11-16 운영 `v0.1.25`).
> 직업 537개 전부에 예시 진로설계가 있다. 위 '준비과정 = SAMPLE_JOURNEYS_BY_JOB' 설명도 더 이상 사실이 아니다 — 두 탭 모두 API 를 쓴다.
> 실제 인물 사례가 아니라 라이트하우스가 정리한 예시라 **'예시' 배지와 "현직자 검토 전" 안내를 유지한다**.

---

### 비회원 진입 경로 (2026-11-09 `0d7d104` 스테이징 → 2026-11-12 운영 `v0.1.21`)
- (예전 제목은 "운영은 11-16 처리방침 시행 뒤"였다. 오너 결정으로 시행일 전에 열었다 — 2026-11-17 바로잡음)
- `features.guestEntry`(VITE_GUEST_ENTRY=1 — `deploy-test.yml`·`deploy-app.yml` 둘 다, 운영 빌드는 `b544215`부터). 진입 `/start`(→ 검사 소개 `/self-understanding` + 비회원 안내) · `/job/:code` · `/career-encyclopedia`. 옛 intro·guide 페이지는 삭제(`89659fa`)
- 결과지 비회원: 성격 Top3 + 잠금(GuestLockCard), 나가면 경고·즉시 삭제. 열람 키 localStorage `lh_guest_survey`
- 로그인·가입·OAuth 복귀 시 `linkPendingGuestSurvey()` 로 계정 연결 → 결과 `?next=1`
- 진로백과 개요 '이 일을 하는 사람들' 아래·다른 탭 잠금. 가입 위저드 만 14세·약관 동의
- 결과지 맛보기(2026-11-11, `eeefb07`): 성격 4위~ 흐린 줄, '가입하면 열리는 결과' 목차(구역별 내 결과 개수 + 1위만 공개), 가입 상자 A안(`SocialLoginButton` 공식 카카오·구글 버튼)
- 떠 있는 가입 카드(2026-11-11, `ef931d9`): 성격 유형을 지나면 올라오고 맨 아래 가입 상자가 보이면 내려감(시안 ② 작은 카드)
- 진로백과 비회원 흐림 미리보기(2026-11-11, `ee8d63a`): 개요 아래·후기·준비과정·채용을 그리되 제목·첫 항목만 또렷하게(guest-veil.scss), 안내 카드 JobGuestCta, 떠 있는 카드 GuestFloatCard(결과지와 공용)
- 운영 태그 전 더미 정리(2026-11-12, `db9a9f1` → 같은 날 운영 `v0.1.21`): 진로계획 템플릿은 목표 직업에 템플릿이 있을 때만(B안, 없으면 바로 직접 설계·시범 5직업 고르기 제거), 진로설계 도우미 PROTOTYPE 제거(예시 없으면 '준비 중'), 진로정보 진로검사 = 자기이해 검사(다시 검사하기) + 자체 검사 4종 '준비 중'(MBTI·CliftonStrengths 제거), 회원가입 Apple 버튼 삭제(연동 안 함), 준비과정 탭 더미 예시 삭제(빈 상태 문구)

### 진로백과 '분류로 찾기' (2026-11-17 스테이징 → 2026-11-19 운영 `v0.1.31`)
- 기능 스위치 `features.jobBrowse`(VITE_JOB_BROWSE=1 — `deploy-test.yml`·`deploy-app.yml` 모두, 11-19부터). 라우트도 스위치가 켜진 빌드에만: `/career-encyclopedia/browse`(목록)·`/career-encyclopedia/browse/:axis`(고르기)
- 진로백과 홈 검색창 바로 아래(2026-11-21 운영 `v0.1.39`부터 '진로 둘러보기' 위) 6칸 + '내 검사 결과로 찾기'(관심 분야·재능 1위, 자기성찰이면 2위). 고른 조건은 주소(query)
- 목록: 조건 칩·조건 더하기 3개(0개가 되는 보기 흐림)·이유 줄·연봉 중간값 '경력 전체'·묶음 '유사 N개'·0개 화면(하나 빼면·하나만 빼고 맞아요)·출처 한 줄. 비회원은 연봉 분류 잠금·숫자 흐림
- 검색 결과 칩 제목 '분류로 찾기' → '관련 분류'
- 사용성 확인 두 번(11-17 밤·11-18) 반영
  - 2차(`6b80267`): 직무 섞기, 탭 하나 = 조건 하나, 숫자, 상세에서 돌아오면 펼친 수·스크롤 그대로, '가입하고 연봉 보기' → 로그인 뒤 돌아오기(`shared/auth/afterLogin.ts` `?next=`), 경력직 배지 6개
  - 3차(`9c912c0`): 보기 옆 숫자는 모든 탭에서 '이 탭에 넣었을 때 남는 수', '하나만 빼고 맞아요'는 빠진 조건마다 진짜 전체 수와 '더 보기'(`lib/browseQuery.ts` `groupNear`), 칩 지우기·뒤로 버튼 접근성 이름
- 다음에 볼 것(11-18 QA): 첫 주소 비회원 진입, '바깥 일 빼기', '하나만 빼고 맞아요' 카드 모양, 조건 3개 한도 안내, 로그인 비밀번호 찾기

### 진로백과 — 자료가 빈 영역의 칩 (2026-11-28, 운영 `v0.1.57`)
- 개요 탭 '이 직업에서 특히 중요해요'는 값이 0보다 큰 항목만 칩으로 그린다(`lib/detailChips.ts` `topRankItems`). 값이 없는 칸은 '자료가 없어요'로 구역 맨 아래, 직업간 값이 하나도 없는 구역은 '직업간 비교' 버튼을 숨긴다. 서버 응답은 그대로.

### 집중모드 넓히기 · 하루 시작 시간 · 달성 홈 (2026-11-27, 운영 `v0.1.56` · API 배포 124)
- **루틴도 집중모드(#95):** 루틴 작성의 '집중모드로 하기' 스위치(`focus`). 켠 루틴은 홈에서 '완료' 대신 '시작' 하나 — 집중(`/career-achievement/start/routine/:id`) → 기록 → 그날 완료. 끄면 예전처럼 '완료' 한 번.
- **바로 집중하기(#96):** 홈 맨 아래 버튼(모든 날). 끝나면 '무엇을 했나요' 한 줄(선택)과 이어질 프로젝트(선택)를 남긴다. 서버 기록 종류는 `free`(done 늘 false) — 오늘 할 일 완료 수·연속 달성에 들어가지 않고 홈의 회색 줄과 로그의 '바로 집중' 카드로 보인다.
- **하루 시작 시간(#102):** 마이 > 설정(`DayStartSheet`). 기본 새벽 4시, 자정~새벽 6시, 바꾸면 다음 하루부터. '오늘'은 `shared/utils/dev-date.ts`의 `getToday`·`getTodayKey`로만 얻는다(정본 `shared/utils/appDay.ts` — 서버 `services/appDay.js`가 사본). 기기 값 `lh_day_start`는 계정이 바뀌면 바꾸거나 지운다.
- **홈에서 새 프로젝트(#99):** 홈·로드맵의 '새 프로젝트 시작하기' → 만들기(진로설계의 만들기 화면을 다시 씀) → '오늘부터'/'다음 주부터' → 확인. 정한 속도를 넘어도 막지 않고 한 줄로 알린다(`lib/addProject.ts`). 시작일만 정한 걸음은 `startOn`.
- **끝낸 줄 메뉴(#101):** 기록이 있는 끝낸 줄을 누르면 기록 보기(기록 상세로 — 2026-11-30) · 다시 집중하기 · 완료 취소. 완료 취소는 바뀌는 숫자(오늘 할 일·연속 달성·이번 주 목표·전체 진행)를 보여 주고 확인을 받는다(`lib/undoDone.ts`, `usePlanBoard.undoPreview(id, 종류)` — 루틴은 오늘 할 일과 연속 달성만). 기록 없이 '완료'만 누른 루틴·과정은 바로 취소 + '되돌렸어요 · 다시 완료'.
- **이번 주 다시 만들기:** 계획이 바뀌면 서버가 이번 주에 `rebuildFrom`을 적고, 앱은 그 날과 앱의 오늘 가운데 늦은 날부터만 다시 만든다(`lib/scheduleRebuild.ts`). 지난 요일 칸과 미리 하기로 옮긴 칸은 남는다.
- **계정이 바뀔 때 비우는 것(`shared/auth/accountScope.ts`):** 검사 진행분에 더해 `lh_cd_draft`(진로설계 편집 사본) · 달성 기록 사본 3종 · 멈춘 집중 · 끝난 루틴 물음 · 미리 하기 실패분 · 홈 새 프로젝트 흐름(탭 저장)과 각 모듈의 메모리. 로그인·가입·로그아웃·탈퇴·로그인 표 거절(401·404) 모두에서 불리고, 같은 계정의 표 연장에는 불리지 않는다. 로그인 표 없이 앱을 열 때도 계정 사본을 지운다. 비회원 검사 열람 키(`lh_guest_survey`)는 지우지 않는다. `lh_onboarding_v1`은 더 쓰지 않는다.

### 달성 화면이 읽는 계획 — 진행 중인 계획 (2026-11-27 핫픽스, 운영 `v0.1.55`)
- 집중모드(시작)·기록 작성(완료)·이번 주 일정·주간결산은 `career-achievement/composables/useActivePlanSource.ts`의 `plan`·`timeline`을 읽는다 — 홈과 같은 achievement 저장소의 진행 중인 계획이 먼저, 못 읽었을 때(오프라인)만 진로설계 편집 사본(`draftPlan`, 기기 저장 `lh_cd_draft`).
- 예전에는 편집 사본을 읽고 사본에 계획 번호가 있으면 다시 받지 않아, 사본이 다른 계획·옛 계획·앞 계정의 것이면 "항목을 찾을 수 없어요"가 나오고 이번 주 일정이 다른 계획 번호로 저장 요청됐다.
- **달성 화면에서 `draftPlan`을 읽지 않는다.** 편집 사본은 진로설계가 고치는 중인 것이라 달성 화면에서 덮어쓰지도 않는다. 로그·기록 상세·기록 작성도 진행 중인 계획만 읽는다(2026-11-30 확인).

### '나의 추천 진로' 화면 — 직무 3가지부터 (2026-11-26 스테이징 → 2026-11-27 운영 `v0.1.55`)
- `/career-encyclopedia/recommended`: 직무 카드 3개(이유 한 문장)를 펼친 채 먼저, 직업 목록은 '직업 하나씩 보기'로 접어 두고 펼칠 때 받는다. 순위 숫자·%·급여·만족도 줄 없음. 머리에 검사 날짜와 결과 보기. 목표 직업이 추천 직무 안이면 '다른 길'로 부르지 않는다. 서버 변경 없음.
- 같은 태그: 나가는 길이 없던 화면 고침(로드맵·로그 계획 없음 상태의 '내 계정', 없는 주소 → '/', 직업 상세·결과지 불러오기 실패 화면).

### 프로젝트를 시작일 + 마감일로 만들기 (2026-11-25, 운영 `v0.1.54` · API 배포 122)
- 새 프로젝트 화면 '주 수로 / 날짜로'(`CareerDesignProjectWritePage.vue`). 날짜로 정하면 프로젝트에 `dateStart`·`dateEnd`가 실리고, 주 수는 날짜가 걸친 계획 주로 센다(`career-design/lib/projectDates.ts` `spanOfDates`·`datedFixed`). 주 경계는 계획 시작 요일부터 7일이라 같은 날짜도 시작 요일에 따라 6주·7주가 된다.
- 배치 두 벌(`usePlanTimeline.autoSchedule` · `usePlanPace` 다시 놓기)이 날짜 걸음을 시험일과 같은 고정 자리로 받는다. 과정에 딸린 걸음도 날짜가 있으면 고정. 날짜로 정한 무거운 과정(주 15시간 이상)의 기간은 다른 걸음이 건너뛴다.
- 오늘 할 일은 첫 주·마지막 주의 날짜 밖 요일을 뺀다 — 타임라인 자리가 날짜와 맞을 때만(`datesMatchSlot`). 어긋나 있으면 타임라인대로 보인다.
- 다시 맞추기(`composables/useDatedAlign.ts`): 시작 요일을 고를 때, 계획 시작일이 오늘로 옮겨질 때, 수정 흐름에서 날짜를 바꾼 걸음. 시작일이 옮겨져 마감이 지난 걸음은 날짜를 지워 주 수 걸음으로 바꾸고 한 줄로 알린다.
- 직접 쓴 주차별 할 일(예시 계획의 단계 꼴이라도 줄을 하나라도 고쳤으면 포함 — `isPlainPhases`)은 주 수가 줄어도 지우지 않고 남는 주로 옮긴다. 입력 화면에서는 줄어들 때 묻는다.
- '주 수로' 되돌리면 `''` 두 칸을 보내 서버가 날짜를 지운다. 타임라인에서 손으로 옮기면 '날짜를 지우고 옮길까요?'를 묻는다.
- 배포 순서는 API 먼저였다(API 122 → 앱 v0.1.54). 앱이 먼저 나가면 날짜가 조용히 버려진다.

### 계획 없는 계정의 진로달성 홈 · 긴 프로젝트 놓기 · 다시 검사 (2026-11-25, 운영 `v0.1.53`)
- 진로달성 홈(`CareerAchievementPage.vue`)에 진행 중인 계획이 없으면 계획 전 홈(`/main/before`)으로 보낸다. 하단 메뉴는 진행 중인 계획이 있을 때만 나오므로, 예전의 '진로계획 만들러 가기'만 있는 화면에서는 로그아웃·탈퇴 길이 없었다. 계획을 못 읽었을 때만 홈에 남아 '다시 불러오기' + '내 계정'(`shared/stores/achievement.ts` `loadFailed`, `career-achievement/lib/planBoard.ts` `noPlanView`).
- 일정 조정에서 지금 배치보다 긴 프로젝트를 놓을 수 있다(`usePlanTimeline.canStartAt` — 시작 주만 본다).
- 같은 탭에서 다시 검사하면 새 폼·새 번호·첫 쪽에서 시작한다(`useSurvey.startNewIfFinished`, `survey/lib/surveySubmit.ts`). 계정이 바뀌면 쓰다 만 검사를 비운다.

### 진로백과 '나의 추천 진로' 카드 · 직업 상세 배지 (2026-11-24, 운영 `v0.1.51`)
- **카드** `encyclopedia/components/page/home/RecommendEntryCard.vue`: 메인 검색 아래. 상태 넷 — 비회원('나와 가까운 직업 찾기' → `/start`) · 검사 전 회원(→ `/self-understanding`) · 검사한 회원(직무 3가지 + 이유 한 줄, 펼치면 대표 직업 3개, '모두 보기' → `browse?group=코드`, '결과에서 보기' → `/self-understanding/result/:id?at=groups`) · 목표를 정한 회원(맨 위 목표 줄 + '다른 길도 살펴보기'). 순위 숫자·점수·연봉은 쓰지 않는다.
- **자료:** `GET /api/job/recommend-groups/:id`(로그인·본인 검사)와 `GET /api/user/target-career`. 직무 응답은 `encyclopedia/composables/useMyJobGroups.ts`가 '계정 세대:검사 id'로 담아 카드와 직업 상세가 같이 쓴다. 이유 문장은 결과지와 같은 `survey/lib/jobGroupWhy.ts`.
- **최신 검사 찾기 한 곳:** `survey/lib/latestSurvey.ts` — 탭의 `lh_survey_id`는 내 검사 목록에 있을 때만 쓰고, 없으면 목록의 최신. 카드·배지·분류로 찾기·추천 목록 화면이 함께 쓴다.
- **계정이 바뀔 때 비우기:** `shared/auth/accountScope.ts` `clearAccountScope()`를 auth 스토어의 `login`·`setAuth`·`applyToken`·`logout`이 부른다. 계정별로 담아 두는 것을 새로 만들면 `onAccountChange()`로 건다.
- **배지:** `encyclopedia/lib/myJobGroups.ts` `groupForJob` — 최신 검사의 직무 3가지에 든 직업(묶음 구성원 포함)이면 "내 추천 직무 '○○'의 직업이에요". 계정에 저장해 둔 추천 직업 목록은 읽지도 쓰지도 않는다(서버 칸은 남아 있다).
- 결과지 본문(`SurveyResultBody.vue`, 사본)에는 직무 구역 `id="rr-groups"`와 `scrollToGroups`만 더했다 — 보이는 글·모양은 랜딩 정본과 같다.

### 가입 핫픽스 — 비밀번호 조건 줄 · 새 버전으로 스스로 바뀌기 (2026-11-24, 운영 `v0.1.49` · API 119)
- **비밀번호 조건 줄**(`onboarding/components/PasswordRules.vue`): 가입 0단계·비밀번호 다시 정하기에서 `8자 이상 · 영문 포함 · 숫자 포함`을 입력하는 동안 보여 준다. 규칙은 `onboarding/lib/emailCode.ts`의 `passwordChecks`·`passwordError`(8~64자 + 영문 + 숫자, 72바이트) — 서버 `services/emailFlow.js`가 정본. 마지막 단계의 `weak_password`는 0단계로 돌아가 비밀번호 칸에 초점.
- **새 버전으로 바꾸기**(`shared/router/swUpdate.ts`, 연결 `createRouter.ts`, 등록 `swRegister.ts` — `virtual:pwa-register`): 새 서비스 워커가 넘겨받으면 허락한 이동에서만 그 자리에서 새 문서로 연다.
  - 허락한 목적지 `meta.swReloadTo`: `/onboarding/auth` · `/onboarding/signup`(이메일) · `/onboarding/password` · 하단 탭 뿌리(`/career-achievement` · `/career-info` · `/career-encyclopedia` · `/career-achievement/roadmap` · `/career-achievement/records` · `/mypage`)
  - 막은 출발지 `meta.noSwReload`: 검사 진행·완료, 집중·기록, 주간결산, 일정 조정, 가입·비밀번호·소셜 복귀, 진로설계 전부. **새 입력 화면 라우트를 더하면 이 표시를 붙인다.**
  - 로그인·가입 화면 앞 기다림 상한 4.5초(서비스 워커 없이 연 화면은 기다리지 않음), 1분 안에 두 번 새로 열지 않음(`lh_sw_reload`), 옛 청크 복구(`chunkReload.ts`)와 기록을 따로 둠.
  - `public/registerSW.js`를 직접 둔다 — 이미 배포된 옛 index.html이 이 파일을 부른다(플러그인은 `virtual:pwa-register`를 쓰면 만들지 않는다).
- 배경(옛 앱 화면이 가입을 막은 일)과 확인은 devlog 2026-11-24.

### 쉬어 가는 날·다 끝낸 날 '미리 하기' (2026-11-24, 운영 `v0.1.50` → `v0.1.52`)
- 진로달성 홈에서 오늘 할 일이 없는 날, 이번 주 뒤 요일의 진도 프로젝트를 오늘 미리 한다(`career-achievement/lib/pullAhead.ts`). 저장할 때 주간 일정의 그 칸을 오늘로 옮기고 `note`에 `ahead:<원래 날짜>`를 남긴다. 과정·루틴 제외, 프로젝트마다 가장 가까운 요일 하나·3개까지. 일정 저장 실패는 기기에 적어 두었다가 홈을 불러올 때 다시 시도(`lh_ahead_pending_v1`). 하단 탭 배지는 그 주 일정 기준.
- **보이는 때(v0.1.52)**: 오늘 일정에 놓인 것(진도·과정·루틴)을 모두 끝냈을 때 — 쉬어 가는 날(칸 없음) 포함. `lib/pullAhead.ts` `todayAllDone`. v0.1.50은 쉬어 가는 날로 시작한 날에만 보였다. 계정이 바뀌면 일정 저장 실패분을 비운다.

### 준비과정 공식 안내·응시료 (2026-11-23, 운영 `v0.1.48` · API 118)
- 준비과정 탭 걸음 펼침에 '공식 안내' 묶음(`PreparationResources.vue`): 기관 이름 + 무엇을 보러 가나 ↗(새 창), '응시료 ○원' + 작은 글(기준 · 내는 때 · 해마다 바뀔 수 있어요(확인 날짜)) — `3cc2681`·`3fe83fd`
- 계획 안 걸음 값(`items[].links`·`cost`)이 프로젝트 값보다 먼저, 빈 목록이면 링크 없음. 합계로 더하지 않음, 제휴 칸은 그리지 않음, 주소는 서버가 준 것만
- 진로설계 속도 고르기 '시험 날짜' 상자에 '기관 · 공고 보기 ↗'(시험 기관 링크만, 설계 중에만 따라오는 `officialLinks`)
- 서버에 칸이 없으면 예전 화면 그대로

### 이메일 가입 메일 확인 · 비밀번호 찾기 (2026-11-23, 운영 `v0.1.47` · API 115·116)
- 가입 위저드에 '메일 확인' 단계(6자리 코드, 붙여넣기·자동 채우기, 다시 보내기 1분), 비밀번호 찾기 `/onboarding/password`(메일 → 코드 → 새 비밀번호 → 끝), 로그인 화면 '비밀번호를 잊었어요' — `0b1131e`
- 서버 스위치를 따른다: `/api/auth/providers`의 `emailCode`(off·team·on)와 `check-email`의 `verify`. 꺼져 있거나 신호가 없으면 예전 화면 그대로. 찾기 링크는 on에서만
- on일 때만: 버튼 '코드 받기'와 안내 한 줄, 새 비밀번호 8자
- 워크벤치 가입 창도 같은 확인을 거친다

### 검사 결과지 '참고'(출처) 문구 (2026-11-23, 운영 `v0.1.46` · 랜딩 www `a5ef9c6`)
- 결과지 맨 아래 작은 회색 글 + PDF·이미지 '결과 활용 안내' 아래(`report/sections/SecCredit.vue`). 문구는 `survey/report/reportText.ts`의 `credit` 한 곳 — 랜딩이 정본, 앱은 사본 — `3e6c7e9`
- 앱 PDF는 4쪽이 넘칠 때만 '직업 순위 Top 5 · 활용 안내 · 참고'를 5쪽으로 내린다(`ResultReport.vue`, 찍기 전에 쪽 나누기를 기다림). 비회원 맛보기 글에서 'PDF 4쪽'의 쪽 수를 뺌 — `aa7c48c`
- 넣지 않는 곳: 랜딩 /survey 소개, 검사 시작 전 화면, 스토어·메타 태그
- 함께: 로드맵 긴 정거장 이름이 320 폭 사파리에서 넘치던 것(`.rm-stop__name` overflow-wrap) — `fbe5bc6`

### 시험일에 맞춰 계획하기 (2026-11-22, 운영 `v0.1.45`)
- 닻 규칙은 `career-design/lib/examDate.ts` 한 곳(시험 주 = 시험 전날이 든 계획 주, 당기기만, 날짜 있는 걸음 고정, 짝 앞 걸음 함께 당김·겹치지 않게). 배치 두 벌(`autoSchedule`·`rescheduleFrom`)이 같은 함수를 부른다 — `9ebd5d5`·`aa78111`
- 문구·기준선은 `lib/examDateRules.ts`(판정 세 칸: 2주 이상 전 / 시험 주 안 또는 낼 시간 ≥ 분량 80% / 그 밖)
- 화면 `cd8060b`: 속도 고르기 '시험 날짜' 묶음·'어디까지 했나요'·판정 줄, 타임라인 시험 날 표시·여유 상자, 주간결산 4단계 경고·1단계 시험 뒤 묻기(`refitStartedExam`), 홈 D-N
- 코드 검토 반영 `2a02cb8`·`de5b144`: 짝 겹침, 방식 없는 걸음 칸 감춤, 응시 나이(`minStart`)를 결산 배치에도, 짝 찾기를 서버 `STAGE_PAIRS` 꼴로 넓힘, 시트 접근성
- 시험일은 이미 있던 `methodDetail.deadline` 칸 — API·처리방침 변화 없음. '시험 직전으로 옮기기'(`examLate`)는 기기에만
- 시험일 없는 계획에서 바뀌는 것: 짝인 걸음의 뒤 걸음이 앞 걸음 끝 뒤로(새 계획·결산에서 다시 놓을 때)

### 로드맵 단계 진도 줄 (2026-11-22, 운영 `v0.1.44`)
- 로드맵 지금 주 이름표 아래 연노랑 상자: 단계 이름 · `k/n주` / 얇은 막대 / '이번 주까지 ○%쯤 가면 돼요'(k = n이면 '이 단계 마지막 주예요') — `0dd0dc8`
- `career-achievement/lib/planBoard.ts` `phaseProgress(title, isPeriod)`(주차 이름 '단계 이름 (k/n)'에서 계산, 정규식은 `examPace.ts`의 `PART`를 같이 씀) · `PHASE_LINE_MIN_WEEKS = 5` · `roadmapStops`가 진도 프로젝트의 주 이름도 넘김
- 과정·루틴·이름이 그 꼴이 아닌 프로젝트·5주 미만 단계는 숨김. 달력 주 기준(압박 문구·빨강 없음). 홈·주간결산에는 넣지 않음
- 이미 세운 계획에도 나온다(서버가 주차 이름을 저장). 자료(API 114)를 고치기 전에 세운 계획은 옛 단계 이름으로 보인다
- 알려진 것: WebKit 320폭에서 긴 정거장 이름이 7px 넘침(이 줄과 무관)

### 소개 화면 6쪽 (2026-11-22, 운영 `v0.1.43`)
- `/onboarding/intro` 4쪽 → 6쪽 — `830ff33`. `introSlides.ts`: 그림 키 `review`·`roadmap`, 색 상자 `o`(살구)·`s`(청록), 단계 이름 '한 주 돌아보기'·'성장 기록'
- `IntroArt.vue`: 2쪽 연봉·만족도 빼고 주요업무·업무수행능력·흥미 + '나의 추천 진로에 있어요' 배지 / 4쪽 실제 홈 모양(방법·루틴 아이콘, 완료 1개, 이번 주 목표 칸) / 5쪽 주간결산(성과·끝낸 항목·한 줄 메모 — 세 단계를 한 장에 모은 예시, 노란 바는 `REVIEW_BAR` 한 곳) / 6쪽 로드맵
- 제목: 3쪽 '목표 직업까지 가는 과정을 / 순서대로 보여 드려요', 5쪽 '스스로 피드백하며 / 한 주를 돌아봐요', 6쪽 '하루하루가 쌓여 / 달라진 나를 만들어요'. 마지막 버튼 '확인했어요'는 6쪽
- 작은 폰(320×568)은 지금 방식 그대로(넘치면 그림만 줄이기), 진행 점 6개 — 크롬·WebKit 확인

### 루틴 리뉴얼 — 반복 연습을 루틴에서 (2026-11-22, 운영 `v0.1.42` · API 113)
- 진로설계 ④ 루틴: 예시 계획의 반복 연습 프로젝트(라이브러리 `projects[ref].routine`)를 '제안' 카드로. 자동으로 넣지 않고 '넣기'를 누를 때만 그 프로젝트를 주 1회 기록 재기·점검으로 줄인다(주 수 그대로). 계획 만드는 중에 빼면 되돌린다 — `a5f39ef`
- 루틴 작성(`CareerDesignRoutineWritePage`): 종류(target·level·keep) · 함께 할 프로젝트 · 요일 · 1회 시간 · 바쁜 날 최소 · 주 1회 기록 단위(분:초·횟수·거리 m/cm·무게 kg·푼 수/전체·숫자·녹음·영상) · 과정 다니는 날에도 하기 · 안전 문구(몸·목·시작, 여러 개). 알림 칸 없앰, 버튼 '저장하기'
- 일정(`useWeeklySchedule`): 붙은 루틴은 그 프로젝트가 놓인 주에만, 쉬는 주·끝낸 날·과정 다니는 날 빼기. 목을 쓰는 루틴은 겹치는 주에 먼저 시작한 프로젝트 것만
- 홈 `RoutineMeasureCard`(이번 주 기록 재기, 지난주 값) · `RoutineEndSheet`(붙은 프로젝트가 끝나면 감 유지/끝내기) · 주간결산 `RoutineReviewCard`(N번 중 M번·추이·2주 연속 절반 미만이면 조정 제안)
- 속도: 붙은 루틴은 그 프로젝트 시간으로, 붙지 않은 루틴은 예산에서 먼저 뺀다. 루틴 색 하나(파랑, `ui-repeat`)
- 진로상담·법률 검토 반영 — `1eff8cc`(체력 단위 고르기, 코딩 '푼 수 / 전체', 갈래별 제안, 건강 수치 말고 연습 기록 안내)
- 옛 API(새 칸 없음)에서도 그대로 돈다 — 제안·기록 카드는 새 칸이 있을 때만
- 알려진 한계: 저장 뒤 '수정'에서 루틴을 빼면 줄인 프로젝트가 원래대로 돌아오지 않는다(줄이기 전 값을 서버에 두지 않음)

### 진로계획 전 탈퇴 길 (2026-11-21, 운영 `v0.1.41`)
- `MainBeforePage` 헤더 '로그아웃'(11-17 핫픽스) → '내 계정'(`ui-avatar`) → `/mypage`. 브라우저 confirm 로그아웃 없앰 — 로그아웃은 마이페이지 ConfirmSheet — `88ba8ae`
- `MyPage` 계획 전(`achievementStore.hasActivePlan` false, draft 포함): '‹ 내 계정'(→ `/main/before`), '완료 기록' 숫자 칸·'주간 일정 조정' 숨김(숫자 2칸), 하단 메뉴는 BottomNav가 원래 숨김. 계획 유무를 읽기 전엔 '불러오는 중'
- 마이페이지 검사 카드 '약 10분' → '약 20분'(`58873bc`)

### 진로달성·탈퇴 다듬기 · 먼저 거치는 직업 안내 · 가입 화면 둘러보기 토글 (2026-11-21, 운영 `v0.1.40`)
- 가입 화면(`/onboarding/auth`) '가입 전에 둘러봐도 돼요'를 접고 펴는 토글로(기본 접힘, `aria-expanded`·`aria-controls`) — `c9632ed`
- 진로달성·탈퇴 다듬기(QA 11-19, 시안 정할 것 1~8 권장) — `000a70d`
  - 집중 마침: '일찍 끝냈어요', 1분 미만은 초(`focusBadge`), 목표 절반 미만이면 '목표 15분 중 14초 집중했어요'(`focusGap`)
  - 기록 작성: 집중을 거쳐 오면 '목표 · N분'(주소 `goal`), 로그 1분 미만은 '1분 미만'(`logMinutesLabel`)
  - 주간 일정: 끝낸 칸 흐리게 + '✓ 완료'(✕·옮기기 숨김), 버튼 '저장하기', 분류 색은 `CATEGORY_META` / 홈 '할 일 1/3'
  - 저장 알림 '기록을 저장했어요' 2초(`useAppToast`, `role=status`) · 로드맵 '이번 주 · 8주차' + '프로젝트 2주째'(`roadmapWeekLabel`)
  - 탈퇴: 지우는 목록에 계정 정보·내 진로상황·주간결산, 탈퇴 뒤 가입 첫 화면에 '탈퇴했어요' 띠(`shared/auth/farewell.ts`)
  - 큰 숫자 + 작은 단위 간격(오너): 집중 큰 원 0→10px, 목표 시간 2→6px, 주간결산·로드맵 %, 결과지 매칭도 % 0.2em(`52ece50`, 랜딩 정본 `24f05f1` 먼저)
- 먼저 거치는 직업 안내(시안 정할 것 9~13 권장) — `06218ee`·`623feaf`
  - 진로계획 세우기: 경력직 목표면 맨 위 '이 직업은 ○○를 거쳐서 가요'(API `reality.shortName`) + 먼저 거치는 직업 버튼 → `?via=코드`로 그 직업 예시 계획('목표 진로 · ○○' 띠, 돌아가기). 목표 직업 자신의 계획은 '○○이 된 뒤의 계획'으로 접음. 계획의 `targetJob`은 먼저 거치는 직업, 진로백과 목표 진로는 그대로. 버튼은 `push`라 휴대폰 뒤로 가기로 돌아옴
  - 진로백과 준비과정 탭 같은 말. 판사는 '법조 경력 5년 이상' 한 줄(법원조직법 제42조제2항) · 직업 관문 판사 글 10년→5년 정정

### 진로백과 메인 섹션 순서 (2026-11-21, 운영 `v0.1.39`)
- 진로백과 메인: 검색창 → **분류로 찾기** → 진로 둘러보기 → 나의 추천 진로(비회원은 '나에게 맞는 직업 찾기'). 분류로 찾기를 둘러보기 위로 올렸다(오너, `3b5e685`)

### 소개 4쪽 · 환영 화면 · 분류로 찾기 3차 · 기능 스위치 정리 (2026-11-20, 운영 `v0.1.37`·`v0.1.38`)
- 가입 뒤 소개 4쪽(자기 이해 · 직업 탐색 · 진로 계획 · 진로 실현, 코드로 그린 예시 그림 + '예시 화면이에요', 건너뛰기 없음, 마지막 버튼 '확인했어요', 동작 줄이기면 움직이지 않음). '5가지 검사' 사실 오류를 '3개 파트, 약 20분 검사'로 고쳤다(`v0.1.37` `ece66ec`)
- 환영 화면 설명: '첫걸음은 나를 아는 것부터예요' + '먼저 자기이해 검사부터 · 약 20분'
- 분류로 찾기 3차: 개수 줄 '세 조건을 모두 갖춘 직업 N개', 바로가기 탭 이름·'N개 더', 묶음 이름표 줄, 비회원 연봉 '가입하면 보여요', 흐린 보기 안내, '바깥 일' → '근무 장소' 칸(API 111). 직업 상세에서 뒤로 오면 읽던 자리
- 운영에서 켜진 기능 스위치 4개(guestEntry·jobBrowse·focusPause·browsePolish2)를 지웠다 — 켜진 동작만 남음. 남은 스위치는 community·career(꺼짐 고정)
- `v0.1.38`: 소개 4쪽을 작은 폰(320×568)에서도 한 화면에 맞춤(`ccaab17`, 높이 700px 이하에서 글·여백 줄이고 그림 최대 0.5배)

### 진로백과 핫픽스 · 분류로 찾기 2차 · '되는 길' 검토 전 줄 (2026-11-19, 운영 `v0.1.34`·`v0.1.35`)
- 진로백과 핫픽스(`v0.1.34` `e2fa09d`): 항목 설명은 누른 칸만 열린다(펼침 상태를 카드마다 따로 기억). 관련 직업은 API 108의 `jobCode`가 있으면 링크로 그린다. 직업 상세에서 다른 직업 상세로 가면 내용을 새로 불러온다.
- 분류로 찾기 2차(`v0.1.34`): 조건 칩에 탭 이름과 '또는', '하나만 빼고 맞아요' 카드의 '안 맞아요' 줄(API 107 `missing.parts`·`noData`)과 붙는 묶음 제목
  - 가입 화면 '가입 전에 둘러봐도 돼요'와 진로백과 홈 아래 탭은 `features.browsePolish2`(`VITE_BROWSE_POLISH2`)로 스테이징 먼저 켰고, 운영은 `v0.1.36`(2026-11-19, 오너 '바로 켜자', 번들 `browsePolish2:!0`)부터 켰다. 같은 날 오너가 '내부 점검 끝, 그냥 적용' — 운영에서 켜진 스위치 4개(guestEntry·jobBrowse·focusPause·browsePolish2)는 `v0.1.37`(2026-11-20)에서 코드와 배포 설정에서 지웠다
- '되는 길'(`v0.1.35` `15149f1`): 검토 전 초안 줄을 보이고, caution·근거 문구를 낮췄다
- 일자리 전망: 공식 칸 이름을 `official.subjectName` 한 줄로 보인다(API 110, `v0.1.35`)
- 안 쓰는 진로설계 더미 `DUMMY_PLANS`를 지웠다(`v0.1.34`)

### 준비과정 '학위를 따는 다른 길' · 분류로 찾기 다듬기 · 집중모드 멈춤 (2026-11-19, 운영 `v0.1.32`)
- 준비과정 탭 지원 자격 아래에 '학위를 따는 다른 길' 상자를 둔다(`plan.degreeRoutes`·`degreeRouteItems`, 돼요 / 안 돼요 / 조건 있어요, '검토 전'). 칸이 없는 옛 서버면 그리지 않는다.
  - 내 진로상황: `replacesCollege` 과정(학점은행 전문학사)은 대학생·졸업자면 빼고, 겹쳐 있던 과목 이수는 따로 센다(2026-11-19 `fedbe07`, 운영 `v0.1.33` — API 106 자료보다 먼저 나감)
- 분류로 찾기
  - '바깥 일 빼기' 보기, 조건 3개 한도 안내 한 줄을 더했다.
  - 보던 자리(펼친 수·묶음별 펼친 수·스크롤)를 `lib/browsePosition.ts`(sessionStorage, 30분)로 지킨다. '더 보기'는 주소에 쓰지 않는다.
- 공용 아래 시트 `shared/components/ConfirmSheet.vue`: 지금은 로그아웃에만 쓴다. 기본 confirm 16곳이 남아 있다.
- 비회원 직업 상세는 흐린 숫자를 자리표시와 `aria-hidden`으로 그린다.
- 뒤로 버튼 접근성 이름은 '뒤로'로 쓴다.
- 집중모드 멈춤·취소(`features.focusPause` = `VITE_FOCUS_PAUSE`)
  - 운영 `v0.1.33`(2026-11-19)부터 켰다(deploy-app `VITE_FOCUS_PAUSE=1`, 번들 `focusPause:!0`).
  - 멈춘 집중은 기기에만 남긴다(localStorage `lh_focus_sessions_v1`, 다음 날까지).
  - 홈 '잠시 멈춤 · 이어 하기', 같은 시트 안에서 취소를 한 번 더 묻기, 뒤로 가기 = 멈춤
- 집중모드 다시 집중 시간 더하기(2026-11-19 `2bfc733`, 운영 `v0.1.33`): 이미 완료한 일을 다시 집중해 저장하면 앞 기록 시간에 더한다(`lib/focusSession.ts` `combinedElapsed`·`recordTimeLabel`, '42분(이번 12분)')

### 직업 상세 '일자리 전망' 개편 (2026-11-19, 운영 `v0.1.31`)
- 옛 전망 글(2016년 무렵)은 그리지 않는다. 전문가 전망 칸 = 판정 한 단어 칩 + '앞으로 10년 동안 일자리가 … 것으로 봐요' + 출처 + 원문 링크(워크피디아 / 한국고용정보원 누리집 — 주소로 이름을 고름 `lib/outlook.ts` `outlookLinkLabel`)
- 묶음 판정이면 '○○로 묶인 N개 직업을 함께 다룬 전망이에요', 공식 전망이 없으면 '이 직업만 다룬 공식 전망은 아직 없어요' + 비슷한 직업 칩, 공채 직업은 '뽑는 인원은 해마다 채용 공고로 정해져요'
- 라이트하우스 자체 조사(사실 + 출처)는 공식 판정 아래 점선으로, '라이트하우스가 정리한 내용이에요 · 검토 전'
- 막대는 '일하는 사람들의 생각 · 2025년 조사' + 30명 단서, 연봉에 '일하는 사람들이 답한 값' 단서, 개요 탭 맨 아래 출처 줄(공공누리 제4유형)

### 직업 만족도 · 나의 추천 진로 머리글 (2026-11-17, 운영 `v0.1.30`)
- 만족도는 점수 그대로 'n%'(예전 '상위 (100 − 값)%'는 틀린 계산) — 개요 탭·검사 결과 직업 카드
- 나의 추천 진로: 'AI 맞춤 추천'·'딱 맞는' → '자기이해 검사 결과 · 검사 결과와 가까운 직업이에요', 'T2 기반' 배지 제거, 직업 상세 '나의 추천 진로에 있어요'

### 기간 두 칸 · 큰 시험 분량 (2026-11-17, 운영 `v0.1.28` + API 배포 95)
- 준비과정 탭 맨 위 두 칸(스스로 준비·과정) — `encyclopedia/lib/preparation.ts` `sumParts`(서버 totals 와 같은 규칙, 앱이 직접 셈). 큰 시험이 있으면 '하루 8시간 / 하루 3시간' 두 줄
- 큰 시험 걸음: 분량·두 줄·합격자 수치(잰 걸음에만, 출처 줄 — 보도 제목은 그리지 않음)
- 진로설계 템플릿 카드 두 칸
- 속도 고르기(`career-design/lib/examPace.ts`): 고른 주당 시간 = 시험 공부 시간, 나란히(alongside) 짝은 합쳐 기간을 정하고 시간을 나눔, 기본 속도는 큰 시험이 든 계획에만(내 진로상황 — 미리 골랐으면 표시), 응시 나이(자료 `minAge`, 실제로 밀릴 때만 안내), 1차 합격 효력 줄(자료 `firstPassRounds`)
- 주간결산 속도 바꾸기(`usePlanPace.rescheduleFrom`): 남은 시험 분량을 지금 주당 시간으로 다시 셈(같은 속도면 그대로), 올인은 저장된 하루 시간
- 고치기 화면에서 기간·시간을 바꾸면 분량 연결을 끊음. 이미 만든 계획은 그대로
- 순서: 앱 태그를 먼저 내고 API 를 올렸다(새 앱은 옛 자료에서도 안전, 반대면 옛 앱이 새 자료를 받는 틈)

### '이미 해 둔 것' 짝 처리 (2026-11-17, `cc481b8` · 운영 `v0.1.28`)
- `career-design/lib/situation.ts`: 자격을 해 뒀으면 짝인 필기·1차도 빼기(id 꼬리 규칙), 앞 걸음 이름에 자격 이름, 옛 저장값 별칭 11개
- 2026-11-17 `8788984`(운영 `v0.1.29`): 자격을 해 뒀으면 짝인 법정 연수 걸음(`<자격 id>-training`)도 빼기 — 자료 반영분(필기→면접·법정 교육 떼기, API 배포 96)과 짝

### 가입 흐름 다듬기 (2026-11-17, `d7267ea` · 운영 `v0.1.28`)
- `OAuthReturnPage.vue`: `?error=` 복귀라도 로그인돼 있으면 앱으로(연결 문제면 연결 문구, 로그인 유지)
- `SignupWizardPage.vue` + `onboarding/lib/signupWizard.ts`: 입력 임시 보관(이 탭 sessionStorage, 1시간, 비밀번호·동의 제외), 가입 마친 계정·로그인된 채 이메일 위저드 → 앱, 위저드 모드가 바뀌는 이동은 새로 불러옴

### 핫픽스 — 아이폰 사파리 화면 넘김 멈춤 · 진로 여정 시작 로그아웃 · 검사 '이전' (2026-11-17, 운영 `v0.1.27`)
- `shared/router/chunkReload.ts`·`createRouter.ts`: 화면 파일이 실패하면 같은 화면 안에서 다시 받고 한 번 더(`retryChunk`, 모든 lazy 라우트) → 새로고침 → 앱 캐시 비우기 → 멈춤. 사파리 MIME 문구 인식
- `MainBeforePage.vue`: 머리 오른쪽 로그아웃(마이페이지와 같은 확인)
- `SelfUnderstandingTestPage.vue`: 첫 페이지 '이전'은 바로 앞이 선택 화면이면 뒤로, 아니면 바꿔치기
- 배포 워크플로(`deploy-app`·`deploy-test`): 새 파일 먼저 → 시작 파일 나중(no-cache) · assets/ 는 지우지 않음
- 운영 태그는 release 브랜치(v0.1.26 + 핫픽스)에서 냈다 — main 의 '과정'은 아직 스테이징

### 내 진로상황 — 진로계획 개인화 단계 (2026-11-16, `b3339a8` · 운영 `v0.1.26`)
- (v0.1.25 에 넣었던 날짜 스위치 `careerSituationOpen` 은 같은 날 오너 지시로 `8634c26` 에서 되돌림 — 운영도 바로 열림)
- 흐름: 진로계획 세우기(`CareerDesignPage.goToTemplates`) → `/career-design/situation`(`CareerDesignSituationPage`) → 템플릿. 목표 직업에 예시 진로설계가 있을 때만. 건너뛰기 = `/career-design/templates?situation=skip`(지금처럼 비전공·전공 플랜)
- 질문 부품 `CareerSituationForm.vue`(단계·마이페이지 공용) + `CareerRecordsEditor.vue`(경력·성과). 상태 `composables/useCareerProfile.ts`(모듈에 하나, 계정 토큰이 바뀌면 다시 불러옴), API `careerProfile.api.ts`
- 계산 `lib/situation.ts` — `applySituation`(뺀 것·줄인 것과 이유, 과정 중 표시 재계산), `haveCandidates`·`haveLabelOf`·`haveKey`(보편 `cp.번호`·전용 `계획코드:p.번호`)·`isHad`(메모가 자격 이름이면 이름까지), `asksRelated`, `situationSentence`. 테스트 `situation.spec.ts`
- 템플릿: `buildSituationTemplate`(stage `mine`) — 펼친 채로 '내 상황이라 바뀐 것', 아래 '처음부터 전부 보기'. `buildPlanTemplates(prep, track, has)` 는 이제 내 진로상황의 has 목록을 받는다(자격·면허·어학·근무 경험 모두 '이미 있어요' 대상, 누르면 내 진로상황에도 저장)
- 마이페이지: '내 검사' 위 요약 카드(`AchievementMy.scss` `.mp-situ`), `/mypage/career-situation`(`MyCareerSituationPage`) 고치기·지우기
- ⚠️ 경력·성과는 계획에 반영하지 않는다(포트폴리오용, 오너 결정). 라이트하우스 안에서 이미 끝낸 프로젝트는 사용자가 설계 과정에서 직접 고친다(오너 결정 — 자동 채우기 없음)

### 프로젝트 종류 '과정' — 진도(기본)·과정(특별) (2026-11-16, `1b188ad` · 운영 `v0.1.28`(2026-11-17))
- 진로설계 검토 정할 것 1번 결정: 과정 = 정해진 곳에 다니는 기간(학교·실습·근무·수련·법정 교육). 진도는 꼬리표 없음, 과정만 꼬리표(`career-design/components/PeriodTag.vue`, 아이콘 `kind-period`). 훈련 종류는 두지 않음(반복 연습은 이후 '루틴 리뉴얼')
- 규칙 정본 `career-design/lib/period.ts`(테스트 `period.spec.ts`): 과정 커리큘럼 = 주마다 title 이 '오늘 할 일' 이름(라이브러리 단계 제목), items 없음, 점검 주에만 `checks`(첫 단계 4주 이하면 그 끝 · 26주 이하 과정은 가장 긴 단계 가운데 · 더 길면 26주마다 · 마지막 주). '근무 6/12주' 표시, 일정 바꾸기 `applyPeriodChange`(끝나는 주 ±·잠시 쉬어요 = `pause` 주 끼우기·요일·그만뒀어요 = `stoppedAt` + 자르기)
- 자동 배치·속도 재배치(`usePlanTimeline.autoSchedule`·`usePlanPace.rescheduleFrom`): 주 15시간 이상인 과정만 문이 된다 — 과정은 앞이 다 끝난 뒤, 뒤 프로젝트는 과정이 끝난 뒤(과정 중에 하는 것 예외). 2026-11-17(v0.1.28)부터 가벼운 과정(주 15시간 미만)은 앞 걸음과 나란히 시작할 수 있고, 그 시간도 고른 속도 예산에 센다. 뒤 걸음은 그 과정이 끝난 뒤에 놓는다(순서 유지). 과정 없는 계획은 배치 그대로
- 진로달성: 오늘 할 일의 과정 줄 = 루틴처럼 '완료' 한 번(`toggleProject`, 집중모드 없음), 이번 주 목표 = 다닌 날 n/m일, 쉬는 주엔 일정 안 생김(`generateItemsForWeek`), 로드맵 꼬리표·그 주 이름·'그만둠', 진행률(%)에는 저절로 빠짐(항목이 없어서)
- 주간결산 3단계(`PeriodReviewCard.vue`, `useWeekReview` periodCards·periodDrafts·periodChanges): 진행 중인 과정마다 카드 — 점검(점검 주 + 지난주에 못 한 것 한 번 더) · 일정 그대로/바뀌었어요 · 바뀌면 한 줄 미리보기(끝 주차·옮겨지는 프로젝트·완료 예정). 마칠 때 과정 PUT → 타임라인 → 계획(완료 예정) → 결산 기록(`periodChecks`·`periodChanges`). 템포 안내에 '과정은 그대로', 속도 짐작에서 과정 뺌
- ⚠️ 이미 만든 계획(과정 표시 없음)은 그대로 진도처럼 보인다 — 새로 세우는 계획부터. 진도의 주차별 다시 쓰기(할 일 수 = 주당 횟수)는 자료 작업으로 남음
- 등록 화면(`b642d6c`·`b7a957d`, 등록 시안 정할 것 1~7 결정): 첫 화면 맨 위 '프로젝트 종류'(진도·과정, 기본 진도) — 과정이면 다니는 요일·하루 다니는 시간(1~10시간, 30분, 진도 범위 값이면 4시간으로)·다니는 기간(빠른 선택 1개월·3개월·6개월·1년·4년)·완료 기준, 다음 → 새 화면 `/career-design/project/period` '다니는 방식'(미리보기·단계 이름/기간/점검 3개·시작 준비/마무리 주 넣기·단계 추가/지우기·점검 주 자동). 예시 계획 과정은 단계 그대로(`phasesFromCurriculum`), 쉬는 주는 저장 때 같은 주차에 다시(`rebuildPeriodCurriculum`). 고칠 때 종류 바꾸기(진도→과정 확인 후 할 일 비움, 과정→진도 `period:false`). 진행 방식별 기본 이름·점검 `PERIOD_DEFAULTS`(11-16 오너 확정 — 4주 넘는 새 과정은 마무리 1주 '정리' 기본, `defaultPeriodPhases`, `4169414`). `resetDraftProject` 가 과정·학교 과정 표시를 지우게 고침(새 프로젝트에 따라붙던 빈틈)

### 진로계획 라이브러리 연결 — 준비과정 탭 · 템플릿 · 도우미 추천 (2026-11-15, `30d3dcc`·`61fa99b` · 2026-11-16 운영 `v0.1.25`)
- 자료: `GET /api/job/:jobCode/preparation`(API 운영 반영). 타입 `JobPreparation`(types/encyclopedia.ts), 계산 `modules/encyclopedia/lib/preparation.ts`(길 고르기·기간 표시, 테스트)
- **준비과정 탭**(`PreparationTab.vue` + `PreparationNotes.vue`): (카드 밖 맨 위) 요약 → 꼭 거쳐야 하는 것 → 갈래 단추 → 분량 → 번호를 세로줄로 이은 걸음(펼치면 주차별 할 일·법령 대조·주의) → (맨 밑) '준비과정 · 예시' 안내. 서버가 준 순서를 그대로 그린다
  - 2026-11-15 수정(`da60d1b`): 요약을 카드 밖 맨 위로(말투는 자료에서 해요체로 온다), 예시 안내를 맨 밑으로, 갈래 안내 글 삭제
  - 전공자 전환 단추는 두지 않았다 — 전공자가 건너뛰는 항목이 길마다 한두 개라 '전공자는 생략' 표시 + 분량에 전공자 기준 한 줄로 충분
  - 진행 방식 '기타'는 적지 않고, 세부 유형(국가기술자격·어학 성적…)은 자격·채용 절차 프로젝트에만 적는다
  - 영역 색·라벨은 `career-achievement/lib/planBoard.ts` 의 `CATEGORY_META`(표를 또 복제하지 않음)
- **템플릿**(`CareerDesignTemplatesPage.vue`, `usePlanTemplates.ts`): 목표 진로가 직업 코드면 그 직업의 계획으로 플랜을 만든다 — 갈래 단추, 비전공/전공(차이가 없으면 기본 하나), 전공자라서 뺀 것, 지원하는 곳에 따라 더하는 것
- **직업마다 제 갈래만**(2026-11-15, `8c195ed`): API 가 그 직업이 보여 줄 갈래만 준다 — 하나뿐이면 단추도, 걸음의 갈래 이름표도 그리지 않는다. 템플릿·도우미의 이름은 `prep.displayName`(판사 플랜). `prep.shared` 는 대표 직업의 계획을 통째로 빌려 보는 직업만 true
- **프로젝트 길이 제한 없음**(2026-11-15 오너 결정, `da60d1b`): 한 프로젝트 최대 52주(`MAX_WEEKS`)와 타임라인 범위 최대 104주(`PROVISIONAL_MAX_WEEKS`)를 없앴다. 로스쿨(108주)·법조 경력(254주)도 그대로 담긴다. 프로젝트 작성 화면의 기간은 여전히 +/− 단추라 긴 기간을 손으로 만들기는 번거롭다
- **도우미 추천**(`CdHelperSuggest.vue`, `useHelperExamples.ts`): 같은 직업·같은 갈래의 프로젝트를 영역별로. 새 계획은 `draftPlan.targetJobCode`, 고치는 계획은 목표 진로와 이름이 같을 때 그 코드
- `draftPlan.targetJobCode`·`templateTrack`(로컬만). 첫 단계의 '이전'이 템플릿으로 돌아가는 기준도 `targetJobCode`
- 지운 것: `data/helperExamples.mock.ts`·`data/planStages.mock.ts`(시범 5직업 더미), `useEncyclopedia.loadPreparations`(쓰이지 않던 옛 불러오기)
- ⚠️ 라이브러리의 프로젝트에는 책·강의 이름 같은 방식 세부 값이 없다 → 담은 프로젝트를 고치려고 열면 필수 칸(책 이름 등)을 채워야 저장된다
- ⚠️ 인턴·수련처럼 하루 8시간짜리 프로젝트가 속도 계산(주 N시간)에 그대로 들어간다 — 배치는 되지만 기간이 길게 나올 수 있다(미검토). 2026-11-16 부터 학교를 다니면서 하는 것(`during`)은 과정 기간 안에 겹쳐 놓는다
- **2026-11-16 진로설계 검토 반영**(`ece7c22`·`a21633d` · 2026-11-16 운영 `v0.1.25`)
  - 준비과정 탭: '모두 약 X 분량' → '차례로 하면 약 X'(+ 학교·수련 과정이 든 길은 그 기간 한 줄), 걸음 표시 '정해진 과정'·'과정 중에'·'이미 있으면 생략', 맨 위 '경력을 쌓은 뒤에 가는 직업이에요'(먼저 거치는 직업 링크)·'대부분 일찍 시작하는 길이에요'·'지원 자격을 먼저 확인해요'(출처 함께)
  - 계산 `lib/preparation.ts` `sumWeeks` — 서버 totals 와 같은 규칙(선택 제외, 과정 중 걸음은 과정이 들어 있으면 빼기). 템플릿도 이것으로(`PlanTemplate.weeks`·`courseWeeks`, 예전 `months`(÷2 어림) 삭제)
  - 템플릿 '이미 있어요'(mayHave 프로젝트만) → 플랜·기간에서 빼고 '다시 넣기'. 갈래를 바꿔도 유지
  - 자동 배치 `autoSchedule`: 과정(`course`) 뒤의 과정 중 프로젝트(`during`)는 과정이 끝나는 주에 맞춰 차례로 겹쳐 놓는다(예산·순서 규칙 밖). `rescheduleFrom` 도 과정을 따라 옮긴다. `duringOwners` = 순서에서 바로 앞의 과정이 주인
  - 요일 `pickDays(count, recent)`: 앞 프로젝트와 겹치지 않게(주 5회 이상은 기본 요일, 일요일은 비움). 템플릿·도우미 추천이 쓴다
  - 완료 기준: 자격요건 + 기타 = '스스로 정한 기준을 채우면 완료'(자기소개서·면접 준비가 자격요건으로 옮겨 와서). 속도 화면 기간은 2년이 넘으면 '약 5년 2개월'

### 진로백과 개요 탭 — 고용24 신규 섹션 (2026-09-28 `402037b`, 같은 날 운영 `v0.1.13`)

직업 데이터가 고용24 공식 API 전량으로 바뀌면서 개요 탭에 4개 섹션이 추가됐다(`402037b`).

| 섹션 | 비고 |
|---|---|
| 되는 길 | `way` |
| 이 일을 하는 사람들 | 학력·전공·성별 비율 |
| 일자리 전망 | 공식 판정 한 단어 + 출처·링크, 자체 조사 사실, 일하는 사람들의 생각(5구간) — 2026-11-19 개편 |
| 관련 직업 | `TOP_N = 3` 으로 제한 |

⚠️ 상세를 여러 직업이 **공유하는 85건**(`dataSource: work24-shared`)에는 안내 배너가 붙는다.

⚠️ 타입 수정 동반: `relatedMajors` 가 `string[]` 이 아니라 `RelatedMajor[]` 였다.
   `RatioItem` · `ProspectBucket` · `JobWork24` · `dataSource` · `sharedWith` 신설.

### 회원 탈퇴 UI (2026-10-05, `ba1c4ce`, 운영 **`v0.1.16`**)

`DELETE /api/user` 는 2026-09-25 부터 하드 삭제인데 **앱에 화면이 없었다** —
처리방침에 '파기'를 명시해놓고 탈퇴할 길이 없었다.

`/mypage` 맨 아래 '계정' 섹션(밑줄 링크, 빨간 버튼 아님 — 오조작 유도 방지).
`AccountDeleteSheet.vue` 가 **두 단계**로 확인한다: 지워지는 항목 나열 + **'삭제' 직접 입력**.

⚠️ **실패 시 토큰을 지우지 않는다** — 지우면 계정은 남았는데 로그아웃돼 재시도 길이 막힌다.
⚠️ 성공 시 `logout()` → `router.replace('/onboarding')`. **`push` 가 아니라 `replace`** 다
   (뒤로가기로 지워진 계정 화면에 돌아오면 안 된다).
✅ R5 가드 루프 없음 — 분기는 `/onboarding/auth` 에서만 돌고 토큰 없으면 `'pass'`.

🚨 **(사람) 테스트 계정으로 실제 탈퇴 왕복 필요.** 라이브에서 돌리면 진짜 계정이 지워진다.

---

### 항목 설명문 툴팁 (2026-10-05, `a4a180f`, 운영 **`v0.1.16`**)

진로백과 개요 탭 속성 칩을 누르면 설명이 펼쳐진다. 한 번에 하나.
설명문은 **이미 `reference_data.career_attributes` 에 202건 있었다**(definition 누락 0).

⚠️ 직업 상세 응답에는 `code`·`name` 만 있다. 직업마다 설명문을 실으면 **직업 1건당
   항목이 ~190개**라 응답이 불어난다 → `shared/composables/useCareerAttributes.ts` 가
   `GET /api/reference/career-attributes`(공개, 42KB/gzip ~10KB)를 **한 번만** 받아 캐시한다
   (모듈 스코프 + inflight 공유). 실패하면 조용히 넘긴다 — 보조 정보다.
⚠️ 칩이 `li` → **`button`**. 같은 코드가 '직업내'·'직업간' 두 블록에 동시에 나올 수 있어
   설명은 **블록별로** 판정해 그린다(안 하면 어느 칩을 눌렀는지 알 수 없다).

---

### 묶음 직업 선택 (2026-10-05, `33d0e73` → **`v0.1.15`**)

서버가 추천 목록에서 **묶음 직업을 한 자리로 접는다**(전문의 13종 → '전문의사').
`title`=그룹명 / `members`=세부 직업.

FE 가 `members` 를 무시하면 **누른 이름과 열린 화면 제목이 달라진다**
(목록 "초·중·고등학교 교장 및 교감" → 상세 "초등학교 교장 및 교감").
→ `shared/components/JobGroupPicker.vue` — `members` 2개 이상이면 선택 시트.
  적용: `EncyclopediaRecommendedPage`(2리스트) · `SurveyResultBody`(종합 추천).
  부모는 **최종 jobCode 만** 받으므로 변경 없음. 카드에 `유사 N개` 배지.

ℹ️ 데이터 오염은 없다 — 북마크·목표진로는 **상세 화면에서만** 일어나고 거기엔 항상
   구체적 개별 직업이 로드된다. 추천 목록엔 그 버튼이 없다.

빌드 해시 `index-DqvY_Z-e.js` / `JobGroupPicker-mCdxnLXI.js` /
`EncyclopediaRecommendedPage-_0eSfFFa.js` (v0.1.14 = `index-Cj3Tq3Vy.js`).
스테이징에서 `JobGroupPicker-mCdxnLXI.js` HTTP 200 확인.

⚠️ **선택 시트의 실제 화면은 확인하지 못했다** — 추천 페이지는 로그인 + 검사 결과가 필요하다.
   **(사람) `유사 N개` 배지가 붙은 항목을 눌러 시트가 뜨는지 확인할 것.**

ℹ️ 이 태그는 **서버와의 어긋남을 메우는 것**이다. 서버는 10-05 부터 그룹을 접어 보내는데
   `v0.1.14` 는 `members` 를 몰라서 목록 이름과 상세 제목이 달라진 상태였다.

---

✅ **`v0.1.14` (2026-10-05)** — `jobNm` 이 자기 이름과 같은 6건(간호사·항공기조종사 등)에
   "아래 정보는 **간호사** 기준이에요" 라는 빈 배너가 뜨던 것 수정. `showSharedNotice` 조건 추가.
   Deploy PROD run 37255560008 success / 라이브 `index-Cj3Tq3Vy.js`.

✅ **`v0.1.13` 으로 프로덕션 반영 완료(2026-09-28).** run 36394129209 success.
   실측: 메인청크 `index-Dh7WXHnz.js`, 진로백과 청크에 '되는 길'·'이 일을 하는 사람들'·
   '일자리 전망'·'준비과정 예시' 4종 모두 존재.

---

## 2026-05-28 업데이트 — 주간리뷰 사전작업: reviewDay + WeeklySchedule 데이터 레이어 + 진입 팝업

### 배경
반년~1년 단위 진로계획은 그대로 흘러가지 않음. 매주 한 번씩 한 주를 돌아보고 다음 주 일정을 재배치하는 주간리뷰가 필요.
이 과정에서 진로계획 본체를 매번 mutate 하면 DB 가 흔들리므로, 본체는 **러프 마스터**로 두고 매주의 확정된 일정만 `WeeklySchedule` 컬렉션에 저장하는 모델로 전환 중.

### Phase 1 — 데이터 레이어
- **CareerPlan.reviewDay** 필드 추가 (FE/BE) + ReviewDay 입력 페이지 신설 (`/career-design/plan/review-day`)
- **WeeklySchedule REST API** 5종 (BE — db-api 문서 참조)
- **useWeeklySchedule 컴포저블** (FE): WeeklySchedule/WeeklyScheduleItem 타입 + fetch/create/update/delete + itemsByDate 헬퍼

### 흐름 / UI 정비
- 진로계획 작성 흐름 확장: PlanWrite → Projects → Complete → Routines → **ReviewDay (신규)** → Result
- 5개 작성/수정 페이지 푸터를 "이전으로 / 다음으로" 2버튼 (secondary/primary, flex 1:2) 으로 통일
- Result 페이지 요약 카드에 reviewDay 안내 줄 추가
- HomePage 진로달성 메뉴를 **데일리 / 주간리뷰 선택 팝업**으로 전환
  - `HomeButtonContainer` 가 `route` 또는 `onClick` 둘 다 지원하도록 확장
  - 📅 데일리 → `/career-achievement` (기존)
  - 📝 주간 리뷰 → `/career-achievement/weekly-review` (stub, 본 구현 Phase 4)

### 파일 (신규/수정)
- 신규: `pages/CareerDesignReviewDayPage.vue`, `pages/CareerAchievementWeeklyReviewPage.vue`, `composables/useWeeklySchedule.ts`
- 수정: `types/career-design.ts`, `composables/useCareerDesign.ts`, `pages/CareerDesign*.vue` (5개), `pages/CareerDesignResultPage.vue`, `components/page/HomeButtonContainer.vue`, `pages/HomePage.vue`, `*.routes.ts` (career-design / career-achievement)

### Phase 2 — 첫 주 자동 생성
- `useWeeklySchedule` 헬퍼 5개 추가
  - `toDateKey`, `parseDateKey`, `dowOf`, `computeFirstWeekRange`, `generateItemsForWeek`
  - `computeFirstWeekRange(startDate, reviewDay)`: 첫 주 [weekStart, weekEnd] 계산. startDate 가 reviewDay 면 다음 주 reviewDay 까지 7일, 아니면 startDate 부터 첫 reviewDay 까지
  - `generateItemsForWeek(plan, timeline, weekStart, weekEnd)`: Project.days × timeline 활성 월 + Routine.days 를 곱해 일자별 items 생성. curriculumWeek 는 프로젝트의 첫 배치 월 1일 기준 계산
- `ensureFirstWeekSchedule(planId, plan, timeline)`: idempotent — 첫 주 schedule 없으면 자동 생성
- Result 페이지 `onMounted` 에서 호출 → 진로계획 완성 즉시 데일리 화면이 표시할 데이터 확보

### Phase 3 — 진로달성 메인을 WeeklySchedule 기반으로 마이그레이션
- 헬퍼 추가: `computeWeekRangeContaining(date, startDate, reviewDay)` — 첫 주부터 forward 로 진행하며 date 가 속한 주의 범위 반환
- `ensureWeekSchedule(planId, plan, timeline, weekStart, weekEnd)` generic 헬퍼 추가 (ensureFirstWeekSchedule 도 이를 사용하도록 리팩터)
- AchievementPage onMounted: 이번 주 schedule 자동 로드/생성
- **fallback 레이어**: `todayProjectsList` / `todayRoutinesList` 가 schedule 우선 사용 → 미존재(옛 plan 등) 시 기존 `Project.days × timeline` 계산으로 fallback
  - 새 plan = schedule 기반 / 옛 plan = 기존 로직 → 안전한 점진 마이그레이션
  - reviewDay 미설정 / 옛 startDate 포맷 / schedule 생성 실패 어떤 케이스도 빈 화면 없이 동작

### Phase 4 — 주간 리뷰 페이지 본 구현
**페이지**: `CareerAchievementWeeklyReviewPage.vue` (`/career-achievement/weekly-review`) — stub → 완성

#### 4a. 지난 주 회고
- `prevRange`: 오늘 기준 직전 주 [start, end] (첫 주면 null → empty 상태)
- 자동 요약: 루틴 달성 (X/Y, %) / 프로젝트 완료 (X/Y, %), 놓친 루틴 chip
- 자유 회고 textarea (max 2000) + 회고 저장 → `PUT items` 의 reviewNote/status='reviewed' + reviewedAt 자동 기록
- 빈 상태 UI: 계획 없음 / 첫 주 (직전 주 없음)

#### 4b. 다음 주 일정 (read-only)
- `nextRange`: 현재 주 다음 날부터 +6일
- onMounted 에서 `ensureWeekSchedule` 로 다음 주 schedule 보장 (없으면 디폴트 생성)
- 7일 요일별 카드: 요일 칩 + 날짜 + items 수, 각 item 은 카테고리 칩 + 이름 + 분
- 빈 day 는 dashed 카드 + '예정된 일정 없음'

#### 4c. 다음 주 일정 편집 (autosave)
- 각 item 우측 ✕ → 즉시 `PUT items` 로 삭제
- 각 day 헤더 '+ 추가' → 바닥시트(프로젝트/루틴 탭, 마스터 데이터 list) → 선택 시 즉시 `PUT items` 로 추가
- optimistic local update + `저장 중...` 인디케이터
- 신규 item: `crypto.randomUUID()` id + curriculumWeek:null (마스터 데이터로 충분, 표시 시점에서 계산 가능)

#### 4d. 마무리 보완 (사용자 피드백)
- 커스텀 헤더 제거 → `AppHeader` 로 통일 (다른 페이지와 동일 패턴)
- 페이지 상단 intro 블록 (타이틀 + 한 줄 설명) 추가
- 첫 주(직전 주 없음) UX 개선: empty-state 차단 대신 안내 카드 + 이번 주 일정 편집 섹션을 별도 노출
- 루틴 주간 조정 UI 제거: 루틴은 마스터 days 로 자동 배치 → 주간 단계에서 조정 불필요
  - day-card / add bottom sheet 모두 프로젝트만 노출
  - 회고 섹션의 루틴 달성률 / 놓친 루틴 chip 은 그대로 유지 (회고는 의미 있음)

### Phase 5 — 일정 유연성 / 정합성 보완 (Gap 1·2·3)

#### Gap 1 — 미완료 자동 이월 헬퍼
- `missedProjects` computed: prevSchedule.items 중 project + `!isProjectDone`
- 각 항목 `targetDate = origDate + 7일` (같은 요일로 다음 주)
- 회고 섹션에 "놓친 프로젝트 N건" 박스 — 행마다 카테고리 칩 + 이름 + origDate→targetDate + **이월** 버튼
- 우상단 **전부 다음 주로 이월** 버튼 (single PUT batch 추가)
- `isCarriedOver(m)`: nextSchedule 에 동일 (itemId, targetDate) 존재 여부 — idempotent (재실행 시 중복 추가 안 함)
- 이월된 행은 흐려지고 버튼이 '✓ 이월됨' 으로 변경

#### Gap 2 — 집계도 schedule 우선 사용
- AchievementPage 가 onMounted 에서 `fetchSchedules(planId)` 로 전체 schedule 로드 → `allSchedules`
- `findScheduleForDate(date)`: weekStart ≤ date ≤ weekEnd 매칭
- `effectivePlannedCount(date)`: schedule 있으면 그 날 items 수, 없으면 `Project.days × timeline` fallback
- `effectiveDoneCount(date)`: schedule items 중 done 마킹된 것 수, 없으면 doneCount fallback
- `achievementStreak` / `weekNodes` 모두 effective* 사용
- 결과: 주간리뷰에서 항목 추가/삭제/이월 시 streak / 이번 달 zigzag X/Y 가 즉시 일관성 유지

#### Gap 3 — 항목 제거 시 done 마킹 정리
- WeeklyReviewPage.removeItem: schedule.items 에서 제거 전에 `isProjectDone` / `isRoutineDone` 확인
- true 면 `toggleProject` / `toggleRoutine` 호출해 localStorage 해제
- 같은 itemId 가 추후 다시 추가될 때 stale '완료' 표시 방지

### Phase 6 — 프로젝트 시작 = 주간 일정 배치 (페이지 재사용)
사용자 의도: 프로젝트의 첫 시작도 사용자가 직접 일정을 배치하는 흐름이어야 함 (reviewDay 와 무관).

- Result CTA `프로젝트 시작하기` → `주간 일정 배치하기` 로 변경, 라우트도 `/career-achievement` → `/career-achievement/weekly-review`
- WeeklyReviewPage 가 `isFirstSetup` 으로 두 모드 자동 분기:
  - 첫 진입 (planId 있고 prevRange 없음): 🚀 / FIRST WEEK SETUP / "이번 주 일정을 직접 그려보세요" / 안내문 + 데일리 화면 CTA
  - 회고 모드: 기존 📝 / WEEKLY REVIEW / "한 주를 돌아보고..."
- 첫 진입 안내 카드 + 이번 주 섹션 제목도 카피 정리
- day 카드 / 추가 시트 / autosave / 이월 등 기존 흐름을 그대로 재사용 — 코드 중복 0

### Phase 7 — 주간리뷰를 2 페이지로 분리

기존 한 페이지(회고 + 이번 주 일정 편집)가 너무 무거워서 책임을 둘로 나눔.

**페이지 1**: `CareerAchievementWeeklyReviewPage` (`/career-achievement/weekly-review`)
- 회고 전담 — hero 📝 WEEKLY REVIEW
- 지난 주 메트릭, 자동 이월된 프로젝트 목록, 놓친 루틴 chip, 자유 회고 메모, 회고 저장
- 자동 이월 로직은 페이지 진입 시 처리 (회고 시점에 의례적)
- **첫 진입(직전 주 없음) = 회고 대상 없음** → onMounted 에서 schedule 페이지로 `router.replace`
- 하단 CTA: `이번 주 일정 조정하기 →` → schedule 페이지

**페이지 2 (신규)**: `CareerAchievementSchedulePage` (`/career-achievement/weekly-schedule`)
- 일정 편집 전담 — hero 🗓️ THIS WEEK (블루 그라데이션)
- 이번 주 day cards + 추가 시트 + ✕ 삭제 + autosave (review 페이지에서 옮긴 로직)
- 하단 CTA: `오늘의 계획 시작하기` → `/career-achievement` (데일리)

**Result CTA 라우팅**:
- 진로계획 완성 직후 → schedule 페이지로 직결 (회고할 게 없으므로 review 페이지 우회)

**흐름**
- 첫 진입: Result → schedule → 데일리
- 회고 진입: HomePage 팝업 → review → schedule → 데일리

### Phase 8 — 홈 진입 정비 + 개발자 기능 카드 + 진행상황 초기화
- HomePage 에 "랜딩페이지" 진입 버튼 신설 (로그인/유저 패널 ↔ 6 grid 버튼 사이, 옐로우 그라데이션 + 우측 화살표)
- button-container 와 동일 폭 (max-width 400/480px), 위·아래 24px 균등 간격
- HomePage 의 "오늘 날짜 시뮬레이션" 카드를 "개발자 기능" 카드로 확장
  - dev-tools__group 분리, sub-section 별 옐로우 group title
  - **진행상황 초기화** 버튼 (danger 톤): localStorage 4종 키 + 모든 WeeklySchedule 일괄 삭제 후 reload
  - **이전날 / 다음날** 버튼 1:1 추가 — `shiftDevDate(delta)` 가 현재 devDate 기준 ±1일 적용 (테스트 효율 ↑)

### Phase 9.5 — 랜딩 통합 롤백 (Nuxt 본진 채택, SEO 우선)

랜딩페이지는 www.lighthouse.career 의 유일한 SEO 노출 페이지이므로 SSG/SSR 가 표준.
SPA 인 LightHouse_app(Vue+Vite) 에 통합하면 SEO 약함 → 원본 `lighthouse_landing` (Nuxt 3) 을
production source 로 확정하고 LightHouse_app 의 통합 부분은 깔끔히 제거.

**삭제**
- `src/modules/landing/`, `src/assets/landing/`, `src/appearance/modules/landing/`
- `appearance/styles.scss` 의 landing `@use` 한 줄
- `shared/router/index.ts` 의 landingRoutes import + spread

**남김**
- HomePage 의 "랜딩페이지" 버튼: 외부 링크 `https://www.lighthouse.career` (target='_blank', 화살표 ↗)
- `lighthouse_landing/` 디렉토리: production source 로 유지

**향후**
- www 도메인에 Nuxt SSG 빌드 배포 (별도 인프라 task)
- 랜딩 디자인 변경은 Nuxt 쪽에서

### Phase 9 — 랜딩페이지 통합 (lighthouse_landing Nuxt → LightHouse_app) [철회됨]

기존 별도 Nuxt 3 프로젝트(`lighthouse_landing/`)의 랜딩 페이지를 우리 Vue+Vite 앱에 모듈로 흡수.

**신규 구조**
- `src/modules/landing/`
  - `pages/LandingPage.vue` — LandingAppHeader + Section1~8 + LandingAppFooter 조립
  - `components/LandingAppHeader.vue` — 스크롤 시 자동 숨김, 로고 → `/` 라우트
  - `components/LandingAppFooter.vue`
  - `components/Section1.vue ~ Section8.vue` — 라이트하우스 5단계 소개
  - `landing.routes.ts` — `/landing`
- `src/assets/landing/` — 이미지 9 + .mov 1
- `src/appearance/modules/landing/`
  - `_variables.scss` / `_mixins.scss` / `_base.scss`
  - `_section1.scss` ~ `_section8.scss` / `_app-header.scss`
  - `Landing.scss` (모듈 진입점, partial 일괄 @import)
- `appearance/styles.scss` 에 `@use './modules/landing/Landing.scss'` 추가 — **기존 앱 컨벤션과 동일**하게 글로벌 로드

**Nuxt → Vue+Vite 어댑테이션 (학습 포인트)**
| 원본 | 변환 |
|---|---|
| `~/components/...` | `@/...` (Vite alias) |
| 자동 import | 명시적 import |
| `~/assets/images/foo.png` (src 직접) | `import foo from '@/assets/landing/foo.png'` + `:src="foo"` (Vite asset 처리) |
| `nuxt.config additionalData` (SCSS auto-prepend) | partial 마다 `@import './base'` 또는 글로벌 styles.scss 에서 통합 로드 |
| `layouts/default.vue` 자동 적용 | LandingPage 가 Header/Footer 직접 포함 |

**SCSS 로딩 시행착오 메모**
- 처음에 각 Section.vue 의 `<style lang="scss">@import '@/appearance/modules/landing/sectionN'</style>` 로 import → **스타일 미적용**
- 원인: Vite + sass-embedded 환경에서 `@/` 별칭이 SCSS @import 에서 자동 resolve 되지 않아 silent fail
- 해결: 컴포넌트의 `<style>` 블록 제거, `Landing.scss` 한 장에 모아 `appearance/styles.scss` 에서 `@use` 로 글로벌 로드 — 다른 모듈들과 동일 패턴

**중복 폰트 제거**
- `index.html` 에 추가했던 Pretendard CDN 제거 — `main.ts` 가 npm `pretendard` 패키지를 이미 import 중

### 다음 단계 후보
- 랜딩 섹션 고정 width(1460/1620px) → 반응형 처리
- 메인에서 reviewDay 도래/통과 알림
- "이동" 기능 (item 의 date 변경)
- BE: 주간 리뷰 entry 별도 컬렉션 (선택)

---

## 2026-05-28 업데이트 — 진로달성 hero 강조 + 연속 달성 + 루틴 게이지 + 완료 트리거 단일화

진로달성 메인 UI 보완 + 진로계획 시작일 제약 추가.

### hero (CareerAchievementPage)
- **N일차 강조**: `진로계획 N일차` 숫자 44px → 92px, 라벨/숫자/단위 세로 배치 + text-shadow로 hero 중심에 시각적 무게 부여
- **연속 달성 N일차** hero에 🔥 칩으로 표시 (`achievementStreak` computed):
  - 오늘부터 역행하며 planned===0 휴식일은 스킵, planned>0 ∧ done>=planned 인 날을 카운트
  - 오늘이 아직 미완료여도 break 하지 않고 어제부터 계산 시작 (그레이스), streak===0 이면 칩 숨김
- **이번 주 루틴 달성률 게이지** (`weeklyRoutineStat` computed):
  - 분모는 이번 주(월~일) 계획된 루틴 횟수, 100%에서 시작
  - 과거(오늘 이전) 날짜의 미완료 루틴마다 (1/planned)% 차감 — 오늘·미래는 미판정
  - "🎯 이번 주 루틴 달성" 레이블 + 큰 % + 흰 진행바 + "놓친 루틴 N / planned" 메타 (놓친 게 0이면 "아직 놓친 루틴이 없어요")
- **startDate 포맷 관용**: `parseStartDate` 헬퍼 추가 — `YYYY-MM-DD` / `YYYY-MM` / `YYYY.MM` / `YYYY년 M월` 모두 허용 (day 없으면 그 달 1일)

### 진로계획 시작일 제약 (CdDatePicker / PlanWritePage)
- `CdDatePicker`에 `min?: string` prop 추가 — min 이전 셀은 회색 + 취소선 + 비활성, "오늘" 빠른선택도 가드
- `PlanWritePage`에서 `getToday()` 기준 todayKey를 startDate min으로, `draftPlan.startDate || todayKey`를 endDate min으로 전달
- 사유: startDate가 미래로 잡혀 있던 옛 데이터에서 N일차가 항상 1로 표시되던 문제 해소 + 신규 작성 시 과거 시작일 차단

### 완료 트리거 단일화 (CareerAchievementPage / CompletePage)
- **카드 체크 버튼 제거**: 오늘의 할일 `ca__pcard-check` 삭제, 완료 시 head 우측에 "✓ 완료" 녹색 알약 배지(`ca__pcard-done-badge`)만 표시 (비-interactive)
- **vcard 하위목표 클릭 토글 제거**: `ca__pgoal-item`의 `@click="toggleItem"` 삭제, hover/cursor 스타일도 제거 — 표시 전용
- **저장 흐름에서 curriculum advance**: `CareerAchievementCompletePage.save()`에 `advanceProjectCurriculum(project, dateKey)` 추가 — **2026-11-30 없앰**: 이제 기록 작성에서 체크한 할 일 칸만 진도에 들어간다
  - 프로젝트의 첫 배치 월 1일 기준 dateKey가 속한 주차 wIdx 계산
  - 해당 curriculum week의 첫 미완료 item을 `toggleItem`으로 done 처리 → split bar 1칸 자동 전진
  - itemType==='project' && !alreadyDone 일 때만 (루틴은 curriculum 없음)
- 결과: 프로젝트 완료/curriculum 전진은 **시작하기 → 기록작성 → 저장** 단일 흐름. 루틴 카드의 quick "완료" 토글은 의도된 설계라 그대로 유지

### 파일
- `LightHouse_app/src/modules/career-achievement/pages/CareerAchievementPage.vue`
- `LightHouse_app/src/modules/career-achievement/pages/CareerAchievementCompletePage.vue`
- `LightHouse_app/src/modules/career-design/components/CdDatePicker.vue`
- `LightHouse_app/src/modules/career-design/pages/CareerDesignPlanWritePage.vue`

---

## 2026-05-27 업데이트 — 진로달성 메인 UI 개편 (듀오링고 레퍼런스)

진로달성 메인 페이지의 hero/카드 레이아웃을 듀오링고 학습 화면 레퍼런스로 다시 정리.

### 주요 변경
- 상단 "진로달성" 타이틀 + 부제 텍스트 제거
- `plan-hero` 하나의 박스로 통합 (이전 plan-hero + week-card 두 박스 합침)
  - 옐로우 그라데이션 배경
  - 큰 `진로계획 N일차`(타이틀 급, 44px)
  - 진행률 바는 타임라인 월 단계 하나로 통합 (이번 주 % 별도 카드 제거)
  - **이번 주 path**: 듀오링고 학습 화면처럼 7일을 zigzag 위치한 동그란 노드로 표시
    - done: 흰 채움 + ✓, today: 흰 채움 + 흰 링 + `START` 말풍선, past 미완료: 반투명 회색
- "오늘의 할일"(프로젝트) 섹션을 강조 카드(`ca__pcard`)로 교체:
  - 카테고리 액센트 보더(왼쪽 4px)
  - 카테고리 칩 + 우상단 체크 토글
  - 큰 이름(17px) + goal 설명 + 큰 시작 버튼(`시작하기`, 14px 굵게 + 그림자)
- "오늘의 루틴"은 시작 페이지 거치지 않고 메인에서 즉시 완료 토글되는 `완료` 버튼만 표시 (루틴은 짧고 반복적이라 타이머/기록 생략)

### 데이터 헬퍼
- `useAchievement.monthProgress(timeline)` 신규 — 현재 월에 매칭되는 timeline 슬롯 index + 전체 슬롯 수 + monthLabel 반환

### 커밋
- FE: `2c1dfc3` feat: 진로달성 메인 UI 개편 (plan-hero + 할일 강조 + 루틴 완료 토글) — dev
- FE: `1ac3bab` feat: 진로달성 hero에 이번 주 path 흡수 + 듀오링고 zigzag 노드 — dev
- FE: `45688ba` feat: hero zigzag 노드를 일자 → 주차 단위로 변경 — dev
  - 현재 월을 7일씩 N개 주차로 파티션, 노드 라벨 `N주차 + 날짜범위`, 상태는 그 주 합산
  - 가변 노드 수 대응 위해 path-row를 grid(7) → flex
- FE: `9bd9395` feat: 주차 path 세로화 + 현재 주차 큰 카드 + 목표 list — dev
  - 가로 노드 → 세로 stack: prev / current(큰 카드) / next 3개만
  - current는 흰 반투명 큰 카드 + 옐로우 48px 동그라미 + START 말풍선 + 그 주 unique 프로젝트 목표 list
  - `useAchievement.dateProjects` 헬퍼 추가 (todayProjects 일반화)
- FE: `8858d07` feat: 주차 목표 N등분 바 + 모든 완료 시 축하 모달 — dev
  - 주차 목표 list 취소선 제거(완료는 색만 살짝 흐리게)
  - vcard 헤더 아래 N등분 progress bar(완료 segment만 옐로우 그라데이션)
  - `CelebrationModal` 컴포넌트 신설: Teleport + 콘페티 18조각 CSS 낙하 애니메이션
  - 오늘 프로젝트+루틴 모두 완료될 때 1회 자동 표시 (`lh_celebration_YYYY-MM-DD` localStorage 플래그)
- FE: `ee85514` feat: 주차 카드에 프로젝트별 curriculum N등분 progress bar — dev
  - 합산 bar 1개 → 프로젝트별 row N개로 분리
  - 프로젝트가 timeline에 처음 배치된 달 1일을 1주차 시작으로 봄
  - row = 점/이름/N주차/카운터/펼침 + `curriculum.items.length` 등분 bar (카테고리 색)
  - 펼치면 items 체크리스트, 클릭 즉시 토글로 bar 한 칸 채움
  - 신규 composable `useCurriculumCompletion` — `lh_curriculum_items_v1` localStorage, 인덱스 기반 완료 추적
  - 한계: items가 `string[]`이라 순서 수정 시 완료 매핑 어긋날 수 있음 (BE 스키마 그대로 유지, 추후 `{id, text}[]`로 마이그레이션 고려)
- FE: `1b479ee` fix: curriculum 매핑을 인덱스 → week 번호 매칭으로 변경 — dev
  - sparse curriculum(예: 1/3/5주차만 입력) 케이스에서 배열 인덱스로 접근하면 진로계획 결과 페이지(week 필드 기반)와 표시 텍스트가 어긋남
  - `p.curriculum.find(c => c.week === wIdx)`로 통일
- FE: `f288b2a` feat: 오늘의 할 일 카드 본문을 그 주차 첫 미완료 item으로 동적 표시 — dev
  - 기존: `p.goal` (프로젝트당 한 줄, 안 변함) → 변경: 그 주차 curriculum.items 중 첫 미완료 item
  - 모두 완료 시 "이번 주 모든 목표 완료!" (초록 강조)
  - curriculum 없거나 주차 범위 밖이면 `goal`로 fallback

---

## 2026-05-27 업데이트 — 누적 type-check 에러 14건 정리 + RecommendedJobCard 정돈

- 누적된 `vue-tsc` 에러 14건 일괄 해결 (대부분 `noUncheckedIndexedAccess` 관련 배열 인덱싱). 의미 변화 없이 non-null 단언(`!`) 적용. `npm run type-check` 통과 상태로 복귀
- `RecommendedJobCard.vue`: `rank` prop을 optional로 바꾸고 순위 배지·왼쪽 액센트 컬러를 `v-if`로 조건부 렌더. 진로 둘러보기(`EncyclopediaHomePage`)에서는 rank를 안 넘겨 미니멀 카드로 표시. 추천 페이지(`EncyclopediaRecommendedPage`)는 1/2/3등 배지 유지
- `EncyclopediaHomePage`: 이전엔 둘러보기 카드에 1/2/3등 배지가 잘못 노출되는 임시 상태였음 → 의미 맞춰 정리

### 커밋
- FE: `5c2bf6e` fix: 누적된 type-check 에러 14건 해결 (dev)
- FE: `2e8685d` refactor: RecommendedJobCard rank prop optional 처리 (dev)

---

## 2026-05-27 업데이트 — 진로달성 단계 2: 시작/완료 페이지

자기이해 → 진로백과 → 진로설계 → **진로달성** 흐름의 시작/완료 페이지 추가.

### FE
- `career-achievement.routes.ts`: `/career-achievement/start/:type/:id`, `/career-achievement/complete/:type/:id` 라우트 추가
- `pages/CareerAchievementStartPage.vue` (NEW): **카운트업 타이머**(HH:MM:SS) — 작업 종료 시점이 불확정인 점을 고려해 카운트다운이 아닌 경과시간 누적 방식. 시작/일시정지/재개/완료 버튼, `onBeforeRouteLeave` 가드로 진행 중 이탈 시 confirm
- `pages/CareerAchievementCompletePage.vue` (NEW): 인증사진(파일 picker → canvas 리사이즈 가로 1280px JPEG 0.82 dataURL, 1장), 체감난이도(★1~5), 메모(2000자), 저장 시 entry 저장 + 메인의 완료 토글
- `composables/useAchievementEntries.ts` (NEW): `lh_achievement_entries_v1` key로 entry 저장/조회/제거/피드 정렬. 추후 BE 업로드 API + 피드 페이지로 교체 예정
- `pages/CareerAchievementPage.vue`: '시작' 버튼이 alert placeholder 대신 라우터로 이동

### 데이터 구조 (피드 대비 컨텍스트 스냅샷 포함)
```ts
interface AchievementEntry {
  date: string                    // 'YYYY-MM-DD'
  itemType: 'project' | 'routine'
  itemId: string
  itemName: string                // 스냅샷
  itemCategory?: ProjectCategory  // 스냅샷 (project만)
  duration: number                // 계획 duration(분)
  elapsedSec: number              // 실제 소요시간(초)
  doneAt: string                  // ISO timestamp
  photo?: string                  // base64 dataURL (선택)
  difficulty: 1|2|3|4|5
  note: string
  planId?: string
}
```

### 미구현 (다음 작업)
- 인증사진 BE 파일 업로드 API
- 피드 페이지 (다른 사용자의 진로 인증 기록)

### 커밋
- FE: `5b62bbd` feat: 진로달성 시작/완료 페이지 (단계 2) — dev

---

## 2026-05-26 업데이트 — 진로계획에 "루틴 만들기" 단계 추가

진로계획 = 프로젝트 + 루틴 도메인 정의 반영. 흐름 변경:
**개요 → 프로젝트 구성 → 타임라인 배치 → 루틴 만들기 → 전체 확인**

### FE
- `types/career-design.ts`: `Routine` 인터페이스 + `DraftPlan.routines: Routine[]`
- `composables/useCareerDesign.ts`: `draftRoutine`/`editingRoutineId`/`resetDraftRoutine`, `syncAddRoutine`/`syncUpdateRoutine`/`syncDeleteRoutine`, `loadPlanFromApi`에 routines 매핑
- `pages/CareerDesignRoutinesPage.vue` (NEW): 루틴 카드 리스트 + 추가/편집/삭제, 완료 → `/career-design/result`
- `pages/CareerDesignRoutineWritePage.vue` (NEW): 이름/요일(매일·평일·주말 프리셋)/소요시간 슬라이더(5~120분)/알림 토글+시간/메모
- `career-design.routes.ts`: `/career-design/plan/routines`, `/career-design/routine/new` 추가
- `pages/CareerDesignCompletePage.vue`: 완료 시 `/result` → `/plan/routines`로 이동

### BE
- `CareerPlan` 스키마에 `routines: [RoutineSchema]` embedded 추가
- `POST/PUT/DELETE /api/career-plan/:planId/routines[/:routineId]` 엔드포인트 + Swagger
- 이전 작업에서 빠뜨린 Swagger duties 잔재 정리

### 커밋
- FE: `ef82df5` (페이지/타입) + `4bc8e61` (sync 연동) — dev
- BE: `8f6249d` — main

---

## 2026-05-25 업데이트 — 진로계획에서 직무(duties) 제거

진로계획 세우기 페이지에서 "직무" 입력 UI가 불필요하다고 판단, 관련 코드 일괄 정리:

### FE
- `CareerDesignPlanWritePage.vue`: 직무 태그/추가 UI 및 addDuty/deleteDuty/startEdit/confirmEdit/cancelEdit 함수·state 제거
- `CareerDesignCompletePage.vue` / `CareerDesignResultPage.vue`: `draftPlan.duties` chip 렌더링 + SCSS 제거
- `CareerDesignPage.vue`: STEP 1 미리보기 카드의 `g-duty-chip`/`g-add-chip` 데모 제거, 대신 계획명 미리보기로 대체
- `types/career-design.ts`: `DraftPlan.duties` 제거
- `composables/useCareerDesign.ts`: payload·loadPlanFromApi·resetDraftPlan에서 duties 제거

### BE (별도 커밋)
- `CareerPlan` 스키마 duties 필드 제거 + create/updatePlan 컨트롤러 처리 제거
- Duty 카탈로그 시스템 전체 폐기 (FE에서 사용 안 함)

### 커밋
- FE: `7e24bbd` refactor: 진로계획에서 직무(duties) UI/타입 제거 (dev)
- BE: `816ab3e` refactor: 진로계획에서 직무(duties) 필드 제거 + Duty 카탈로그 폐기 (main)

> 진로백과 `Job.duties`(직업의 수행직무)는 **별개 도메인**이라 유지됨.

---

## 2026-05-25 업데이트 — 진로계획 완료 페이지 주차별 상세 팝업

### CareerDesignCompletePage.vue
- 타임라인 슬롯에 배치된 프로젝트 카드 클릭 시 **주차별 상세 팝업** 표시
- 마크업/스타일은 ResultPage 팝업과 동일 (Teleport + Transition, 슬라이드업 바텀시트)
- 슬롯의 `addToSlot` 클릭과 충돌 방지를 위해 `@click.stop` + 별도 `popupProject` ref 사용
- 기존 `selectedProject`(배치 대상 선택용)와 분리

### 5/21 세션 잔여 변경 정리 (같은 커밋에 포함)
- 진로계획 작성 플로우 페이지 분리: `CareerDesignPlanWritePage` / `CareerDesignProjectsPage` / `CareerDesignProjectWritePage`
- 라우트 `/career-design/plan/projects` 추가
- `CdYellowHeader`에 `backTo` prop 추가 (지정 시 router.push, 미지정 시 back)
- `DraftPlan.planId: string | null` 추가
- `router.scrollBehavior: () => ({ top: 0 })` — 페이지 전환 시 항상 최상단

### 커밋
- `a1bd491` feat: 진로계획 완료 페이지 타임라인 프로젝트 클릭 시 주차별 상세 팝업 (dev)

---

## 2026-05-21 업데이트 — 목표 진로 기능 + UI 개선

### 나의 추천 진로 페이지 리디자인 (`EncyclopediaRecommendedPage.vue`)
- **AppHeader** 공용 헤더 추가
- **히어로 헤더**: 인디고 그라데이션 배경, "✦ AI 맞춤 추천" 레이블
- **섹션 구분 명확화**: T2 기반 / 종합 추천 각각 배지·설명 텍스트 추가
- T2 매칭도 → 인디고 pill 스타일로 개선
- 로딩 스켈레톤 추가 (T2, 종합 추천 각각)

### RecommendedJobCard 리디자인 (`RecommendedJobCard.vue`)
- `rank` prop 추가 (필수)
- 1위=금, 2위=은, 3위=동 그라데이션 원형 배지
- 왼쪽 border로 순위별 액센트 컬러 구분
- 분류 → 인디고/회색 chip 태그, SVG 화살표 아이콘

### 진로계획 페이지 (`CareerDesignPage.vue`)
- "나의 좋아요 직업" 리스트 제거
- **목표 진로 카드 섹션** 추가: 설정됨/미설정/로딩 3가지 상태
- **목표 진로 설정 바텀시트 팝업** 추가:
  - 모드 1 — 선택: "진로백과에서 선택하기" / "내가 직접 입력하기"
  - 모드 2 — 직접 입력: 텍스트 입력 + 설정 완료 (`updateTargetCareer` 호출)
- **진로계획 시작하기** 클릭 시 `draftPlan.targetJob`에 목표 진로명 자동 주입 (수정 가능)

### 직업 상세 페이지 (`EncyclopediaJobDetailPage.vue`)
- **"🎯 목표진로로 설정하기" 고정 FAB 버튼** 추가
  - 조건: 로그인 상태 + `targetCareer === null` + 직업 로드됨
  - 클릭 시 `updateTargetCareer({ refType: 'jobCode', ref: jobCode })` 호출
  - 설정 완료 → "✓ 목표진로로 설정됐어요" (초록, 2.2초 후 숨김)
  - `safe-area-inset-bottom` 아이폰 홈바 대응

### encyclopedia.api.ts 추가
```ts
export interface TargetCareer {
  refType: 'jobCode' | 'custom'
  ref: string
  title: string | null
  classification?: { primary: string; secondary: string } | null
}
export const fetchTargetCareer = () => req.get('/api/user/target-career')
export const updateTargetCareer = (data) => req.put('/api/user/target-career', data)
```

---

## 2026-05-19 인증 / 회원 기능

- JWT 인증: `localStorage('lh_token')` + Axios `Authorization` 헤더 자동 주입
- `useAuthStore` (Pinia): `token`, `user`, `isLoggedIn`, `setAuth`, `fetchMe`, `logout`
- `App.vue`: 앱 마운트 시 `fetchMe()` 자동 호출 (토큰 있을 때만)
- 비회원 검사 완료 후 회원가입 → 검사 결과 자동 연결 (tryLinkSurvey)

---

## 설문 UI (2026-05-21 이전 완료)

### T3 업무환경 검사 UI 전면 교체
- 슬라이더 → **5개 이미지 카드 선택** 방식
- 카드: 이미지(`/public/t3_img/`) + 설명 텍스트 카드 내부 표시
- CSS Grid (`repeat(5, 1fr)`) — overflow 없는 반응형
- 기본 선택값 제거 (0 → 미선택 상태)
- DEV skip 버튼: T3 랜덤값 자동 입력 + 마지막 T3 페이지로 이동

### T23 가치관 검사 UI 전면 교체
- 텍스트 리스트 → **4열 이미지 카드 그리드**
- 이미지: `/public/t23_img/{VALUE_CODE}_transparent.png` (13개) — 2026-11-15 `dev` 브랜치(`31c9f15`)에서 앱 화면이 안 쓰게 바꿈. **main·운영은 아직 이 그림을 쓴다**(2026-11-17 확인, 아래 맨 끝 절)
- 상단 슬롯 3개: 선택한 순위 이미지 + 정의 문장 표시
- 순위 배지 (보라색 원형), 카드 내부는 이름 아닌 **정의 문장** 표시
- API response에 `value_code`, `value_name` 필드 추가 (백엔드 배포 완료)

### 결과 보고서 "좋아하는 일" 카드
- 재능·관심·가치관 섹션 최하단에 "나는 __ 분야에서 __ 을 활용해 __ 을 쫓는 일을 할 때 가장 빛나요" 카드 추가

---

## 최근 업데이트 (2026-06-11) — 최초 진입 온보딩 + 설계 전 메인 스테퍼

### 신규 온보딩 모듈 (`src/modules/onboarding/`)
최초 진입 사용자 플로우를 신규 구현. 흐름:
`/onboarding`(스플래시) → `/onboarding/auth`(로그인·회원가입) → `/onboarding/signup`(가입 위저드) → `/onboarding/intro`(서비스 소개 3슬라이드) → `/onboarding/welcome` → `/main/before`
- **스플래시**: 로고(Symbol.svg) 인라인 SVG — 외곽선 그리기→색 채우기 애니메이션
- **AuthPage**: 회원가입 기본, SNS 버튼(카카오/Apple/구글, OAuth 미구현=준비중) + 이메일 가입 + 로그인 토글
- **가입 위저드**: 계정→이름→나이/성별→Q1(상황,단일)→Q2(고민,중복)→Q3(자기이해,단일). 이메일 단계에서 `GET /api/auth/check-email` 중복체크. 진로답변 Q1~Q3은 localStorage 임시 저장(백엔드 미반영)
- **welcome**: 성공 애니메이션 + 이름 호명

### 프로젝트 설계 전 메인 (`/main/before` = MainBeforePage)
"클리어하고 다음 단계로 넘기는" 3단계 가로 박스 스테퍼:
- ① 자기이해 검사 ② 목표 진로 결정 ③ 진로 프로젝트 설계
- 순차 활성화(이전 done이어야 active), done/active/locked 상태 표시, 상단 진행바
- 각 단계는 해당 플로우를 마치면 `/main/before`로 복귀(sessionStorage 컨텍스트 플래그)
  - 1단계: 검사 결과 보고서 맨 아래 "다음으로"
  - 2단계: 진로백과 직업상세 "목표진로로 설정하기" → 확인 후 설정·복귀
  - 3단계: 진로계획 결과 페이지 "다음으로" → 계획 active 전환 후 복귀
- 3단계 모두 완료 시 "진로달성 시작하기!" → `/career-achievement`

### 진로계획/주간일정 개선·버그픽스
- **신규 진로계획 시작일을 사용자 기준 "오늘"로 고정** (읽기전용) — 미래 시작일로 인한 빈 주간일정 방지
- **주간일정/리뷰/데일리 빈 화면 버그 수정**: 주차 범위 계산이 reviewDay를 쓰지 않는데 가드가 reviewDay를 필수로 요구해 빈 화면이 되던 문제 → startDate만 있으면 계산. 시작 전이면 "아직 시작 전" 안내 표시
- 진로계획 페이지 하단 "목표 진로 설정하기" 버튼 제거(목표진로는 진로백과에서 설정)

### 백엔드 변경 (배포 완료)
- `GET /api/auth/check-email?email=` → `{ available }` (회원가입 이메일 중복체크)

---

## 모듈 구조

```
src/modules/
├── survey/
│   ├── pages/, components/, composables/useSurvey.ts, types/survey.ts, survey.api.ts
├── encyclopedia/
│   ├── pages/, components/, composables/useEncyclopedia.ts
│   ├── types/encyclopedia.ts
│   └── encyclopedia.api.ts
└── career-design/
    ├── pages/, components/, composables/useCareerDesign.ts, types/career-design.ts
```

---

## 남은 작업

- [x] 고용24 공식 API 적용 — 채용정보 탭(`/api/job/:jobCode/recruitment`) (2026-10-16, 앱 `de7e1ba`, 프로덕션 v0.1.18) + '기업 공채' 섹션(`7e4db1d`, 프로덕션 v0.1.19)
- [ ] 진로계획 UI 및 기능 개선 (진로계획 작성/타임라인/완성 플로우) — 프로젝트 추가 2단계 분리(2026-08-27)와 타임라인 주차 전환(2026-08-28, `v0.1.8`)은 완료. 아래 참조
- [x] 진로달성 페이지 생성 (단계 1 메인 + 단계 2 시작/완료 완료)
- [x] 진로달성 BE 연동 (entry 업로드 API + 인증사진 S3 업로드) — **배포 완료**. 2026-08-07 실측 정정: 오랫동안 '배포 대기'로 잘못 적혀 있었으나 API·FE·S3 CORS 전부 반영된 상태였다. `achievement.api.ts`에 presign/uploadPhoto 배선 완료, localStorage는 오프라인 캐시일 뿐 서버가 source of truth
- [ ] 진로달성 피드 페이지 (다른 사용자의 인증 기록 모아보기)
- [ ] 목표진로 "진로백과에서 선택하기" 연동 (검색 선택 플로우)
- [x] 최초 진입 온보딩 플로우 (스플래시~welcome) + 설계 전 메인 `/main/before` 3단계 스테퍼
- [x] 설계 후 메인 — **`/main` 제거하고 진로달성(`/career-achievement`)으로 일원화**(2026-08-07, `v0.1.5`). 아래 참조
- [x] 회원가입 진로답변(Q1/Q2/Q3) 백엔드 저장 — **2026-09-09 완료**. `User.onboarding`
  (`status`/`concerns`/`selfAwareness`/`answeredAt`)에 저장. API `be045f3`+`2c49ea3`, FE `42d433c`.
  실상은 '임시 저장'이 아니라 **write-only**였다 — `lh_onboarding_v1`을 읽는 코드가 레포 전체에 0곳이었다.
  읽는 곳: 어드민 '가입 설문' 분포(2026-09-17)·회원 상세(2026-09-26), 앱 '내 진로상황'의 학교 칸 미리 채움(Q1, `onboardingStatus`, `v0.1.26`).
  (예전엔 "저장한 답을 쓰는 곳은 아직 없다"고 적혀 있었다 — 2026-11-17 바로잡음) 기존 가입자에겐 필드가 없다(백필 안 함)
- [ ] 메인페이지 종합 (홈 화면에 각 섹션 요약 연결)
- [ ] 랜딩페이지 연결 (www.lighthouse.career)
- [x] 소셜 로그인(카카오·구글) / SNS OAuth — **카카오·구글 모두 프로덕션 반영 완료**
  (카카오 v0.1.9~ / **구글 v0.1.11, 2026-09-25**). Apple 미구현.
  `AuthPage` 가 `GET /api/auth/providers` 응답으로만 버튼을 켠다(FE 에 플래그를 두지 않는다).
  복귀 지점 `OAuthReturnPage.vue`(`/onboarding/oauth`) — 성공 `#token=` / 실패 `?error=`.
  ⚠️ 토큰을 읽는 즉시 `history.replaceState` 로 주소창에서 지운다(히스토리·bfcache 유출 방지).
  ⚠️ 실패 문구에 **제공자 이름을 박지 말 것** — 이 페이지는 어느 제공자로 시작했는지 모른다.
  Apple 만 `providers` 가 false 라 '준비 중' alert 로 남는다

---

## 네비게이션 / 뒤로가기 안전 기준 (2026-07-22 수립)

모든 "나가기·뒤로" 처리는 아래 5개 규칙으로 판단한다. (감사 결과 기반)

- **R1 — 백 목적지 결정성**: 화면이 딥링크·새로고침·`router.replace` 이후로 진입될 수 있으면
  바(bare) `router.back()` 금지. `shared/utils/navigation.ts`의 `safeBack(router, fallback)`처럼
  히스토리 없으면 명시적 목적지로 이동. `back()`은 "직전 화면이 반드시 존재"가 보장될 때만.
- **R2 — 진행 중 데이터 보호**: 미저장 폼·타이머·멀티스텝은 `onBeforeRouteLeave` + confirm.
  인페이지 back 버튼도 같은 confirm 공유, 정상 저장/완료 경로는 `bypass` 플래그로 통과.
  (표준 예: `career-achievement/CareerAchievementStartPage.vue`)
- **R3 — 자동저장 우선**: 가능하면 설문처럼 localStorage 자동저장으로 유실을 원천 제거.
  (표준 예: `survey/composables/useSurvey.ts` persistProgress)
- **R4 — 하드웨어 백 일원화**: Capacitor `@capacitor/app` backButton 리스너를 전역 1곳(App.vue).
  루트/홈(`/`, `/career-achievement`, `/main/before`, `/onboarding`)에서는 "한 번 더 누르면 종료", 그 외엔 라우터 뒤로.
  (2026-08-07 갱신: `/main` 제거, 설계 전 메인 `/main/before`도 루트 취급에 추가)
- **R5 — 인증 경계**: 로그인 페이지(`/onboarding/auth`)에 **로그인 상태로** 닿으면 그 자리에 머물지 않는다.
  판정은 `shared/router/authBoundary.ts`(순수 함수, 회귀 테스트 5건), 실행은 `shared/router/entryGuard.ts` beforeEach
  (2026-11-04 `13798e1` 부터 app·test 두 셸 공용. 그 전에는 `shared/router/app.ts` 안에 있었다).

  | 상황 | 동작 |
  |---|---|
  | 토큰 없음 | 통과 (정상적인 로그인 화면) |
  | 토큰 있음 + 표시 없음 | **앱 안(`/`)으로 되돌림.** 로그아웃하지 않는다 |
  | 토큰 있음 + `?logout=1` | 확인 후 로그아웃 (의도적 이탈) |

  > ⚠️ **2026-09-17 개정.** 원래 규칙은 "토큰 있으면 **무조건** 로그아웃 confirm"이었다.
  > R5 를 세운 2026-07-22 에는 그 자리에 닿는 길이 '의도적 뒤로가기'뿐이라 맞는 전제였는데,
  > 카카오 로그인이 그 전제를 깼다 —
  > `/onboarding/auth → (카카오) → /onboarding/oauth → 위저드 → /onboarding/intro`
  > 로그인 화면이 **히스토리 바로 뒤**에 남아, 가입 직후 뒤로가기 한 번에 실제로 로그아웃됐다.
  >
  > 되돌릴 수 없는 쪽(로그아웃)을 기본값으로 두지 않는다 — 잘못 되돌리면 사용자는 앱에 남을 뿐이지만
  > 잘못 로그아웃하면 복구가 없다. 의도 표시(`?logout=1`)는 위저드 첫 화면의 '이전'이 붙여 준다.
  >
  > 부수 효과: bounce 뒤 루트 가드가 상태를 보고 보내므로 **위저드를 안 끝낸 소셜 계정은
  > 위저드로 자동 복귀**한다.

### 감사에서 발견된 조치 대상
- [x] R5 로그인 경계 로그아웃 확인 (app.ts 전역 가드)
- [x] R4 하드웨어 백버튼 전역 처리 (`@capacitor/app` + `useHardwareBack.ts` + App.vue 토스트)
- [x] R1 바 `router.back()` → `safeBack` (`shared/utils/navigation.ts`): JobDetailHeader, CdProjectDetail, MyPage, CdYellowHeader fallback, Project/RoutineWrite
- [x] R2 작성 폼 이탈 가드 (`shared/composables/useUnsavedGuard.ts`): CareerDesign Plan/Project/Routine Write
- [x] R3 career-design draft 자동저장/복원 (`useCareerDesign.ts` localStorage `lh_cd_draft` + deep watch) — 새로고침·앱종료 유실 방지

---

## 하단 네비게이션 (베타 3탭, 2026-07-31)

베타 기준 하단 탭을 5→3으로 축소. 핵심 루프(계획→실행→조정)에 집중.

- **노출 3탭**: 로드맵 · **홈(중앙 FAB)** · 마이. (구 '일정' → **'로드맵'** 리네임: 라벨 + 지도 아이콘, 기능·라우트명 동일 `Career Achievement Weekly Schedule`)
- **커뮤니티·커리어**: 나브에서 제거하되 **코드·라우트·아이콘 보존**. `packages/core/src/shared/config/features.ts`(`community:false, career:false`) 플래그로만 제어 → 재오픈 시 flip.
- **딥링크 차단**: `stubRoutes.ts`의 `/career-hub`·`/community`에 `beforeEnter` 가드 → 플래그 off면 홈 리다이렉트.
- 구현: `shared/components/BottomNav.vue`(navItems를 `visibleNavItems` computed로 필터). i18n 미도입이라 라벨은 인라인 문자열, Tabler 미사용이라 아이콘은 인라인 SVG.
- 배포: 커밋 eafbcf1(+27076ba 사이드 탭 세로정렬) → main push → 스테이징(test.lighthouse.career) 반영.
- **prod 반영 완료 (2026-08-07, `v0.1.4`)**: app.lighthouse.career 배포 확인 — 아래 참조.

---

## 프로덕션 릴리스 `v0.1.10` (2026-09-17) — 뒤로가기 로그아웃 수정

`0662a9b`(R5 개정: 가입 직후 뒤로가기 한 번에 로그아웃되던 문제) + `afab9be`(로그인 화면 카카오 진입점).
run 35182966911 success.

> ⚠️ **2026-09-17 일지의 '배포' 표에는 이 태그가 빠져 있다.** v0.1.9 까지만 적혀 있어
> 2026-09-21 세션에서 "최신 태그 = v0.1.9"로 잘못 알고 시작했다. 태그는 일지가 아니라
> `git tag --sort=-v:refname` 으로 확인할 것.

프로덕션 메인청크: `index-CcbA4u2y.js`

---

## 프로덕션 릴리스 `v0.1.11` (2026-09-25) — 구글 소셜 로그인 출시

| 커밋 | 내용 |
|---|---|
| `ada4ae9` | 구글 버튼을 `providers` 플래그에 연결 (하드코딩된 '준비 중' 제거) |
| `9c9b81e` | 소셜 로그인 실패 문구에서 제공자 이름 제거 (`OAuthReturnPage`) |
| `d692941` | `inactive` 에러 문구 추가 (비활성 계정 소셜 로그인 차단 대응) |

프로덕션 메인청크: **`index-E7qK2KZM.js`** (v0.1.10 = `index-CcbA4u2y.js`)
실측: `AuthPage-7qPTfRcq.js` 가 `e.value.google?p("google"):m("구글")` — providers 연결 확인.
`OAuthReturnPage-D8SwwdjO.js` 에 '카카오' 잔재 0건.

### 2026-09-23 에 일부러 멈춰 세웠던 이유와, 실제로 걸린 것

구글 동의 화면이 '테스트 중'이면 버튼은 보이는데 테스트 사용자 외에는 `access_denied` 다.
**보이는데 안 되는 기능**은 '준비 중' alert 보다 나쁘다고 판단해 태그를 미뤘다.

⚠️ **그때 적어둔 "scope 가 비민감이라 검토 없이 즉시 게시" 는 불완전했다.**
구글 *검토(verification)* 가 불필요한 것은 맞지만, **게시 자체가 브랜딩 필수항목을 먼저 요구한다.**
실제로 막혔고, 푸는 데 2026-09-25 하루가 더 들었다. 자세한 것은 그날 일지 참조.

게시 최소 조합: 앱 이름 + 지원 이메일 + **홈페이지 URL** + **개인정보처리방침 URL**
+ 승인된 도메인 + 개발자 연락처.

⚠️ **홈페이지 URL 에 `app.lighthouse.career` 를 넣으면 안 된다.** 진입가드가 토큰 없으면
`/onboarding` 으로 보내서 "로그인 페이지가 홈페이지보다 먼저 표시됨" 에 걸리고, 앱 셸이라
초기 HTML 가시 텍스트가 10자뿐이라 "앱의 목적 설명 없음" 에도 걸린다.
**랜딩(`https://www.lighthouse.career`)을 넣어야 한다** — 구글은 홈페이지가 마케팅 사이트여도
되고 승인된 도메인과 같을 필요도 없다고 명시한다.

⚠️ **로고는 업로드하지 말 것.** 외부 프로덕션 앱이 로고를 올리면 brand-verification 이 붙는다.

---

## 프로덕션 릴리스 `v0.1.4` (2026-08-07)

`v0.1.3` 이후 3커밋을 본서비스(app.lighthouse.career)에 반영.

| 항목 | 내용 |
|------|------|
| 태그 | `v0.1.4` (annotated) |
| 워크플로우 | `deploy-app` run 31155237880 — success (43s) |
| 경로 | build → S3 `lighthouse-career-app` → CF `E3LGZIV007TKVC` 무효화 |
| 검증 | 프로덕션 index.html이 로컬 빌드와 동일한 메인 청크(`index-Br-PUT0x.js`) 참조, HTTP 200 |

**포함 변경**
- 하단 나브 3탭 축소 + '일정'→'로드맵' 리네임 (위 섹션)
- 하단 나브 사이드 탭 세로 정렬 (`align-items: flex-end` → `center`)
- `/main/before` 스테퍼: 완료된 단계는 설명 대신 **결과 한 줄** 표시(검사 유형 / 목표진로명 / 계획명)
- `CareerDesignPlanWritePage`: **종료(완료)일 미입력 시 '다음으로' 비활성화** — 날짜 없이 다음 단계 진입 방지

**참고**: 워크플로우가 쓰는 `actions/checkout@v4` 등이 Node 20 타깃이라 러너가 Node 24로 강제 실행 중(deprecation 경고). 동작 영향은 없으나 액션 버전 상향 권장. `deploy-test.yml`도 동일.

---

## 프로덕션 릴리스 `v0.1.5` (2026-08-07) — 잔재 페이지 `/main` 제거

### 배경
`/main`(설계 후 메인)은 `"준비 중인 페이지입니다"`만 렌더하는 23줄짜리 플레이스홀더였는데,
진입가드(`shared/router/app.ts`)와 로그인 후 리다이렉트(`AuthPage.vue`)가 **활성 plan 보유자를 전부 여기로** 보내고 있었다.

> 단, "깨진 경로"는 아니었다. `/main`에 `meta.showBottomNav: true`가 있고 하단 나브 노출 3조건
> (`showBottomNav` && `isLoggedIn` && `hasActivePlan`)이 이 상황에서 전부 참이라 나브가 정상 렌더됐고,
> 홈 탭을 누르면 곧바로 진로달성으로 이동 가능했다. 실제 영향은 "앱 열 때마다 군더더기 한 탭 + 나쁜 첫인상" 수준.

**판단(사용자)**: 진로달성(`/career-achievement`)이 사실상 설계 후 메인이고 `/main`은 쓸모없는 잔재 → 일원화.

### 변경 (8파일, +11 / -97)
| 파일 | 변경 |
|---|---|
| `modules/survey/survey.routes.ts` | `/main`을 `redirect: '/career-achievement'`로 교체. 컴포넌트·name `'Main'`·meta `mainState` 제거 |
| `shared/router/app.ts` | 진입가드 `hasActivePlan ? '/career-achievement' : '/main/before'` |
| `modules/onboarding/pages/AuthPage.vue` | 로그인 후 replace 목적지 동일 변경 |
| `shared/composables/useHardwareBack.ts` | `ROOT_PATHS` → `['/', '/career-achievement', '/main/before', '/onboarding']` |
| `modules/survey/pages/HomePage.vue` | test 셸 dev 런처의 '메인 페이지' 전/후 선택 모달 제거 → `메인 페이지(설계 전)` 단일 항목 |
| 삭제 | `survey/pages/MainPage.vue`, `appearance/modules/survey/MainPage.scss` (+ `styles.scss`의 `@use`) |

**라우트를 지우지 않고 redirect로 남긴 이유**: PWA `start_url`·북마크·기존 히스토리가 `/main`을 가리킬 수 있고,
S3+CloudFront SPA fallback 구조에서 매칭 라우트가 없으면 빈 화면이 되기 때문.

**곁다리 수정**: `ROOT_PATHS`에 `/main/before`를 새로 추가했다. 그간 설계 전 메인이 빠져 있어
안드로이드 하드웨어 백에서 루트 취급을 못 받았다(종료 확인 없이 그냥 뒤로 감).

### 배포·검증
| 항목 | 내용 |
|---|---|
| 커밋 / 태그 | `a82c689` → `v0.1.5` |
| 스테이징 | `deploy-test` run 31157015624 — success |
| 프로덕션 | `deploy-app` run 31157118160 — success (40s) |

빌드 산출물 실측(프로덕션 `index-BlCd-V4X.js`, 로컬 빌드와 해시 일치):
- `path:"/main",redirect:"/career-achievement"` ✓
- `hasActivePlan?"/career-achievement":"/main/before"` ✓ (index·AuthPage 두 청크 모두)
- `ROOT_PATHS` = `["/","/career-achievement","/main/before","/onboarding"]` ✓
- 플레이스홀더 문구 "준비 중인 페이지입니다" 전 자산에서 소멸, PWA precache 135 → 134 entries

> 참고: 구 청크 URL(`/assets/MainPage-*.js`)을 직접 치면 HTTP 200이 나오는데, S3에서는 이미 삭제됐고
> CloudFront의 SPA fallback이 `index.html`을 돌려주는 것이다(`content-type: text/html`). 정상 동작.

---

## 프로덕션 릴리스 `v0.1.6` (2026-08-17) — 진로백과 024101 3개 탭 채우기

광고·홍보·마케팅전문가(`024101`) 상세의 후기·준비과정·채용 탭을 013601과 동일 수준으로 채움.
08-12 작업분이 미커밋으로 남아 있던 것을 커밋·배포하여 종료.

| 탭 | 변경 |
|---|---|
| 준비과정 | `SAMPLE_JOURNEYS_BY_JOB`에 024101 현직자 여정 3건(퍼포먼스 마케팅 / 대행사 AE / 브랜드 커뮤니케이션). 각 projects 7건 + routines 2건 |
| 채용 | `SAMPLE_POSTINGS_BY_JOB`에 024101 공고 3건(제일기획·무신사·당근). 마감일 미래 날짜 |
| 후기 | 코드 변경 없음. 프로덕션 Atlas `job_data.job_reviews`에 승인 더미 4건 시딩(08-12, 만족도 66/74/71/68). 롤백 마커 `adminNote: "seed:024101-dummy-20260812"` |

### 배포·검증
| 항목 | 내용 |
|---|---|
| 커밋 / 태그 | `217bb43` → `v0.1.6` |
| 스테이징 | `Deploy TEST` success — `EncyclopediaJobDetailPage-s4TV3CFD.js` |
| 프로덕션 | `Deploy PROD` run 32007955416 success — `index-B3RqrZrE.js` → `EncyclopediaJobDetailPage-DO35JUO9.js` |

라이브 실측: 프로덕션 청크에 제일기획·무신사·당근·"퍼포먼스 마케팅 리드" 포함 ✓,
`GET /api/job/024101/reviews` → count 4 · `adminNote` 미노출 ✓

### 남은 것
- **013601 채용공고 마감일이 과거 날짜**(2026-07-18/25)라 D-day 만료로 표시됨 — 갱신 여부 미결
- 준비과정·채용의 FE 하드코딩 구조 자체는 그대로(DB 이관 미착수)

---

## 새 프로젝트 추가 2단계 분리 (2026-08-27)

`/career-design/project/new` 한 화면에서 '주차 추가' 버튼으로 커리큘럼을 직접 쌓던 방식을 둘로 나눴다.

| 단계 | 경로 | 내용 |
|---|---|---|
| 1 | `/career-design/project/new` (기존) | 커리큘럼 섹션 제거 → **프로젝트 기간 스테퍼**(−/+, 1~52주, 기본 4주). CTA `추가하기` → `다음` |
| 2 | `/career-design/project/curriculum` (신규) | 주차 수만큼 카드 자동 생성, 제목 기본값 `"{프로젝트명} - n주차"`. 제목 수정·항목 추가 후 저장 |

커리큘럼이 '선택'에서 **필수 단계**로 바뀌었다. 제목이 기본값으로 차 있어 그냥 넘겨도 빈 값이 안 된다.

### 변경 파일
| 파일 | 내용 |
|---|---|
| `pages/CareerDesignProjectWritePage.vue` | 커리큘럼 섹션·주차 편집 함수 제거, 기간 스테퍼 추가 |
| `pages/CareerDesignProjectCurriculumPage.vue` (NEW) | 2단계 전체 |
| `composables/useProjectCurriculum.ts` (NEW) | `MIN/MAX/DEFAULT_WEEKS`, `clampWeeks`, `defaultWeekTitle`, `syncCurriculumLength` |
| `career-design.routes.ts` | `/project/curriculum` — **`/project/:id` 보다 앞에** 둬야 `:id`로 매칭되지 않음 |
| `composables/useCareerDesign.ts` | `draftProject` 초기값·`resetDraftProject`에 `weeks` |
| `pages/CareerDesignProjectsPage.vue` | 수정 진입 시 `weeks`를 `curriculum.length`에서 복원 |

### ⚠️ 서버는 `weeks`를 저장하지 않는다
`syncAddProject`/`syncUpdateProject`가 서버로 보내는 건 `curriculum`뿐이다.
`Project.weeks`는 타입에만 있고 템플릿 더미데이터에서만 쓰였다.
→ **수정 재진입 시 기간은 `curriculum.length`에서 유도**한다. 서버 필드가 필요해지면 `lighthouse-api` 별도 작업.

### 함정 2건 (브라우저 실측으로 발견)
1. **입력 유실** — 2단계가 커리큘럼을 로컬 `ref`로 들고 있으면 기간 고치러 1단계 다녀오는 사이 항목이 날아간다.
   → `draftProject.curriculum`에 직접 쓴다. draft 자동저장(R3, `lh_cd_draft`)에도 실린다.
2. **저장 후 엉뚱한 화면** — `safeBack`은 히스토리를 되감으므로 단계가 늘어나면 목록이 아니라 1단계로 간다.
   → `router.replace('/career-design/plan/projects')`.

### 배포·검증
| 항목 | 내용 |
|---|---|
| 커밋 / 태그 | `dbaba72` → 머지 `4755e0c` → **`v0.1.7`** |
| 스테이징 | `Deploy TEST` run 33043783828 **success** |
| 프로덕션 | `Deploy PROD` run 33044088117 **success** |

라이브 실측(test.lighthouse.career): `index-DGH377r1.js` → `CareerDesignProjectCurriculumPage-CRRSmL1m.js` 청크에
"주차별 커리큘럼"·"주차 제목은 기본값이 채워져"·"항목 입력 후 Enter" 포함 ✓.
`CareerDesignProjectWritePage-CsmpoNxj.js`에 "프로젝트 기간"·"몇 주차 계획으로 만들까요" 포함,
구버전 "주차 추가"·"주차별 학습 내용을 추가해보세요" 제거 확인 ✓

프로덕션 실측(app.lighthouse.career): `index-BfFB_4Do.js` →
`CareerDesignProjectCurriculumPage-UDaXvjmi.js` 청크 존재 ✓,
`CareerDesignProjectWritePage-BLUME6XP.js`에 "프로젝트 기간"·"몇 주차 계획으로 만들까요" 포함,
구버전 "주차 추가" 제거 ✓

### v0.1.7 에 함께 실린 것 — 진로백과 스타일 분리
`dev`에만 있던 스타일 분리 리팩터링이 이 릴리스로 **배포 라인에 처음** 올라갔다.
프로덕션 전역 CSS `index-Chrwhc2v.css`(123KB)에 encyclopedia 스타일 포함 확인,
`EncyclopediaJobDetailPage-DFw-TNmL.js`에 제일기획·무신사·당근·"퍼포먼스 마케팅 리드" 잔존 확인,
라이브 화면에서 024101 채용 탭 공고 3건 정상 렌더 ✓ (스타일 유실 없음)

---

## 브랜치 정리 — `main` ↔ `dev` 동일화 (2026-08-27)

`dev`가 `main`보다 divergent한 채 방치돼 있었다(dev 6커밋 / main 4커밋, 공통조상 `d912512`).
양방향 머지로 **두 브랜치를 동일 상태(`4755e0c`, 트리 `90cbd59`)로** 맞췄다.

| 방향 | 방식 | 결과 |
|---|---|---|
| main → dev | `git merge main` | 머지커밋 `4755e0c`, 충돌 0건 |
| dev → main | `git merge --ff-only dev` | fast-forward |

`main`의 4커밋(하단나브 3탭·나브정렬·`/main` 제거·024101 더미데이터)과
`dev`의 진로백과 스타일 분리(`.vue`의 `<style>` → `appearance/modules/encyclopedia/*.scss`)가
겹치는 파일이 없어 충돌이 나지 않았다.

### 클린 머지 ≠ 정상
git이 조용히 합쳐도 한쪽이 증발할 수 있어 파일 단위로 대조했다.
main이 건드린 19개 중 16개 byte-identical, 삭제 2건 정상 반영, 나머지 3건(`styles.scss`,
`Preparation/RecruitmentTab.vue`)은 dev도 손댄 파일로 양쪽 작업이 모두 살아있음을 확인.

### ⚠️ 머지 직후의 sass 에러는 코드 버그가 아니다
```
[sass] Can't find stylesheet to import.  @use './modules/survey/MainPage.scss';  ← styles.scss 4:1
```
`a82c689`가 `MainPage.scss`와 그 `@use` 줄을 함께 지웠으므로 디스크는 정합하다.
정체는 **머지 이전에 띄워둔 dev 서버**가 옛 `styles.scss`를 모듈 그래프에 들고 있던 것.
에러가 가리키는 4번 줄이 현재 파일에 없다는 게 증거. → **dev 서버 재시작으로 해결.**
브랜치를 오래 갈라둔 뒤 머지하면 실행 중인 dev 서버는 반드시 한 번 헛돈다. 머지 후 재시작이 기본.


---

## 타임라인 배치 월별 → 주차별 전환 (2026-08-28, `v0.1.8`)

`/career-design/complete`의 배치 단위를 월에서 주차로 바꿨다. 구현은 8/27, 배포는 8/28.
FE와 서버 스키마가 함께 바뀌므로 **서버(`lighthouse-api` `cce2853`) 먼저, FE 나중** 순서로 배포했다.

### 주차 규칙 — `usePlanTimeline`이 정본
- 한 주 = **월요일~일요일**. 그 주는 **월요일이 속한 달**에 귀속
- → 한 달의 주차 수 = 그 달의 월요일 개수 = **항상 4 또는 5**
- → 모든 주가 정확히 7일 ⇒ "n주 프로젝트 = n×7일"이 배치 위치와 무관하게 보장
- 1일이 주 중간이면 그 며칠은 전달 마지막 주 (2026-08-01 토 → **7월 4주차**)
- `reviewDay`는 여전히 주 경계가 아니다

대안이던 "짧은 주도 그 달 1주차"안은 6주차가 생기고(2026~2099 중 191개월) 프로젝트 실기간이
배치 위치마다 달라져(3주 프로젝트가 16~21일) 커리큘럼 주차와 날짜가 어긋난다.

`data/month-weeks.ts`는 2026~2099 888개월 테이블(`scripts/generate-month-weeks.mjs`로 생성, 멱등).
2100년 이후는 `weeksInMonth` 즉석 계산으로 fallback.

### 주요 변경
| 파일 | 내용 |
|---|---|
| `composables/usePlanTimeline.ts` (NEW) | 주차 계산 정본 |
| `types/career-design.ts` | `TimelineSlot.month: string` → `week: number`. `WeekCurriculum.description` 추가 |
| `CareerDesignCompletePage.vue` | 계획 기간만큼 고정된 주차 행, 겹침 허용(다중 레인), 계획 끝 넘는 배치 비활성, 행 라벨 "8월 1주차" + 달 경계 구분선, 바에 그 주차 커리큘럼 설명 표시 |
| `CareerDesignProjectCurriculumPage.vue` | 항목 목록·추가버튼 제거 → **설명 textarea 1개**. 투명해서 안 보이던 주차 제목 input에 옅은 배경 부여 |
| `useAchievement.ts` / `useWeeklySchedule.ts` | 월 라벨 파싱 제거 → 날짜 기준. `curriculumWeek = 계획주차 − 시작주차 + 1`로 단순화 |

**시작주만 저장하고 점유 구간은 저장하지 않는다.** 저장하면 프로젝트 기간을 고쳤을 때 둘이 어긋난다.

### 🐛 타임라인 슬롯의 stale 프로젝트 복사본
슬롯이 배치 시점의 프로젝트 **복사본**을 들고 있었다. `draftPlan.projects`와 메모리상으론 같은
참조지만 **localStorage 복원(`lh_cd_draft`)이나 `loadPlanFromApi`를 거치면 별개 객체로 갈라진다.**
→ 배치 후 커리큘럼·기간을 고쳐도 타임라인과 진로달성이 옛 값을 봤다.

`resolveProject(p, projects)`로 슬롯의 프로젝트를 **항상 id로 원본에서 다시 집어오게** 고쳤다.
커리큘럼 표시 요청이 없었으면 안 드러났을 뿐, **기간 변경이 반영되지 않는** 더 넓은 문제였다.

### 배포·검증
| 항목 | 내용 |
|---|---|
| 커밋 / 태그 | `8438439` (main=dev) → **`v0.1.8`** |
| 스테이징 | `Deploy TEST` run 33147620244 **success** |
| 프로덕션 | `Deploy PROD` run 33148109016 **success** |
| 서버 | `lighthouse-api` `cce2853`, run 33147384945 success |

라이브 실측: test/app 양쪽 `CareerDesignProjectCurriculumPage` 청크에 신규 placeholder
"이 주차에 무엇을 할지 적어보세요" 존재 ✓, 구 "항목" UI 문구 0건 ✓,
`CareerDesignCompletePage`에 "주차" 6건, index 청크에 month-weeks 테이블 포함 ✓

### ⚠️ 배포하며 드러난 것 두 가지
1. **8/27 로그가 기록한 단위테스트가 레포에 없다.** "주차규칙 29건 / 주간일정 11건 통과"로
   남아 있지만 spec 파일이 없어 재실행 불가였다. 핵심 명제(월별 주차 수 = 그 달 월요일 개수)만
   독립 계산으로 888개월 전수 대조해 대체했다(불일치 0건, 5주차 달 309개월).
   → **같은 날 해결**: `usePlanTimeline.spec.ts`(34건) + `useWeeklySchedule.spec.ts`(16건)
   총 50건을 레포에 심었다(`dbfdfb4`). 돌연변이 검증(구 규칙 복원 시 15건 실패)까지 확인.
2. ~~**루트 `pnpm type-check`는 2건 실패한다**~~ — 모노레포 전환 잔재였다.
   `vitest.config.ts`가 없는 루트 `./vite.config`를 참조하고 `tsconfig.vitest.json`의 include 대상이 0개.
   **`dbfdfb4`에서 해결 → 이제 루트 `pnpm type-check` 0건, `pnpm test` 50건.**

> 번들 실측 시 `grep -c`를 믿지 말 것. minify된 청크는 한 줄이라 매칭 **줄** 수가 항상 1이다.
> `grep -o | wc -l`로 세야 한다.


---

## ⚠️ envDir 누락 — 로컬 빌드에 API base URL 이 없었다 (2026-08-28, `dbfdfb4`)

`apps/*/vite.config.ts` 에 **`envDir` 이 없어** Vite 가 각 앱 디렉터리(`apps/app`, `apps/test`)에서만
env 파일을 찾았다. `.env.production` 은 모노레포 **루트**에 있으므로 무시됐고,
로컬 빌드는 `VITE_API` 가 `undefined` 인 채로 만들어지고 있었다.

```
grep -o 'api.lighthouse.career' apps/app/dist/assets/index-*.js   # → 0건
```

CI 는 워크플로우(`deploy-test.yml`/`deploy-app.yml`)가 `VITE_API` 를 직접 주입해서 통과할 뿐이었다.
"로컬 빌드 해시 ≠ 라이브 해시" 는 이것의 부산물이다.

**조치**: 두 앱의 vite.config 에 `envDir` = 모노레포 루트(`publicDir` 과 같은 패턴).

| | 로컬 | 라이브 |
|---|---|---|
| prod | `index-CCgTL8Du.js` | `index-CCgTL8Du.js` |
| test | `index-B4Dr35q3.js` | `index-B4Dr35q3.js` |

> 함정은 루트에 `.env.production` 이 **있는데도** 안 먹는다는 것이다. 파일이 보이니 읽힌다고 믿게 된다.
> pnpm workspaces + Vite 조합에서 `envDir` 을 명시하지 않으면 기준은 앱 디렉터리다.

→ 이제 로컬 `pnpm build:app` 산출 해시를 라이브와 대조하는 검증법이 실제로 통한다.

## 테스트 (2026-08-28 신설)

`pnpm test` (vitest). 대상은 `packages/core/src/**/__tests__/**/*.spec.ts`.

| spec | 건수 | 범위 |
|---|---|---|
| `career-design/__tests__/usePlanTimeline.spec.ts` | 34 | 주 경계, month-weeks 888개월 전수, 주차↔날짜 왕복, 넘침·겹침, stale 복사본 방어 |
| `career-achievement/__tests__/useWeeklySchedule.spec.ts` | 16 | reviewDay 가 경계가 아님, 커리큘럼 매핑, 계획 밖 날짜 클램프 |

`tsconfig.vitest.json` include 에 `packages/core/src/env.d.ts` 가 필요하다 —
테스트가 `useWeeklySchedule` → `@/shared/api` 를 끌어오는데 거기서 `import.meta.env` 를 쓴다.


## 진로백과 후기 탭 보완 (2026-10-15, `12e6185` — 같은 날 운영 `v0.1.17`에 포함. 예전 표기 '스테이징만'은 2026-11-17 바로잡음)

- 현직자 후기(랜딩 연구 설문 → 어드민 승인)가 싣는 값 표시: 경력 배지 "현직 3~5년", 선택 서술 '준비'·'하루'
- ⚠️ 성격 태그 이름이 **옛 표기**(C 성실성·S 민감성·I 지성 …)로 남아 결과 화면과 달랐다 → 검사 결과와 같은 이름으로 정정
- 실데이터 현황: `job_reviews` 8건 = 전부 어드민 더미. 진짜 후기는 연구 설문 경로로만 들어온다


## 자기이해 흥미 화면 글씨 정리 (2026-11-06, `8175acd` — `dev` 브랜치에만. main(스테이징)·운영 미반영, 2026-11-17 확인)

- 항목 버튼 Pretendard 적용(Arial 로 나오던 것), 분야명 16px, 설명 모바일 14px·데스크탑 13px, 선택 체크 표시
- 문구는 같은 날 DB 에서 수정: `research/question-edits/2026-11-06/`
- 남은 것: ~~가치관 카드(`.pq-card`) 글꼴 확인~~(2026-11-15 해결), iPhone Safari 실기기 확인

## 자기이해 가치관·업무환경 화면 사진 제거 + 헤더 한 줄 (2026-11-15, `31c9f15`·`7034b3e`·`f21b9b1` — `dev` 브랜치에만. main(스테이징)·운영 미반영, 2026-11-17 확인)

- 가치관(T23, `PriorityQuestion.vue`): 문장 목록 + 왼쪽 순위 원(노랑), 위쪽 슬롯·사진 제거, 가치관 이름은 넣지 않음. 지시문은 흥미 화면과 같게, 데스크탑만 지시문→목록 32px
- 업무환경(T3, `ThreeChoiceQuestion.vue`): 단계 세로 목록 + 왼쪽 단계 숫자 원(노랑), 사진·파트 상자 제거, 소제목 '1 · 소통 강도'(영역색 글자)
- 헤더(`SurveyHeader.vue`): '업무환경' 한 줄, `--geunmu` 예외 삭제
- 검사 문항 버튼은 이제 모두 노랑 선택 + `font-family: inherit` + 결과지 회색 토큰(흥미·가치관·업무환경)
- 그림 정리(`0b8df76`): `public/t3_img` 삭제. `public/t23_img` 는 랜딩 /survey 가 app 도메인에서 불러와 유지, PWA 미리 받기에서만 제외
- 남은 것: iPhone Safari 실기기 확인, 랜딩이 t23 그림을 자기 도메인으로 옮기면 앱 t23_img 삭제

### 로그 개편 · 달성 홈 다듬기 (2026-11-30, **운영 v0.1.58** — main `33e3c3b`)
- **로그(#98):** ‹ 달 › 넘기기(계획 시작 달 ~ 이번 달) · 위 숫자는 그 달의 기록 수·쌓은 시간·기록한 날 · 기록한 날 달력 · 날짜로 묶은 한 줄 목록(사진은 오른쪽 작은 그림).
- **기록 상세**(`/career-achievement/records/<날짜>/<종류>/<번호>`, `CareerAchievementRecordDetailPage`): 이름·분류는 기록에 저장된 값 먼저. 한 일 = 그 기록이 체크한 할 일 + 직접 적은 줄(옛 기록은 메모를 줄로 나눠). 고치기(`?edit=1` — 집중한 시간·처음 저장 시각은 그대로) · 지우기 = 홈 '완료 취소'와 같은 동작(`useRecordUndo`, 그 기록이 체크한 칸만 되돌림, 칸이 없는 옛 기록은 마지막 칸). 바로 집중 기록도 한 줄·이어지는 프로젝트 고치기·지우기. 홈 '기록 보기'는 상세로.
- **기록 작성:** 맨 위 '오늘 한 일'(그 주 할 일 네모 체크 — 안 한 첫 칸 미리 체크 · 직접 적는 줄) → 메모 → 민감 정보 안내 한 줄 → 체감난이도·사진. 머리는 '프로젝트 N주차 · 제목'(커리큘럼 주차), 상세의 'N주차'는 계획 주차.
- **달성 홈(#94·#112):** 이번 주 목표에 할 일이 없는 프로젝트도 놓인 날 수로 '0/9번' · 7일이 아닌 첫 주는 '첫 주 목표'·'첫 주 2/13번' · 할 일이 빈 주의 주차 제목 · 홈 입구 '+ 새 프로젝트'·'+ 새 루틴'(바로 저장) · 계획 수정 안 '목록에 넣기' · 집중 화면 '다 했어요' · 로드맵 '이 프로젝트 빼기'(빨강 확인, '함께 하던 루틴도 끝내기' 체크).
- 계산: `lib/recordLog.ts`(한 일 자르기 — 서버 `cleanDoneItems` 사본) · `lib/weekGoal.ts` · `lib/dropProject.ts`. 시험 742.
- 남은 것: 주간 일정·주간결산에서 일을 빼는 길은 아직 체크한 칸을 되돌리지 않는다(Backlog).
- 스테이징 QA 뒤 고침(33e3c3b): 계획 시작 달에 'N월부터 기록했어요' · 색만 있고 기록 없는 날을 누르면 'N월 N일 — 루틴 2개를 끝냈어요 · 남긴 기록은 없어요' · 기록 지우기 확인 빨강(ConfirmSheet `danger`) · 기록 작성 머리 '집중한 시간 · 계획'(recordTimeText).

### 오늘 하루는 쉴래요 (2026-11-30, **운영 v0.1.59** — main `64c4d19`)
- 홈 맨 아래 작은 줄(할 일 남은 날만) → 확인 시트(할 일마다 옮길 날·그날 할 일 수, 시험 7일 안이면 시험 줄) → 쉬어 가는 날 카드·같은 날 취소 · 한 주 2번(다 쓰면 '일정 조정하기' 링크). 주간결산 찻잔·'쉬어 간 날 빼고'·지나간 날 바꾸기. `ui-free` 아이콘 찻잔. 계산 `lib/restDay.ts`, `useRestDay`, `RestDayFooter`·`RestDayCard`, `scheduleRebuild` 보정.

### 두 쉬기에 같은 원칙 (2026-11-30 밤 스테이징 → **운영 v0.1.60**(2026-12-05) — main `e88f77b`)
꾸준함을 칭찬하되, 쉰 것에 죄책감을 주지 않는다.
- **연속 달성:** 쉰 칸은 빼고 그날을 본다. 남은 칸이 없는 날은 건너뛴다. 지난 날을 셀 때, 쉬어 가기로 옮겨 온 칸은 그날 끝냈을 때만 센다(`streakItems`).
- **다 해낸 날:** 결산과 모아보기가 한 함수 `dayTally`를 쓴다. 쉰 칸을 뺀 뒤 칸이 남은 날만 센다.
- **화면 글**(`lib/restCopy.ts`)
  - 결산 맨 위 문장은 '이번 주도 끝까지 해냈어요!'
  - 쉰 날 인사는 '남은 할 일을 마쳤어요'(축하 그림 대신 체크)
  - 쉬기 시트에 '쉬어 가도 연속 달성은 · 끊기지 않아요'(연속 달성이 0이면 숨김)
  - 결산에 '월요일은 쉬어 갔어요 · 연속 달성은 이어졌어요'
- **기념 문장:** 연속 달성 7·14·30·50·100일에 'N일 연속으로 해냈어요!'를 띄운다. 쉬어 간 날이면 다음 '쉬지 않고 다 한 날'로 미룬다.
- **쉬어 간 날 통계:** '옮긴 칸 마침'을 최종 옮겨 간 날 기준으로 센다. 결산 stats에 `calc: 2`를 보낸다.
- 2026-12-05 운영 반영 확인: 운영 시작 파일 `index-czqd8VX-.js`에 바뀐 글 5종, 옛 글 '완벽에 가까운 한 주였어요' 0 · WebKit 390px 첫 화면 오류 0. 스테이징 사용성 확인(시험 계정): 쉬기 시트·쉬기 직후 칭찬·숫자·팝업 없음·쓰지 않는 말 0.

### 오늘 할 일 하나만 쉬기 (2026-12-05 main `c4486ae` → **운영 `v0.1.61`** 2026-12-28, 서버는 API 129)
- 홈 '오늘 할 일'의 안 끝낸 줄 이름 쪽을 누르면 작은 메뉴(`TaskMenuSheet`): 원래 버튼과 같은 일 · '오늘은 쉬어 가기'(이번 주 안 그 일이 없는 가장 가까운 날로, 루틴·과정은 그날만 건너뜀) · 안도 줄 · 한 주에 2개까지(하루 쉬기 2번과 따로 센다).
- 쉰 일은 '쉬어 가는 할 일 N개' 묶음과 '쉬기 취소'(그날 안·결산 전). 남은 칸이 그것 하나이고 끝낸 칸이 없으면 하루 쉬기 시트로 잇는다. 쉬기로 한 일은 미리 하기 후보에서 뺀다. 다시 만들기는 쉰 칸을 되살리지 않는다.
- 주간결산 1단계 '쉬어 간 할 일' 묶음(○요일에 했어요 — 미리 하기로 당겨 끝냈으면 실제로 한 날 · ○요일로 옮겼어요 · 못 했어요 · 건너뛰었어요), '쉬어 간 할 일 빼고' 표시, 모아보기 카드. stats에 restItems·restItemsSkipped·restItemsMovedDone.
- 계산 `lib/restDay.ts`(칸 하나 놓기를 하루 쉬기와 함께 씀 · restOnePlan · withRestOne · undoRestOne · chainOnes), 홈 연결 `useRestDay().one`. 쓰지 않는 말 시험은 진로달성 모듈 전체(주석 제외)를 훑는다. 시험 818.
- 배포 전 점검: 서버 240·앱↔서버 집계 계산 무작위 대조 차이 0 · 옛 앱의 items만 저장은 restItems를 지킨다 · 법률 조건 6가지 통과(처리방침 개정 없음).
- 옛 화면(v0.1.60)은 restItems를 모른다. 같은 계정으로 운영(app.)과 스테이징(test.)을 섞어 쓰면 하루 쉬기 취소·다시 만들기에서 표시가 어긋날 수 있다 — 팀 2주 시험은 한 계정을 test.에서만.
- 2026-12-23 스테이징 흐름 시험 · 12-25 QA 글 3가지 고침(`364cd86` — 쉬기 시트 할 일 수는 날짜마다 한 번 · 첫 주도 '한 주에 2개까지' · 새벽 줄에 넘어가는 시각) · 12-28 주간결산 글 대조(실계정 + 쉬기 장면을 꾸민 가짜 응답 12장면, 다른 곳 0) → 운영 `v0.1.61`.
- 다음(운영 뒤): 지난 주간결산 펼쳐 보기 + 결산 마지막 화면·로그 탭에서 모아보기로 가는 길(시안 확정 12-28).

### 시작 단계 측정 값 보내기 (2026-12-28 main `5edb9c5` → **운영 `v0.1.62`** 2026-12-30, 서버는 API 136)
- 목표 진로를 정할 때 `setFrom`을 보낸다: `lh_target_return`이 `/main/before`면 `journey`, `/career-design`이거나 진로설계에서 직접 적으면 `design`, 그 밖은 `browse`(`encyclopedia/lib/targetSetFrom.ts`).
- 계획을 만들 때(POST만) `origin`: 템플릿으로 시작 `edit` · 직접 설계 `manual`. 편집 사본(`DraftPlan`)에만 두고 새로 시작할 때 비운다. 화면 글·UI 변화 없음.
- `quick`(이대로 시작하기)·`return`(보던 직업 띠)은 걸음 ①-다 화면에서 보낸다. 시험 915.

### 지난 주간결산 펼쳐 보기 · 모아보기로 가는 길 둘 (2026-12-28 main `725ac4d`·`4a7f7ba`·`86db53e` → **운영 `v0.1.62`** 2026-12-30)
- 결산 모아보기 카드 위쪽을 누르면 그 주가 펼쳐진다: 요일 줄 · 쉬어 간 날/할 일 · 끝낸 항목 · 쌓은 시간·사진. 여러 장 펼치기, 펼친 상태는 기억하지 않음, 보기만(지난 날 바꾸기·결산하기 버튼 없음). 계산은 결산 1·2단계와 같은 함수(`useWeekRecap.ts`)를 쓴다.
- 카드 위 숫자는 결산 때 저장한 값, 펼친 칸은 지금 기록으로 다시 센다 — 결산 뒤 완료를 취소하면 둘이 어긋날 수 있다(정한 대로). 연속 달성은 마친 주만 저장값, 건너뛴 주엔 그 칸이 없다.
- 길 둘: 결산 5단계 '일정 조정하기' 아래 '지난 결산 모아보기 ›'(돌아오면 쓰던 다짐·만족도·메모 그대로) · 로그 탭 맨 위 '주간결산 모아보기 · n주'(0주면 숨김, 주 목록은 `lib/reviewWeeks.ts` 하나를 모아보기와 같이 씀).
- 시험 908(새 10) · 코드 리뷰 0건 · 스테이징 실계정(Chromium 390·320, WebKit) — 긴 항목 이름이 펼친 칸을 가로로 밀던 것을 카드·목록 열 폭 고정으로 고침(`4a7f7ba`·`86db53e`), 고친 뒤 넘침 0·금지어 0.
- 2026-12-05 같은 날 main `39de7af`: 진로설계 목표 진로 팝업의 직업 수 표기 538 → 537(운영 `v0.1.61`).


### 가입 뒤 시작 단계 걸음 ① — 재학생 계획 계산 · 학년 · 수능 (2026-12-10 main `cc5764e` → **운영 `v0.1.61`** 2026-12-28, 서버는 API 134)
- 재학생 예시 계획(`career-design/lib/situation.ts`): 남은 기간을 '학년 수 × 52주'가 아니라 학사 일정(3월~이듬해 2월)으로 센다. 졸업 전에 다 들어가지 않는 과정 중 걸음은 종류별로 다룬다(학교가 하는 걸음은 빼고 되돌리기 있음 · 면허 국가시험은 졸업 전에 고정 · 그 밖의 스스로 하는 걸음은 졸업 뒤로 옮기고 '옮김' 표시). 걸음 순서가 뒤집히지 않는다(실제 계획 자료로 4,965경우 어김 0). 과정에 딸린 걸음은 시험 날짜 칸을 숨긴다.
- 내 진로상황: 학년을 미리 채우지 않는다 · 학년 칩은 과정 연수까지(5·6년 과정) · 고등학생 학년 · 수능 시기의 고3·졸업생에게 "올해 수능을 봤어요?"(답은 저장하지 않고 화면 메모리에만, 계정이 바뀌면 비움). '봤어요'면 대학 과정은 다음 3월 1일부터 시작하고 원서 걸음은 2월 말까지로 줄인다.
- 템플릿 화면 시작 버튼 위 '첫 4주 오늘 할 일' 미리 보기.
- 주간결산: 놓인 커리큘럼 항목도 계획한 칸도 없던 주(대학 입학 전 빈 주 등)는 1쪽 '다음 걸음을 기다리는 한 주였어요', 2쪽 제목 '지금 N%까지 왔어요', 2쪽 빈 글 '이번 주는 배치된 할 일이 없어요'. 스스로 쉬어 간 주는 그대로 '쉬어 간 한 주였어요'.
- 시험 875(1 건너뜀) · 타입 검사 통과. 스테이징 번들에서 새 문구 확인.
- 하나 쉬기(`c4486ae`)·537 표기(`39de7af`)와 함께 운영 `v0.1.61`로 나갔다.
- 다음: 여정·빠른 길(걸음 ①-다).

### 기다림 과정 뒤 걸음 (2026-12-23 main `d21cc52`·`dcb31d0`·`c5692ce` → **운영 `v0.1.61`** 2026-12-28, 서버 자료는 API 135)
- 예시 계획에서 기다려야 하는 걸음(서버 칸 `waitGate` — 운전 경력 1·2년 등) 뒤의 걸음은 기다림이 끝난 뒤에 놓는다. 운전 경력 '2년 넘음'이면 1년 걸음도 해 둔 것으로 보고, 면허 기간이 지났으면 면허도 있는 것으로 본다(체크 상자를 계획과 맞춤).
- 옛 앱(v0.1.60)은 `waitGate`를 몰라 걸음을 잘못 놓을 수 있어 앱 태그를 먼저 내고 API를 냈다.

### test. 전용 QA 막대 (2026-12-30 main `aaf4abb` → 스테이징, 서버는 API 138, LHT-093)
- 시험 계정으로 로그인하면 왼쪽 아래에 보인다(`/api/qa/me`로 판단, 앱에 계정 주소 없음). 코드는 `packages/core/src/qa/`, `apps/test/src/main.ts`만 부른다.
- 날짜 옮기기(어제·내일·+1주·실제 오늘로, N주차는 리뷰 요일 기준) · 계정 상태 되돌리기(S0 가입 직후~S3 목표 정함, S5 진로달성 N주차) · 검사 자동 진행(시작·일시정지·속도·같은 답 다시, 마지막 쪽에서 멈춤).
- 운영 셸에서는 `/` 개발자 워크벤치와 `lh_dev_today` 읽기를 뺐다(테스트 셸 `/dev`에만). `deploy-app`이 `scripts/check-prod-bundle.mjs`로 운영 번들에 QA 코드가 없는지 본다.
