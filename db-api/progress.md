# DB API 진행상황

**프로젝트**: lighthouse-api
**스택**: Node.js + Express + MongoDB (Mongoose) + Docker
**배포**: ~~홈서버(port 3000) → CloudFront~~ → **AWS Lightsail 컨테이너(서울, port 8080)** → api.lighthouse.career (2026-06-25 클라우드 이전)
- 이미지: **Lightsail 자체 저장소** `:lighthouse-api.app.N`(2026-11-17~, 비공개). CI: `main push → Docker 빌드 → push-container-image → Lightsail 자동 재배포`. 그 전엔 공개 `ghcr.io/gwon6482/lighthouse-api`였다(폐기, 2026-11-17 삭제). 레포도 2026-11-17부터 비공개
- DB는 MongoDB Atlas(클라우드), 파일 업로드는 S3. 상세는 `devlog/2026-06-25.md`

> 자동로그인(2026-11-04, `25f8a85`): JWT 90일(env `JWT_EXPIRES_IN=90d`). `GET /api/auth/me` 가 발급 후 하루 지난 토큰이면 응답에 새 `token` 을 동봉 — 쓰는 동안 계속 연장. 리프레시 토큰·원격 로그아웃은 아직 없음

## 완성된 기능 ✅

### test. 전용 QA 막대 서버 (2026-12-30, API 138 `a9b5a16`, LHT-093)
- `GET /api/qa/me`·`POST /api/qa/state` — 서버 env `QA_ACCOUNTS`(정확한 주소 목록, 비면 모두 403)와 메일 확인 계정만. 자기 계정만 signup·survey·target·design 단계로 되돌린다(QA 리셋은 내 진로상황·하루 시작 설정도 지움). 시험 계정은 `x-qa-today`로 테스트 날짜를 쓰고(`scheduleReset.userTodayKey`), 탈퇴는 막히고, 메일은 보내지 않으며, 가입 설문 통계에서 빠진다(`notQaFilter`). 리셋 단계에 `target` 추가. 감사 기록 `via:'qa'`.

### 데이터가 생기고 지워지는 자리 (2026-11-27, API 125 `f789220`)
- **검사지 발급 기록 저장 중단**: 검사지를 열 때 접속 IP·브라우저 정보를 DB(`survey_data.survey_questionnaire`)에 남기던 것을 없앴다(읽는 곳이 없었음). 쌓인 935건은 백업(번호·시각만) 뒤 지우고 컬렉션을 없앴다.
- **검사 통계 한 장**: 제출 때마다 새 문서를 만들던 것을 최신 1건 덮어쓰기로(`rev` 판 번호로 동시 제출을 가림). 마지막 검사 번호는 남기지 않는다. `POST /api/survey/statistics/update`(부르는 곳 없던 예시)는 없앴다. 옛 문서 95건은 지웠다.
- **인증사진**: 달성 기록을 지우거나 사진을 바꾸면 S3 파일도 지운다(본인 폴더의 사진만, 같은 계정의 다른 기록이 쓰면 남김). 어느 기록에도 없던 사진 6개는 지웠다.
- **주간결산·직업인 진로과정 제출의 DB**: 모델이 DB를 정하지 않아 기본 DB(`test`)에 쌓이던 것을 `user_data`로 옮겼다(주간결산 9건 복사·대조 뒤 옛 자리 삭제).
- **연구 설문 응답 지우기**(처리방침 제6조): `GET`·`DELETE /api/admin/research/:respondent_id?contributions=unlink|delete` — 응답과 그 응답자의 직업 후기, 이어진 진로과정 제출(기본은 연결만 끊음).
- **관리자 접속 기록**: `admin_data.admin_audit` — 회원 삭제·리셋, 후기·진로과정·연구 응답·직업·참조데이터·문항 삭제와 사람의 데이터를 여는 관리 조회를 남긴다(관리자 구분값·일시·접속지 IP·처리한 회원 내부 번호·업무·개수). 400일 뒤 자동 삭제, 탈퇴로 지우지 않는다. 읽기 `GET /api/admin/audit`.
- 정리 스크립트: `scripts/cleanup-survey-questionnaire.js` · `cleanup-survey-statistics.js` · `cleanup-orphan-photos.js` · `migrate-test-db.js`(기본은 세기만, 지우기는 같은 실행의 백업과 함께).


### 인증 (Auth) — 2026-05-19 구현
| 엔드포인트 | 설명 |
|-----------|------|
| `POST /api/auth/register` | 회원가입 (이메일+비밀번호, JWT 발급) |
| `POST /api/auth/login` | 로그인 (JWT 발급, lastLoginAt 갱신) |
| `POST /api/auth/logout` | 로그아웃 (클라이언트 토큰 삭제 안내) |
| `GET /api/auth/me` | 현재 유저 정보 조회 (토큰 검증) |

**인증 방식**: JWT Bearer Token (90일 유효 + `/api/auth/me` 호출 때 연장 — 2026-11-04~, `process.env.JWT_SECRET`)
**구현 파일**: `middleware/auth.js`, `controllers/authController.js`, `routes/auth.js`
**테스트 계정**: 공개 문서에 적지 않는다(이 레포는 공개). 필요하면 오너에게 묻는다.

### 소셜 로그인 (OAuth) — 카카오 2026-09-10 / 구글 2026-09-17 배포
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/auth/providers` | 사용 가능한 소셜 로그인 목록. **FE 버튼 on/off 의 유일한 진실** |
| `GET /api/auth/kakao` | 카카오 인가 페이지로 302 (state = 서명된 10분 JWT) |
| `GET /api/auth/kakao/callback` | 코드→토큰→프로필→계정→우리 JWT 발급 후 FE 로 302 |
| `POST /api/auth/complete-profile` | 소셜 가입자의 위저드 완료 저장(name·age·gender·onboarding). 인증 필요 |
| `GET /api/auth/google` | 구글 동의 화면으로 302 (scope=openid email profile, prompt=select_account) |
| `GET /api/auth/google/callback` | 코드→토큰→userinfo→계정→우리 JWT 발급 후 FE 로 302 |

**구현 파일**: `controllers/oauthController.js`, `routes/auth.js`
**env**: 제공자별로 3개씩. 시크릿 2개는 GitHub Secrets, Redirect URI 는 deploy.yml 평문.
- 카카오: `KAKAO_REST_API_KEY`·`KAKAO_CLIENT_SECRET` + `KAKAO_REDIRECT_URI`
- 구글: `GOOGLE_CLIENT_ID`·`GOOGLE_CLIENT_SECRET` + `GOOGLE_REDIRECT_URI`
- 공통: `OAUTH_ALLOWED_ORIGINS`

셋 다 갖춰진 제공자만 켜진다(fail-closed). 하나라도 없으면 `providers` 가 false 를 보고하고
`/api/auth/<제공자>` 는 503 이다. **Redirect URI 를 평문으로 둔 이유**: 콘솔 등록값과 한 글자만
달라도 실패하는데(카카오 KOE006 / 구글 redirect_uri_mismatch) 값이 가려지면 대조를 못 한다.

> ⚠️ **시크릿 등록만으로는 서버에 안 들어간다.** `deploy.yml` 이 Lightsail 배포 스펙에
> env 를 한 줄씩 명시하는 구조다. 새 env 는 워크플로에도 추가해야 한다.
> 단 소셜 키(카카오·구글)는 `os.environ.get` 으로 읽어 미등록이면 항목을 뺀다 — `os.environ[]` 로 쓰면
> 키 넣기 전까지 배포 전체가 죽는다(`ADMIN_API_KEY` 와 의도가 반대).

> ⚠️ 소셜은 **콜백에서 계정이 이미 만들어진다.** 그래서 위저드 끝에서 `register` 를 부르면 409 다 —
> `complete-profile` 로 나머지를 채운다(검증은 `register` 와 같은 `buildOnboarding` 재사용).
> 카카오에서 받는 것은 **이메일·닉네임뿐**이고 나이·성별·진로답변은 위저드에서 받는다.

> ⚠️ 신원은 **카카오 회원번호(providerId)** 로만 판단한다. 이메일은 바뀔 수 있어 표시용 스냅샷일 뿐이고,
> 같은 이메일의 로컬 계정이 있어도 **자동 연결하지 않는다**(계정 탈취 경로) → `error=email_taken`.
> 이메일 동의는 선택이라 **이메일 없는 카카오 계정이 정상적으로 존재한다**(`email` 은 sparse unique).

#### 제공자가 늘어도 갈라지지 않게 (2026-09-17)

계정 정책은 `findOrCreateSocialUser` **한 곳**에 있다. 제공자는 `normalize<제공자>Profile` 로
응답 모양만 맞춰 넘긴다. 따로 두면 신원 판단·이메일 충돌·`lastLoginAt` 규칙이 반드시 갈라진다.
`signState`(state 서명)와 `issueAppToken`(우리 JWT)도 공통이다.

| | 카카오 | 구글 |
|---|---|---|
| 신원 식별자 | 회원번호(`id`) | `sub` |
| 이메일 채택 조건 | `is_email_valid && is_email_verified` | `email_verified` |
| 이름 | `kakao_account.profile.nickname` | `name` |
| scope | 콘솔 동의항목으로 정해짐(생략) | **필수** — `openid email profile` |
| 기타 | client_secret 기본 활성 | `prompt=select_account` 필수적으로 붙임 |

> ⚠️ 구글 `prompt=select_account` 가 없으면 브라우저에 구글 세션이 하나 있을 때
> **묻지도 않고** 그 계정으로 로그인되어 다른 계정으로 바꿀 방법이 없다.

> ⚠️ 미인증 이메일(`email_verified:false`)은 저장하지 않는다. 받으면 그 이메일의 주인이 아닌
> 계정이 우리 쪽 이메일 칸을 차지할 수 있다.

#### ⚠️ 복귀 URL 허용목록 — 로컬에서는 소셜 로그인을 검증할 수 없다 (2026-09-23)

`sanitizeReturnUrl` 은 `?redirect=` 가 `OAUTH_ALLOWED_ORIGINS` 밖이면 **에러가 아니라
기본값으로 대체**한다(오픈 리다이렉트 방지 — JWT 를 외부 도메인에 넘기지 않으려는 의도적 설계).

현재 값: `https://app.lighthouse.career,https://test.lighthouse.career` — **localhost 는 없다.**

그래서 로컬 FE(`localhost:5173`)에서 소셜 로그인을 누르면 **실패하지 않고 조용히
프로덕션으로 넘어가서 성공한다.**

```
localhost:5173 에서 시작
  → state.returnTo = https://app.lighthouse.career/onboarding/oauth  (localhost 가 잘림)
  → 콜백 후 프로덕션 app 에 로그인된 채 착지. 로컬은 토큰을 못 받는다
  → 위저드도 로컬 번들이 아니라 프로덕션 태그 시점 번들로 돈다
  → 신규 계정이 프로덕션 user_data.users 에 진짜로 생긴다
```

2026-09-21 에 실제로 이렇게 테스트 계정 1건이 프로덕션에 생겼다(이후 정리, 총 유저 31 → 28).

> **소셜 로그인 변경은 `test.lighthouse.career` 에 올려서 검증할 것.** 굳이 로컬이 필요하면
> `OAUTH_ALLOWED_ORIGINS` 에 `http://localhost:5173` 을 임시로 넣고 끝나면 뺀다.
> 프로덕션 허용목록에 개발 오리진을 상주시키지 말 것.

> ⚠️ 제공자측 에러(구글 `access_denied` 등)는 콜백에서 `req.query.error` 로 들어와
> **전부 `cancelled`** 로 뭉개진다. '테스트 사용자가 아님'과 '사용자가 취소함'이 구분되지 않는다.
> (2026-09-25 동의화면을 프로덕션 게시한 뒤로는 실질적으로 취소만 남는다)

> ⚠️ **비활성 계정 가드는 2026-09-25 에야 붙었다.** 그전까지 `authController.login` 은
> `isActive=false` 를 403 으로 막는데 `oauthController` 에는 검사가 **아예 없어서**,
> 비활성화된 계정이 카카오·구글로는 그대로 로그인됐다.
> 지금은 `findOrCreateSocialUser` 가 `INACTIVE` 를 돌려 `?error=inactive` 로 보낸다.

#### 가입 경로별 저장 위치 (2026-09-17 정리)

둘 다 `user_data.users` 의 같은 `User` 문서다. 갈리는 것은 **누가 채우느냐와 계정이 언제 생기느냐**다.

| User 필드 | 이메일 (`register` 1회) | 카카오 (콜백 + `complete-profile`) |
|---|---|---|
| `email` | 입력값 | 동의 시에만. 미동의면 **없음** |
| `passwordHash` | bcrypt(10) | **없음** → 이메일 로그인 영구 불가 |
| `authProviders` | `[{local, providerId: 이메일}]` | `[{kakao, providerId: 회원번호}]` |
| `name` | 위저드 입력 | 콜백이 닉네임으로 선채움 → 위저드에서 수정 |
| `age`·`gender` | 위저드 입력 | 콜백엔 없음 → `complete-profile` 에서만 |
| `onboarding` | `register` 본문에 동봉 | `complete-profile` 에서만 |
| `lastLoginAt` | `login` 이 갱신 | 콜백이 갱신 (2026-09-17 추가, 그 전엔 **안 찍혔다**) |
| 계정 생성 시점 | 위저드 **끝** | 위저드 **전**(콜백) |

> ⚠️ 카카오는 계정이 먼저 생기므로 위저드 도중 이탈하면 **나이·성별·진로답변이 빈 계정이 남는다.**
> 재진입 가드는 처음엔 `apps/app` 라우터에만 있어 test 셸에서 검증할 수 없었다.
> 2026-11-04(앱 `13798e1`)부터 두 셸이 같은 진입 분기(`shared/router/entryGuard.ts`)를 써서 test 셸에서도 확인된다.

> ⚠️ `lastLoginAt` 갱신은 `save()` 가 아니라 `updateOne` 이다. `save()` 는 문서 전체 검증을
> 다시 돌려서, 옛 계정에 스키마와 어긋난 값이 하나라도 있으면 **로그인 자체가 실패한다.**

**검증 공유**: 나이·성별은 `validateProfile`, 진로답변은 `buildOnboarding` 을 `register` 와
`completeProfile` 이 **같이 쓴다**(2026-09-17 통합). 그 전에는 `register` 에만 age 검증이 없어
잘못된 값이 400 이 아니라 **500**(Mongoose ValidationError)으로 샜다.
⚠️ 빈 문자열은 '보내지 않음'으로 통과시키므로 **대입부에도 `age !== ''` 가드가 필요하다**
(`Number('') === 0` → 스키마 `min:1` 위반).

### 관리자 — 가입 설문 분포 (2026-09-17 신규)

| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/admin/onboarding/stats` | 회원가입 Q1~Q3 답변 분포. `adminAuth`(x-admin-key) 뒤 |

### 관리자 — 회원 관리 (2026-09-25~26 신규)

| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/admin/users` | 회원 목록. page/limit(≤100)/search/provider/isActive + 딸린 데이터 건수 |
| `GET /api/admin/users/:uid` | 회원 상세. 가입설문·자기이해검사·진로탐색·진로설계 |
| `POST /api/admin/users/:uid/reset` | **단계별 리셋** `{stage: design\|survey\|signup}` |
| `DELETE /api/admin/users/:uid` | **영구 삭제** (되돌릴 수 없음) |

**구현 파일**: `controllers/adminUserController.js`, `services/userPurge.js`

삭제·리셋 규칙은 **`services/userPurge.js` 한 곳**에 있다. 본인 탈퇴(`DELETE /api/user`)도
같은 함수를 쓴다 — 따로 두면 컬렉션 추가 시 한쪽만 고쳐져 고아 데이터가 남는다.

**리셋 단계는 누적이다:**
`design`(계획·일정·달성·커리큘럼·S3사진) → `survey`(검사결과·추천·북마크·목표진로 + design)
→ `signup`(이름·나이·성별·가입설문 + survey + design)

> 🚨 **`signup` 리셋이 가입 위저드를 다시 띄우는 것은 소셜 계정뿐이다.**
> 앱 진입 가드가 `socialOnly && !onboarding.answeredAt` 일 때만 위저드로 보낸다.
> 이메일 계정은 `onboarding` 을 지워도 `/main/before` 로 간다. 응답의 `wizardWillShow` 로 알린다.

> ⚠️ 목록의 건수 집계는 **컬렉션당 aggregate 1회(총 4회)**. 유저마다 세면 N+1 이다.

> ⚠️ `search` 는 정규식 메타문자를 이스케이프한다. 입력을 그대로 넣으면 `(` 하나로 터지고 ReDoS 도 가능.

> ⚠️ 상세 조회에서 `passwordHash` 를 projection 으로 빼면 안 된다 — 빼놓고 `!!user.passwordHash` 로
> 판정해 **항상 false** 가 됐던 버그가 있었다(`df6cb04`). 값은 응답에 싣지 않는다(화이트리스트 구성).

> ⚠️ 유저 문서 갱신은 `save()` 가 아니라 `updateOne`. `save()` 는 문서 전체 검증을 다시 돌려서
> 옛 계정에 스키마와 어긋난 값이 있으면 리셋 자체가 실패한다.

> ⚠️ 가입 설문 **문구는 API 에 두지 않는다.** 숫자 코드만 내려준다. 정본은 FE `SignupWizardPage.vue`
> 이고 해석표는 어드민 `src/lib/onboardingLabels.ts` 하나뿐이다.

**구현 파일**: `controllers/onboardingStatsController.js`, `routes/admin.js`
**응답**: `{ total, answered, byStatus(1~4), byConcern(1~6), bySelfAwareness(1~3) }`
(선택되지 않은 코드도 0 으로 채워 보낸다 — 화면이 흔들리지 않게)

> ⚠️ **비율의 분모는 `total` 이 아니라 `answered` 다.** `onboarding` 필드는 2026-09-09 에 생겨서
> 그 전 가입자에겐 필드 자체가 없다(2026-09-17 실측: total 29 / onboarding 있음 0 / gender 있음 22).
> 전체를 분모로 잡으면 비율이 통째로 어긋난다.

> ⚠️ `byConcern` 합계는 `answered` 를 **넘을 수 있고 그게 정상**이다. Q2 는 복수 선택이라
> `$unwind` 로 세므로 '응답자 수'가 아니라 **'선택 수'**다.

> ⚠️ 선택지 **문구는 API 에 두지 않았다.** 값은 숫자 코드뿐이고 해석표의 정본은
> FE `SignupWizardPage.vue` 와 `models/User.js` 의 OnboardingSchema 주석이다.
> API 에 복사해두면 FE 가 문구를 바꿨을 때 조용히 어긋난다.

### 유저 (User)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/user/profile` | 내 프로필 조회 |
| `PUT /api/user/profile` | 설정 수정 (settings — theme/language/notifications) |
| `DELETE /api/user` | 계정 탈퇴 (**하드 삭제** — 2026-09-25 전환. 아래 주의 참조) |
| `POST /api/user/survey-results` | 설문 결과를 유저에 연결 |
| `GET /api/user/survey-results` | 내 설문 결과 목록 조회 |
| `GET /api/user/bookmarks` | 북마크 직업 목록 조회 (job_data join) |
| `POST /api/user/bookmarks/:jobCode` | 직업 북마크 추가 |
| `DELETE /api/user/bookmarks/:jobCode` | 직업 북마크 삭제 |
| `POST /api/user/recommended-jobs` | 종합 추천 직업 저장 (jobCodes 배열, 최대 30) |
| `POST /api/user/devices` | FCM 기기 토큰 등록/갱신 (deviceId 기준) |
| `DELETE /api/user/devices/:deviceId` | FCM 기기 토큰 제거 |
| `GET /api/user/target-career` | 목표 진로 조회 (2026-05-21) |
| `PUT /api/user/target-career` | 목표 진로 설정/변경/삭제 (2026-05-21) |
| `GET/PUT/DELETE /api/user/career-profile` | **내 진로상황**(2026-11-16, 운영) — `User.careerProfile{school, year(대학생 1~6 · 고등학생 1~3 — 2026-12-09 API 134부터. 지금 학년 숫자이고 마지막 칩은 그 과정의 마지막 학년. 그 전에는 대학생 1~4, 4=4학년 이상), major, relatedJobs[{jobCode,name}], has[{ref,name}], records[{id,kind,title,start,end,detail}], updatedAt}`. PUT 은 통째로 바꿈(정리 규칙 `services/careerProfile.js`, 학교·학년 틀리면 400, 목록의 잘못된 줄은 버림). GET 은 가입 때 답 `onboardingStatus` 도 준다. has 열쇠는 보편 `cp.번호`·전용 `계획코드:p.번호`, 겹침은 번호+이름. ⚠️ 처리방침에 적힌 항목(2026-11-23 시행) — 칸을 늘리면 처리방침도 |

**구현 파일**: `controllers/userController.js`, `routes/user.js`

#### ⚠️ 회원 탈퇴는 하드 삭제다 (2026-09-25 전환)

옛 구현은 `isActive=false` 만 찍고 문서를 그대로 뒀다. 그런데 개인정보처리방침이
"탈퇴 시 지체 없이 파기"라고 공개돼 있어 사실과 달랐다(법 제21조상 파기 의무).
소프트 삭제는 **같은 소셜 계정 재가입 충돌**의 원인이기도 했다.

| 대상 | 처리 | 키 |
|---|---|---|
| `user_data.users` | 삭제 | `uid` |
| `career_plans`/`weekly_schedules`/`achievement_records`/`curriculum_completions` | 삭제 | `userUid` |
| `survey_data.survey_results` | 삭제 | `survey_id ∈ User.surveyResults` **OR** `respondent_id == uid` |
| S3 `lighthouse-uploads` | 삭제 | 접두사 `uploads/achievements/<uid>/` |
| `job_data.job_reviews` | **익명화**(submitterEmail 만 비움) | `submitterEmail == user.email` |
| `public_career_plans` | **제외** | 유저 참조 없는 큐레이션 콘텐츠 |

> ⚠️ **삭제 순서: 딸린 것 먼저, `users` 문서 맨 마지막.** 중간 실패 시 계정이 남아 같은 토큰으로
> 재시도할 수 있다. 반대로 하면 재인증이 불가능해져 고아 데이터만 남는다.
> 트랜잭션은 쓰지 않는다 — S3 가 못 들어가고 DB 3개에 걸쳐 있다.

> ⚠️ `respondent_id` 는 클라이언트가 보내는 값이라 빌 수 있다. `survey_id` 와 **OR** 로 걸어야 한다.

> ⚠️ S3 는 **접두사 기준**으로 지운다. `photoUrl` 을 훑으면 presigned 업로드만 되고 DB 기록이
> 안 남은 **고아 파일**을 놓친다.

> ⚠️ 후기는 지우지 않는다. 본문은 다른 이용자가 보는 공개 정보이고 개인 식별자는
> `submitterEmail` 하나뿐이라 그것만 비운다.

> 앱 탈퇴 화면: 마이페이지 맨 아래 '계정' → `AccountDeleteSheet.vue`('삭제' 직접 입력)가 이 엔드포인트를 부른다 —
> 앱 `ba1c4ce`, 운영 `v0.1.16`(2026-10-05). (예전에 "FE 에 계정 삭제 UI 가 아직 없다"고 적혀 있었다 — 2026-11-17 바로잡음)

점검용 읽기 전용 스크립트: `scripts/inspect-deletion-scope.js`, `scripts/inspect-orphans.js`.
⚠️ 후자는 버킷을 **프로덕션 값으로 명시**한다 — `config/s3.js` 기본값(`lighthouse-career-fe`)에
맡기면 엉뚱한 버킷을 본다(프로덕션은 deploy.yml 이 `lighthouse-uploads` 주입).
**User 스키마**: `models/User.js` → `user_data.users` 컬렉션

#### User 스키마 주요 필드 (2026-05-21 기준)
```js
surveyResults:     [String]          // survey_id 참조
bookmarkedJobs:    [String]          // jobCode 참조
recommendedJobs:   [String]          // jobCode 참조 (최대 30)
targetCareer: {                      // 목표 진로 (2026-05-21 추가)
  refType: 'jobCode' | 'custom',     // 진로백과 직업 or 사용자 지정
  ref:     String                    // jobCode 또는 custom UID/이름
}
careerDesigns:     [String]          // 추후 careerDesign 컬렉션 UID
careerAchievements:[String]          // 추후 careerAchievement 컬렉션 UID
settings:          SettingsSchema
devices:           [DeviceSchema]
```

#### targetCareer API 동작 규칙
- `GET`: refType이 'jobCode'이면 job_info에서 title·classification 함께 반환
- `PUT body null 또는 ref 없음`: targetCareer 삭제
- `PUT refType='jobCode'`: jobCode 존재 여부 검증 후 저장
- `PUT refType='custom'`: 진로백과에 없는 직업명 자유 입력, 검증 없음

### 설문 (Survey)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/survey/form` | 설문지 조회 (survey_id 자동 생성, 시드 기반 셔플) |
| `POST /api/survey/response` | 응답 제출 + 통계 자동 업데이트. 로그인 제출은 바로 계정 연결, 비회원 제출은 `guestKey`(열람 키) 반환 + 24시간 TTL(2026-11-09) |
| `GET /api/survey/guest/:survey_id/analysis` | 비회원 결과 조회 — `x-guest-key` 필요(틀리면 404) |
| `DELETE /api/survey/guest/:survey_id` | 비회원 결과 즉시 삭제 — `x-guest-key` 필요 |
| `GET /api/survey/guest/:survey_id/job-groups` | 비회원 결과지 직무 맛보기 — 1위 직무 이름·직무 수·관련 직업 수만, `x-guest-key` 필요(2026-11-11) |
| `POST /api/survey/report` | 결과 보고서 (정규화/그룹통계/상위%) |
| `GET /api/survey/statistics` | 전체 통계 조회 |
| `GET /api/survey/result/list` | 응답 목록 (페이지네이션) |
| `GET /api/survey/analysis/:survey_id` | 설문 분석 결과 (personality_type 포함) |
| `GET /api/survey/t1-result/:survey_id` | T1 성격 유형 결과 |

#### 연구용 설문 수집 (2026-10-05 신설 · 10-12 이어 쓰기)

| 엔드포인트 | 설명 |
|-----------|------|
| `POST /api/survey/research/response` | **공개**, 레이트리밋 60회/10분/IP. 실무자 jobCode 필수. `respondent_id` 를 다시 보내면 **같은 문서 이어 쓰기**(200), 완주본 수정 409 |
| `GET /api/survey/research/result/:respondent_id` | **공개**. 완주본만(409). 앱 결과와 **같은 함수**(`buildSurveyAnalysis` · `runRecommend`)로 `{ completed_at, analysis, recommend(5), currentJob, reviewSubmitted }`. `reviewSubmitted`=실무자 후기 제출 여부(실무자 아니면 null, 2026-10-24~ — 랜딩 [직업 후기 남기기] 노출 기준). `completed_at`=완주 시각(PDF 결과지 검사일, 2026-10-14~). ⚠️ `submitted_at` 은 첫 중간 저장 시각 |
| `POST /api/survey/research/review` | **공개**, 레이트리밋 공유. 완주한 **실무자**만(403/409), 응답자당 1건(409). 직업·성격 태그(성격 상위 3)·경력은 서버가 응답에서 채움. `consent:true` 필수. `job_reviews` 에 `submittedBy:'research'`, **pending** 저장(2026-10-15~). 공개 후기 응답에서 `respondentId` 제외 |
| `GET /api/survey/research/stats` | adminAuth. 완주본만 집계, 완주율·이탈 지점·품질·대분류 쏠림 경고. 테스트 응답(`meta.campaign:'__local_test__'`)은 **기본 제외**, `?includeTest=1` 로 포함, `testCount` 반환(2026-10-24~). 어드민 `/dashboard/research` |

🗑️ **보유기간 자동 삭제(2026-11-09, `fed8da9`)** — 처리방침 제3조 그대로: 수집일(첫 저장 `submitted_at`)부터 **완주 3년 · 중간에 그만둔 응답 6개월**.
   문서마다 `expireAt`(말일 보정, 8/31 + 6개월 = 2/28) + TTL 인덱스 `{ expireAt: 1 }` expireAfterSeconds 0. 이어 쓰기로 완주하면 같은 수집일에서 3년으로 다시 잡는다.
   기존 문서는 서버 시작 때 `services/researchRetention.js` 가 빈 것만 채운다(멱등). 첫 실삭제 예정 2027-04-12(미완주 실응답). 직업 후기·진로과정 제출은 별도 규정이라 무관.
   ⚠️ 보유 개월 수(`RETENTION_MONTHS`)를 바꾸려면 처리방침부터. TTL 은 값이 없는 문서를 건드리지 않는다

🚨 컬렉션 `survey_results_research` 는 `survey_results` 와 **물리적으로 분리**, `survey_statistics` 를 **갱신하지 않는다**.
설계 정본 `research/survey-collection-design.md`. 화면은 랜딩 `/survey`.
⚠️ 이어 쓰기 시 시작 시각은 **처음 저장값**을 쓴다(클라이언트 값을 믿으면 too_fast 판정을 피할 수 있다).

#### 🚨 T23 가치관 13문항 → 9문항 (2026-09-26 축소)

고용24가 진로백과를 개편하며 **가치관 범위를 좁혔다**. 삭제된 4개는
**개인지향 · 영향력 · 헌신(애국) · 신체활동** — 다른 카테고리로 옮겨갔거나 없어졌다.
직업 데이터를 공식 API 로 맞추는 이상 대응 직업 속성이 없어 유지할 수 없었다.
전체 문항 수는 **107 → 103**.

⚠️ **과거 검사 결과가 깨지는 함정이 있었다**(`22f13ea` 로 수정).
문항을 DB 에서 지우자 그 4개를 답한 **기존 결과 36건에 가치관 이름 대신 원시 코드**가 떴다.
문항이 **코드가 아니라 `survey_questions` DB 에만** 있기 때문이다.
→ `surveyController` 에 `LEGACY_T23` 해석표를 두되 **DB 결과보다 먼저 전개**해
   살아 있는 문항이 항상 이긴다.

⚠️ 같은 이유로 `config/matchingMaps.js` 의 `T23_VA_MAP` 은 **13개를 그대로 둔다**(9 현행 + 4 레거시).
   기존 검사결과 **88건 중 33건**이 삭제된 항목을 쓴다. 지우면 그 33건의 점수가 바뀐다.

#### T23 survey/form 응답 추가 필드 (2026-05-21)
T23 items에 `value_code`, `value_name` 필드 추가됨:
```js
{ item_id, value_code, value_name, item_text, item_definition }
```

### 진로계획 — 프로젝트 종류 '과정'(period) (2026-11-16, `45dd68b` 운영)
- 라이브러리: 보편 29 + 직업 전용 78 프로젝트에 `period: true`(학위·교육기관 과정, 기관 실습, 인턴·아르바이트·수습·근무·경력, 수련, 법정·양성 교육, 정기 봉사, 교환학생, 부트캠프·국비 훈련). 검사: period 는 true 만, `course` 면 period 필수, 과정 단계 제목 20자 이하. `GET /api/job/:jobCode/preparation` 이 period 를 싣는다
- CareerPlan: 프로젝트 `period`·`stoppedAt`(그만둔 날), 커리큘럼 주 `checks`(그 주 결산 점검)·`pause`(쉬는 주). `projectSettings` 가 period·stoppedAt 를 받는다(추가·일괄·수정)
- WeeklyReview: `periodChecks[{projectId, week, items, done}]` · `periodChanges[{projectId, name, kind: end|pause|days|stop, weeks, days}]` — 기록만(계획 변경은 프로젝트·타임라인 API)
- 모두 칸을 더한 것 — 운영 앱(v0.1.26)은 그대로 동작

### 직업 (Job)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/job/list` | 전체 직업 목록 (페이지네이션, 필터) |
| `GET /api/job/classifications` | 대분류→소분류 트리 |
| `GET /api/job/majors` | 관련학과 전체 목록 |
| `GET /api/job/browse/axes` | **분류로 찾기** 고르기 화면용 축·보기·보기마다 줄 수(2026-11-17, 배포 98). 가치관 보기에 짧은 설명 `desc`(배포 99) |
| `GET /api/job/browse` | **분류로 찾기** 목록 — `group·interest·talent·value·env·salary`(코드, 쉼표로 여럿)·`sort`·`order`·`limit≤150`(배포 99, 전엔 60)·`offset`. 0~4줄이면 `relax`(하나 빼면)·`near`(하나만 빼고 맞음, `nearTotal`) |
| `GET /api/job/search?name=` | 직업명 검색 |
| `GET /api/job/:jobCode` | 직업 단건 상세 조회. `outlook`(일자리 전망 자료)·`relatedJobs`(비슷한 직업 이름) 칸(2026-11-18, 배포 99 — 자료 전에는 `null`) |
| `POST /api/job` | 직업 생성 |
| `PUT /api/job/:jobCode` | 직업 수정 |
| `DELETE /api/job/:jobCode` | 직업 삭제 |

#### 📦 직업 데이터 출처 — 고용24 공식 API (2026-09-28 전환)

`job_data.job_info` **537건**. 출처가 **워크넷 진로백과 크롤링 → 고용24 Open API** 로 바뀌었다.

⚠️ **실시간 호출이 아니다.** 월 1회 전량 덤프 후 DB 에서 서빙한다.
   API 호출 한도가 공개돼 있지 않고, 동접이 늘면 실시간 호출은 감당이 안 된다.

| 항목 | 값 |
|---|---|
| 갱신 | GitHub Actions `work24-refresh.yml`, 매월 2일 03:00 KST + 수동 실행 |
| 인증키 | GitHub Secrets `WORK24_KEY` **만**. Lightsail env 에는 없다(API 컨테이너가 안 쓴다) |
| 적재 방식 | 스왑 — 새 컬렉션 완성·검증 후 rename. 중간 상태 노출 없음 |
| 백업 | `job_info_backup_YYYYMMDD` 최신 2개 유지 |
| `dataSource` | `work24` 451 · `work24-shared` 82 · `crawled` 4(경기심판 + 2026-11-18 되돌린 매핑 오류 3개) |

🔒 **`job_info_backup_20260926`(전환 전 크롤링본)은 영구 보존.**
   진로백과가 이미 개편돼 다시 만들 수 없는 데이터다.

⚠️ **통합 직업 85건의 `overview`·`duties` 는 API 가 아니라 크롤링본을 쓴다 (2026-09-28).**
   공식 API 는 묶어 조사한 그룹에 **대표 1명의 설명만** 준다 — 85건에 대해
   서로 다른 overview 가 29개(= 그룹 수)뿐이었고, 그래서 중고등학교 교장 페이지에
   "초등학교에서…", 원자력공학기술자에 "태양광발전시스템의…" 가 실렸다.
   크롤링본은 537건 전부 고유하다. 해당 문서는 `textSource: 'crawled'` 로 표시된다.
   **상세·임금·전망·되는길은 API 그대로**다.

   원천은 `job_data.job_text_crawled`(← `scripts/seed-crawled-text.js`).
   🚨 **백업 컬렉션을 직접 읽게 하지 말 것** — 백업을 지우면 월간 갱신이 조용히 망가진다.

✅ **월간 자동 갱신 첫 무인 실행 검증 완료 (2026-10-02, run 36933317022).**
   수집 480/480 실패 0 / 품질 지표 전부 0 / 백업 보존 정책 작동(보호본 + 최신 2개).
   **전량 재수집을 거쳤는데도 9/28 수정이 전부 생존**(통합 85건 overview 85개 고유 유지).
   ⚠️ cron 이 예정(03:00 KST)보다 **4시간 늦게** 돌았다 — Actions schedule 은 지연된다.

📋 **장문 텍스트 점검은 `scripts/audit-job-text.js`.** 월간 갱신 후 돌릴 것.
   ⚠️ 결과는 눈으로 확인한다 — `<Fortune>`(잡지명)을 HTML 태그로 오탐한다.

⚠️ 코드 체계가 셋이다 — 우리 `jobCode`(KECO 6자리) ≠ 직업사전(KSCO) ≠ Work24 `jobCd`(`K`+9자리).
   변환식이 없어 `services/work24/jobMapping.json` 에 **533건 수작업 매핑**(미매핑 4건: 경기심판 420301 + 2026-11-18 매핑 오류로 판정한 보험상품개발자 031301·금융상품개발자 031302·통계사무원 029303).
   매핑 오류 3건은 다른 직업(여행상품 개발자·회계사무원) 자료를 받고 있었다. 전환 전 보존본으로 되돌리는 Actions 'Restore unmapped jobs'(수동, 기본 미리 보기 — `scripts/restore-unmapped-from-backup.js`)를 11-18에 실행했다.

구현·함정은 `devlog/2026-09-28.md`, 명세·비교분석은 `reference/work24-open-api.md`.

### 진로백과 '분류로 찾기' (2026-11-17, API 배포 98·99·101·103 · 앱 운영 v0.1.31~32)
- 판정 규칙 정본 `services/jobBrowse`(순수 함수, 서버에만 — 앱 레포는 공개라 기준값을 두지 않는다). 숫자는 묶음 직업(work24-shared)을 `work24.jobCd`로 접은 줄 수
- 축: 직무(대분류 13 짧은 이름 `jobGroups/codes.js` topInfo → 직무 112) · 관심 분야(검사 T22 33개 = 직업 지식 33개, 정본 `config/matchingMaps.js` T22_TO_KN) · 업무 환경(직업내 값 묶음 — 자세·고객 상대 하나씩, 켜기 3·빼기 3) · 재능 7(자기성찰 제외) · 가치관 9(경제적 보상은 연봉으로 안내) · 연봉(중간값 4·5·6·8천 이상)
- 자료 없음(영역 값이 비었거나 전부 0)·크롤링본은 해당 속성 분류에서 빠진다(직무로는 찾음)
- 이름은 검사 DB에서 읽는다(T2_2_interest·survey_elements T21·T2_3_values). 색인 10분, 어드민 직업 수정 때 `dropJobCaches`로 검색 색인과 함께 비움
- 점검: `node scripts/job-browse-check.js --file <jobs.json>` 또는 `--db`(읽기만)
- **사용성 확인 반영(2026-11-18, 배포 99):** 탭 하나 = 조건 하나(업무 환경은 탭 안에서 함께, 조건 id `env`) · 보기 옆 숫자 = 지금 목록에 넣었을 때 남는 수 · '하나만 빼고 맞아요'는 나중에 더한 조건이 빠진 직업부터(`order` = 탭을 고른 순서) · 이유 줄 한 조건 한 줄 · 묶음 줄 설명은 묶음 이름과 같은 구성원의 하는 일(없으면 null) · 가치관 `desc`
- **다듬기(2026-11-19, 배포 103):** 업무 환경 빼기 보기에 '바깥 일이 잦은 일 빼기'(`no-outdoor`, WE24 직업내 ≥3.5 = '바깥에서 자주 일해요'와 같은 `OUTDOOR_RULE`)
- **3차(2026-11-19, 배포 101):** '하나만 빼고 맞아요'를 빠진 조건마다 앞 10줄씩 섞고(상한 30), `nearGroups`(조건·total·shown)와 묶음 하나 더 받기(`nearMore`·`nearOffset`·`nearLimit` → `nearPage`) · 관심 분야 묶음 전체 코드도 `next`에서 셈 · 해요체 변환 `toHaeyo`를 음절 규칙으로('여깁니다→여겨요') · 업무 환경 칩 글에 '빼기: '

### 진로백과 '일자리 전망' (2026-11-18 배포 99 코드 · 2026-11-19 배포 100 자료 · 앱 운영 v0.1.31)
- 결정: 옛 전망 글(고용24 Open API, 2016년 무렵)은 앱이 그리지 않는다. 공식 판정은 한 단어 + 연도 + 출처 + 링크만(글은 옮기지 않음), 조사로 알 수 있는 사실은 자체 자료로(출처·확인 날짜, '검토 전')
- `services/jobOutlook`: `data/job-outlook/outlook.json`을 읽어 직업 상세에 `outlook`을 싣는다(6자리 코드만, 파일이 없거나 깨지면 `null`). `related` 코드에는 이름을 붙인 `relatedJobs`. DB에 넣지 않는 까닭 — 월간 적재가 `job_info`를 통째로 바꾼다('되는 길'·진로계획 라이브러리와 같은 방식)
- 자료 모양: `{ "<jobCode>": { title, status: official|group|ours|none, official{verdict, period, written, scope, groupName, source, checkedAt}, ours{lines, facts[], reviewed, writtenAt}, related[], hiring } }`
- 월간 적재: 묶음 직업 전망 첫 문장 이름 바꾸기(`fixProspectLead`, 30건)를 그만뒀다(이용 조건 변경 금지)
- **자료(2026-11-19, 배포 100):** 537개 — 공식 481(2025~2035판 171·통합본 310) · 묶음 32(전문의 13 등) · 없음 24(관리자, 비슷한 직업 잇기) · 자체 조사 41직업 사실 176개(배포 104에서 검토 반영 · 배포 105에서 `reviewed: true`) · 공채 19. 판정 분포 유지 273·다소 증가 140·다소 감소 63·증가 26·감소 11. 링크 워크피디아 467·한국고용정보원 46. 통합본의 직업 코드가 우리 jobCode와 같아 묶음 직업도 대부분 직업별 판정을 받았다. 검사 `node scripts/job-outlook-validate.js`, 만드는 순서 `data/job-outlook/tools/run.sh`, 출처 `FACTCHECK.md`

### 직업 추천 / 매칭 (Recommend)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/job/recommend/:survey_id` | survey_id 기반 직업 추천 (최대 30건) |
| `POST /api/job/recommend` | 점수 직접 전달 추천 (테스트용) |
| `GET /api/job/recommend-t2/:survey_id` | T2 전용 직업 추천 (상위 5건) |
| `GET /api/job/:jobCode/match?survey_id=` | 특정 직업 매칭 점수 |
| `POST /api/job/:jobCode/match` | 점수 직접 전달 매칭 |
| `GET /api/job/recommend-groups/:survey_id` | **나에게 맞는 직무 3가지** (2026-11-09, 로그인·본인 확인) |
| `GET /api/job/groups/:code/recruitment` | 직무 단위 채용공고 (2026-11-09) |

**종합 매칭 알고리즘**: T1×0.20 + T21×0.25 + T22×0.25 + T23×0.20 + T3×0.10
**T2 전용 알고리즘**: T21(재능)×0.36 + T22(흥미)×0.36 + T23(가치관)×0.28

✅ **척도 불일치 수정 완료 (2026-09-28, `306a5fe`).**

`buildScoreMap` 이 직업 점수를 **그 직업 안에서의 순위**로 0~1 재정규화한다. 원본은 안 건드린다.

전에는 `u`(사용자의 **절대적 자기평가**)와 `j`(`직업간` = **다른 직업 대비 백분위**)를
`1 - |u - j|` 로 뺐다 — **단위가 다른 값을 빼고 있었다.** 전 항목 백분위가 낮은 직업은
`j` 가 모든 축에서 0 근처에 고정돼 어떤 사용자와도 거리가 벌어졌다.

검증은 **도달가능성**으로 한다(`scripts/recommend-reachability.js`):
"이 직업을 TOP-N 에 올리는 `u` 가 존재하는가" — 채점 함수 + 직업 데이터만으로 판정된다.

| 무작위 프로파일 800개 | TOP5 | TOP30 |
|---|---|---|
| 전환 전 | 214/537 | 371/537 |
| **현행** | **510/537** | **536/537** |

어떤 응답으로도 TOP30 에 못 들던 직업 **166건 → 1건**(경기심판, 유일한 크롤링 잔존).
변별력 유지(점수 sd 0.0453 → 0.0426). 비용 40ms/537건.

✅ **동점 2종 해결 (2026-10-05).**
   (a) `round3` 로 자르고 정렬해 537개가 ~171버킷에 몰렸고 동점이 **문서 순서로** 갈렸다
       (5·6위 동점 27%). → `totalExact` 로 정렬, 응답만 3자리. 고유 점수 171 → **481**.
   (b) 남은 동점 29덩어리는 **전부 공유 그룹**(= 그룹 수와 일치). `details`·임금·만족도가
       전부 동일해 정렬로 못 푼다. → **`collapseSharedGroups` 로 한 자리로 접는다.**
       `title`=대표명 / `members`=세부 직업 / `jobCode`=첫 구성원(상세 링크 유지).
       **전문의 13종 TOP5 등장 5개 → 13개.** 메인 5축·recommend-t2 양쪽 적용.

⚠️ **`survey_results` 88건은 전부 더미다.** 표본 기반으로 검증하지 말 것.
   실사용자 검사 응답은 아직 없다. (초판에 적었던 「83%」는 그 오인에서 나와 철회했다.)

⚠️ **`recommend-t2` 는 다른 알고리즘이다** — 거리가 아니라 **곱**(`jobScore × userScore`)이라
   위 순위정규화가 **적용되지 않는다.** 2026-10-05 측정(프로파일 800개, TOP30 도달):
   합산 **528/537**(건강) / **T21 단독 82/537**(심각) / T22 519 / T23 372.
   T21 이 `item.score/100`(직업간 백분위=절대값)을 곱에 써서 같은 편향을 갖는다.
   T22·T23 은 `top5codes`(직업 안 상위 5개 집합)라 편향이 없고 이들이 희석해준다.
   **지금은 고치지 않기로 결정**(합산이 건강하고 개선을 증명할 실사용자 응답이 없다).
   🚨 **T2 가중치를 손댈 때 반드시 같이 볼 것** — 희석이 사라지면 바로 드러난다.

✅ **T23 매핑표를 라이브 9개로 축소 (`8e35fdf`).**
   레거시 4개를 남긴 근거(기존 응답 33/88건)가 더미로 밝혀져 사라졌다.
   `VA02`·`VA13` 은 직업 속성에 없어 `?? 0` 이 0점을 먹이고 있었다
   (실측: T23 0.501 → 0.943). `recommendController` 의 중복 사본도 제거 —
   **T23 매핑 정본은 `config/matchingMaps.js` 하나뿐이다.**

✅ **직무 추천 (2026-11-09, `9f93245`, Lightsail v76).** 결과지 종합 추천을 직업 Top 5 → **직무 3가지**로
   (테스터 '엉뚱하다·뜬금없다·비현실적' 피드백). 코드 `services/jobGroups/`, 핸들러 `controllers/jobGroupController.js`.
- 직무 = 고용24 채용 직종 **중분류**(114개). 직업 점수(537)는 직업 추천과 **같은 것**을 묶는다(`scoreJobs` 공유)
- 고르기 = 직무별 **크기 보정 표준점수**(무작위 응답 400개의 max 분포 `config/jobGroupNullStats.json`, 대분류당 2개) / 순서 = 막대 종합(.2/.7/.1)
  - 그냥 max·평균으로 묶으면 큰 직무가 누구에게나 뜬다(상위 10개 점유 33~45%, 고르면 10%) → 보정 후 19%
  - 백분위로 하면 실제 응답에서 상위 직무가 100 으로 포화돼 다시 크기순이 된다 → 표준점수
- 응답 `groups[]`: `code · name(화면) · fullName(공식) · match_detail(대표 직업 3개 평균) · reasons[0~2]{axis,code,name}(결과지 항목 이름) · jobs(직무의 직업 전부, 나와 맞는 순, 묶음은 members) · jobCount`
- 🔁 직업 데이터·트리·채점식이 바뀌면 `node --env-file=.env scripts/job-group-null-stats.js` 로 분포를 다시 만든다
  (안 돌려도 깨지지 않는다 — 분포 없는 직무는 전체 평균으로 견주고 경고만). 월간 자동 갱신은 이 파일을 안 고친다
- 직업 데이터 **10분 메모리 캐시**(`loadScoringJobs`) — 결과 화면이 직업·직무 추천을 함께 불러 조회가 두 번이 됐다. 운영 응답 ~2초의 대부분이 이 조회였다.
  리팩터링 전후 `runRecommend` 출력 12건 바이트 동일, 라이브 = 로컬 계산
- ⚠️ 정확도는 미검증(현직자 응답 1건). 직무 Top 3 우연 적중률 3% — 현직자 30명 안팎이면 우연과 가를 수 있다
- 연구 설문 결과 `GET /api/survey/research/result/:respondent_id` 에도 `groups`(같은 함수, `a4c5a71`, Lightsail v77) — 랜딩 결과지용. 실패해도 결과지는 준다(groups 빈 배열)

### 추천 손보기 (2026-11-17, API 배포 97)
- 자료 없는 영역(빈 배열·값 전부 0 — 34개 직업): 그 사용자에게 다른 직업들이 받은 그 축 평균으로 채운다(5축·t2·결과지 직무 이유). 자료 0 직업의 추천 상위 10 점유 6.4~42.8% → 0.2~1.4%. 응답에 `match_missing`·`t2_match_missing`(칸 더하기)
- 적재(`services/work24/transform.js`): 빈 값('')·null 은 건너뛰고 전부 0인 영역은 저장하지 않음, jobStatus 를 글로 저장(다음 월간 적재부터)
- WE49 '규칙적인 근무'는 값이 클수록 불규칙 — T3(업무 변화 강도) 계산에서 뒤집어 쓴다. 직업 속성 표시는 `config/attributeDisplayOverrides.js`로 '불규칙한 근무'(관리 키 요청은 DB 원값 — name 칸은 월간 적재 열쇠)

### 직업 후기 (Review) — 2026-05-07 구현
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/job/:jobCode/reviews` | 승인된 후기 목록 (FE 조회용) |
| `POST /api/job/:jobCode/reviews` | 사용자 후기 제출 (pending 상태) |
| `GET /api/admin/reviews` | 전체 후기 목록 (Admin) |
| `POST /api/admin/reviews` | 어드민 직접 후기 등록 |
| `PUT /api/admin/reviews/:id` | 후기 승인/반려/수정 |
| `DELETE /api/admin/reviews/:id` | 후기 삭제 |

### 참조 데이터 (Reference)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET/POST/PUT/DELETE /api/reference/survey-elements` | 설문 요소 CRUD |
| `GET/POST/PUT/DELETE /api/reference/career-attributes` | 진로백과 속성 CRUD |
| `GET /api/reference/t1-types` | T1 성격 유형 목록 |
| `GET /api/reference/t1-types/:type_code` | T1 성격 유형 단건 |

### 직업인 진로과정 참여 (CareerPathContribution) — 2026-10-26 구현
랜딩 www `/career-path`(비회원). 컬렉션 `career_path_contributions`. 처리방침 제2조 6(2026-11-02 시행)과 항목이 같아야 한다.
| 엔드포인트 | 설명 |
|-----------|------|
| `POST /api/career-path/contributions` | **공개**, 20회/10분/IP. type=mine(방향·해 온 것 12종·한마디) / review(템플릿 수정·빼기·추가·의견, 바뀐 것만 + templateJobCode). 201 `{ contribution_id }` = **제출 확인 번호**(`cpc_<18hex>`, 삭제 요청 근거) |
| `GET /api/admin/career-path` | adminAuth. type·status·jobCode·`id`(제출 확인 번호) 필터, 테스트(`meta.campaign:'__local_test__'`) 기본 제외(`includeTest=1`), counts |
| `PATCH /api/admin/career-path/:id` | 검수 — status·reviewNote·entryCategories(해 온 것 분류 바로잡기) |
| `DELETE /api/admin/career-path/:id` | 작성자 삭제 요청 처리 |

> 🔒 이름·연락처·User-Agent 안 받음. 보유 3년 = createdAt TTL(1095일). respondent_id 는 실제 연구 설문 응답일 때만 연결.
> 종류(2026-10-27~) = **앱 진행 방식 17 + 대상 2(자격증·어학, `prep` 필수)**. 정본 `config/projectMethods.js`, 항목마다 앱 방식 `method`·양 `amount` 저장. 시작 단계·살펴보기 단계는 **비전공·전공만**('이직' 제외).
> 동기화 검사: `node scripts/check-method-sync.js`(API ↔ 앱 projectMethods.ts·usePlanTemplates.ts ↔ 랜딩 useCareerPath.ts)
> 변경의 `weeks` 없음 = 주차 안 고침, `[]` = 전부 지움(모델 기본값을 두지 않은 이유)

### 진로계획 (CareerPlan) — 2026-05-21 구현
> 프로젝트 `category` enum: qualification(자격요건)·knowledge(분야지식)·skill(직무기술)·portfolio(포트폴리오)·**experience(실무경험, 2026-10-25~ — 인턴·현장실습·대외활동)**. CareerPlan·PublicCareerPlan 공통

| 엔드포인트 | 설명 |
|-----------|------|
> 프로젝트 과정 표시(2026-11-16~): `course`·`during`(Boolean, 있을 때만) — 진로계획 라이브러리 템플릿에서 온 프로젝트. 앱 자동 배치가 과정 중 프로젝트를 과정 끝에 맞춰 겹쳐 놓고, 주간결산 재배치 때도 과정을 따라 옮긴다. 추가·일괄·수정 모두 `projectSettings` 가 true 만 받는다(수정은 false 로 끌 수 있다)
> 프로젝트 진행 방식(2026-10-27~): `method`(config/projectMethods.js 17종, 없으면 null = 방식 미정) + `methodDetail`(title·link·org·target·deadline·resultUrl·note, 300자). 추가·일괄·수정 모두 `CareerPlan.cleanMethod` — 수정($set)은 스키마 검증을 안 거치므로 컨트롤러가 정리. 방식 없이 수정하면 기존 값 유지
| `POST /api/career-plan` | 계획 생성 (STEP1 — name/targetJob/startDate/endDate) |
| `GET /api/career-plan` | 내 계획 목록 — 휴지통·끝난 계획(`completed`)은 빠진다(2026-12-28 API 137~) |
| `GET /api/career-plan/deleted` | 휴지통 계획 목록(삭제 뒤 30일 보관, `services/planTrash`) |
| `POST /api/career-plan/:planId/restore` | 휴지통에서 되돌리기 — 원래 진행 중이던 계획이고 지금 다른 진행 중 계획이 있으면 409로 묻는다(`makeActive`). 밀려난 계획은 끝난 계획(`completed`+`switched`) |
| `GET /api/career-plan/:planId` | 계획 상세 조회 |
| `PUT /api/career-plan/:planId` | 계획 기본 정보 수정 — `status`는 `draft`·`active`만(그 밖 400), 끝난 계획의 상태 바꾸기 409, 휴지통 계획 404. `active`로 바꾸면 같은 사용자의 다른 진행 중 계획이 끝난 계획이 된다 |
| `DELETE /api/career-plan/:planId` | 계획 삭제 = **휴지통으로**(2026-11-04~, `deletedAt`·`statusBeforeDelete`, 30일 뒤 딸린 주간일정·실행기록·커리큘럼완료·인증사진까지 지움 — `services/planTrash`·`userPurge.purgePlan`) |
| `POST /api/career-plan/:planId/projects` | 프로젝트 추가 (STEP2) |
| `PUT /api/career-plan/:planId/projects/:projId` | 프로젝트 수정 |
| `DELETE /api/career-plan/:planId/projects/:projId` | 프로젝트 삭제 |
| `POST /api/career-plan/:planId/routines` | 루틴 추가 (2026-05-26) |
| `PUT /api/career-plan/:planId/routines/:routineId` | 루틴 수정 (2026-05-26) |
| `DELETE /api/career-plan/:planId/routines/:routineId` | 루틴 삭제 (2026-05-26) |
| `PUT /api/career-plan/:planId/routines/:routineId/records/:week` | 루틴 주 1회 기록 저장 — 값만(`value`, 분수는 `total`), 메모 칸 없음 (2026-11-22, 배포 113) |
| `DELETE /api/career-plan/:planId/routines/:routineId/records/:week` | 루틴 주 1회 기록 지우기 (2026-11-22, 배포 113) |
| `PUT /api/career-plan/:planId/timeline` | 타임라인 저장 (STEP3) |
| `GET /api/career-plan/templates?q=` | 공개 진로계획 템플릿 목록 (인증 불필요, 2026-05-21) |

**구현 파일**: `models/CareerPlan.js`, `models/PublicCareerPlan.js`, `controllers/careerPlanController.js`, `routes/careerPlan.js`
**DB**: `user_data.career_plans` — projects/routines/timeline은 CareerPlan에 embedded
**Routine 스키마**: `name`(필수), `days[]`, `duration`(분), `notificationTime`("HH:MM"), `notification`(bool), `memo`
**공개 템플릿 DB**: `user_data.public_career_plans` — 시드 3건 (마케팅 기획자/퍼포먼스 마케터/신입 마케터)
**타임라인 주차 모델 (2026-08-28, `cce2853`)**: `TimelineSlotSchema.month`(required 'YYYY.MM') → **`week: Number`**(1-based 시작주차).
`month`는 legacy optional로 잔존. **시작주만 저장하고 점유 구간은 저장하지 않는다** — 저장하면 프로젝트 기간 수정 시 둘이 어긋난다.
주차 경계 정본은 FE `usePlanTimeline`. ~~월~일 달력 주~~ → **2026-10-30부터 계획의 시작 요일(`reviewDay`)부터 7일**(`startDate`가 속한 주 = 1주차, reviewDay 없으면 월요일).
`_weekFromLegacyMonth`가 `week` 없는 구 문서를 read 시 환산해서 내려주고, `saveTimeline`은 week 정수·1이상·프로젝트 존재분만 저장한다.
같은 커밋에서 `CurriculumWeekSchema.description`(주차당 설명 1건) 추가, `items`는 레거시 읽기 호환으로 유지.
⚠️ 주 경계가 바뀌어 기존 `WeeklySchedule.weekStart`는 새 계산과 어긋난다(구 레코드 미조회 → 새로 생성, 고아 잔존).
**실측(2026-08-28)**: `weekly_schedules` 18건 중 7건이 구 경계(weekStart 가 월요일 아님, 2026-07-01~08-27 생성),
`career_plans` 21건 중 15건에 타임라인·14건에 레거시 month 슬롯. 전부 테스트 데이터로 확인돼 마이그레이션은 생략했다.
단순히 weekStart 를 월요일로 옮기는 마이그레이션은 안 된다 — 구 주는 `weekStart..+6`(예: 수~화)이라
새 월~일 창 밖으로 나가는 항목이 레코드당 1~8건 생긴다. 항목 재분배가 필요하다.
점검은 `scripts/inspect-timeline-week-data.js`(읽기 전용)로 언제든 다시 셀 수 있다.

**reviewDay 필드 (2026-05-28)**: `CareerPlan.reviewDay: String` 추가. 일주일의 끝이자 시작이 되는 요일 ('월'~'일'). create/update 모두 수용.

### 집중모드 넓히기 · 하루 시작 시간 · 달성 홈 서버 (2026-11-27, API 배포 124)
모두 칸 더하기다 — 옛 앱(v0.1.55)과 함께 돈다. 앱은 같은 날 운영 `v0.1.56`.
- **달성 기록 종류 `free`(바로 집중)**: `PUT /api/career-plan/:planId/achievements/:date/free/:itemId` — itemId는 `'f' + 시작 시각(epoch ms)`, `done`은 늘 false(완료 수에 섞이지 않게), `itemName` 40자(비울 수 있음)·`elapsedSec`·`duration`·`doneAt`·`projectId`(그 계획의 프로젝트일 때만)만 받고 사진·난이도·메모는 버린다. 일반 기록(project·routine)의 자유 글은 거절하지 않고 자른다(메모 2000자·이름 200자).
- **루틴 `focus`**(집중모드로 하기): true면 홈에서 '완료' 대신 '시작'. 없으면 예전처럼 '완료' 한 번.
- **하루 시작 시각**: `User.settings.dayStart { hour(0~6), from, since }` — 고른 적 없는 계정은 비어 있고 새벽 4시를 쓴다. 바꾸기는 `PUT /api/user/profile` `{ settings: { dayStartHour } }`(0~6 정수가 아니면 400), 다음 하루부터 적용. 서버가 '오늘'이 필요하면 `services/scheduleReset` `userTodayKey(uid)`(= `services/appDay.appDayKey`)를 쓴다 — 서울 달력 자정으로 세지 않는다. 정본은 앱 `shared/utils/appDay.ts`, 서버는 사본(`scripts/check-method-sync.js`로 기본값·고를 수 있는 값을 대조).
- **프로젝트 `startOn`**(시작일만 정한 걸음, 'YYYY-MM-DD'): 놓인 첫 주에서 이 날 전 요일에는 할 일을 만들지 않는다. `dateStart`·`dateEnd`(날짜로 정한 걸음)와 다른 칸이다.
- **이번 주 다시 만들기 표시**: 계획이 바뀌면(`resetUpcomingSchedules`) 오늘이 든 주는 지우지 않고 `weekly_schedules.rebuildFrom = 오늘`만 적는다(다음 주부터는 예전처럼 지움). 표시된 주는 목록에서 빠지고, 조회는 `{ schedule: null, rebuild: { from, items } }`로 온다 — 옛 앱은 예전처럼 주 전체를 다시 만들고, 새 앱은 그 날 전 칸을 남기고 그 날부터만 다시 만든다. `POST`(그 주 문서를 갈아 끼움)와 items를 보낸 `PUT`이 표시를 지운다.
- `POST …/projects`: 앱이 정한 번호(`id`, 100자 이하)가 그 계획에 이미 있으면 409. `PUT …/timeline`: 그 계획에 있는 프로젝트 번호만 저장한다.
- 지워지는 길: 새 컬렉션 없음 — 모두 탈퇴·계획 영구 삭제·관리자 리셋 범위 안.
- 옛 앱 + 새 서버에서 알고 있을 것: 서버 새벽 4시 · 옛 앱 자정이라, 계획의 주 첫날 0~4시에 옛 앱으로 계획을 고치면 막 끝난 주에 `rebuildFrom`이 붙어 숨는다(문서는 남는다 — 표시를 지우면 돌아온다).

### 프로젝트 날짜 칸 · 모바일 작업 메모함 API (2026-11-25, API 배포 122)
- **프로젝트 `dateStart`·`dateEnd`**(`models/CareerPlan.js` ProjectSchema — 계획의 `startDate`·`endDate`와 다른 칸). 날짜로 정한 프로젝트의 시작일·마감일('YYYY-MM-DD', 과정은 끝나는 날).
  - 검증은 `careerPlanController.projectSettings` 한 곳(추가·일괄·수정이 같이 씀): 둘이 함께 오고, 달력에 있는 날짜이고, 마감 ≥ 시작일 때만 남긴다. 하나만 오거나 틀리면 버린다(수정이면 저장된 짝은 그대로). 수정에서 둘 다 `''`이면 지운다. 보내지 않으면 건드리지 않는다(옛 앱과 같이 돈다).
  - `updateProject`에서 날짜가 바뀌면 이번 주부터 주간 일정을 다시 만든다(`resetUpcomingSchedules`). 주 수·자리 계산은 앱이 한다 — 서버는 프로젝트 기간을 다시 계산하지 않는다.
- **모바일 작업 메모함**(`/api/memo`, 팀 내부 도구 — `routes/memo.js`·`controllers/memoController.js`·`middleware/memoKeyAuth.js`, 자료는 관리용 DB). 설정(키·계정)이 없으면 길 전체가 503 `not_configured`로 닫힌다. **2026-11-25 밤 API 배포 123(설정만)으로 열림** — 키 없는 요청 401. `/api/admin` 키 사슬과는 따로다.
- 배포 워크플로: 배포 명령의 응답을 기록에 찍지 않는다(상태 한 단어만).
- **메모함 비밀번호 바꾸기(2026-12-09, API 배포 133)**: `POST /api/memo/password`(앱 키 + 로그인 계정 본인만, 총괄 키 403) — `{ currentPassword, newPassword }`, 새 비밀번호 12~200자·지금 것과 다름, 지금 비밀번호 실패는 로그인 실패 제한과 같은 셈. 바꾼 비밀번호는 관리용 DB `memo_credentials`에 해시와 '그때의 환경값 해시 지문'만 둔다(`services/memoCredentials.js`). 로그인은 지문이 같을 때 DB 해시로, 줄이 없거나 지문이 다르면(환경값 계정 줄을 새로 넣어 초기화) 환경값 해시로 확인한다. 명단은 계속 환경값이 정한다. DB를 못 읽으면 로그인·바꾸기 모두 503. 시험 8개(`test/memo.db.test.js`).
- **메모 우선순위 5단계(2026-11-30, API 배포 126)**: `models/Memo.js` `PRIORITIES` = `hotfix`·`icebox`·`backlog`·`ready`·`todo`(노션 보드 순서). 칸 더하기라 옛 값은 그대로, 모르는 값은 400. 라벨 사본은 세 곳(`models/Memo.js`·`scripts/lib/memoClient.js`·메모함 앱 `src/lib/labels.ts`) — 바꿀 때 함께 고친다. `scripts/memo-brief.js` 요약 줄도 5단계.

### 검사 결과 소유 고침 (2026-11-25, API 배포 120)
- **`submittedBy`**(검사 문서, 응답에 내보내지 않음): 로그인해 낸 계정 또는 열람 키로 가져간 계정의 uid. 주인(User의 `surveyResults` 목록)도 열람 키도 없는 검사는 이 본인일 때만 잇는다 — `ensureSurveyOwnership`(`analysis`·`t1-result`·`recommend-groups`)과 연결 API(`POST /api/user/survey-results`) 모두. 예전에는 조회한 사람에게 붙였다.
- **같은 번호 다시 내기:** 이미 있는 `survey_id`면 409(`code: 'survey_id_taken'`), 같은 계정의 재시도는 저장된 검사를 201로. 새 문서에는 `uniqueSurveyId: true`를 적고 부분 유일 색인 `survey_id_unique_new`({survey_id, uniqueSurveyId})로 겹침을 막는다(표시 칸이 없는 옛 문서는 대상 밖). 폼이 주는 번호 끝에 무작위 꼬리(`crypto.randomBytes(4)`).
- **추천 경로 세 곳**(`GET /api/job/recommend/:survey_id`·`/recommend-t2/:survey_id`·`/:jobCode/match`)에 로그인 + 주인 확인(잇지는 않음). 비회원 검사는 이 길로 조회할 수 없다.
- 제출은 토큰이 유효하고(`authToken.checkToken`) 계정이 실제로 있을 때만 회원 제출로 본다. 탈퇴(`purgeUser`)·단계 리셋은 `submittedBy`로 남은 문서도 지운다. `GET /api/survey/statistics` 응답에서 `last_survey_id`를 뺐다.
- 응답 모양은 그대로(401·403·409만 늘어남). 배경·운영 자료 확인은 devlog 2026-11-25.

### 요청 본문 한도 2MB (2026-11-25, API 배포 121)
- `server.js`의 `express.json`·`urlencoded` 한도를 기본 100KB에서 2MB로. 긴 진로계획(주차별 커리큘럼을 편 프로젝트 목록·타임라인) 저장이 413으로 실패하던 문제. 한도를 다시 줄이려면 앱이 타임라인 저장에 프로젝트 사본을 싣지 않게 고친 뒤에.

### 가입 핫픽스 — 새 비밀번호 규칙 · 옛 화면 가입 안내 글 (2026-11-24, API 배포 119)
- **새 비밀번호 규칙:** 8~64자 + 영문 1자 이상 + 숫자 1자 이상(`services/emailFlow.js` `passwordError` — 정본, 앱 `onboarding/lib/emailCode.ts`에 사본). 가입(`register`)과 비밀번호 다시 정하기(`resetPassword`)에만 쓴다. 이미 쓰는 비밀번호로 하는 로그인은 그대로다. 오류는 `code: 'weak_password'`와 빠진 조건을 적은 글.
- 비밀번호 검사는 `EMAIL_CODE` 스위치와 관계없이 모든 이메일 가입에 돈다(예전엔 메일 확인 블록 안에만 있었다).
- **확인 표 없이 온 가입 요청**(메일 확인 단계를 모르는 옛 앱 화면)에는 `code: 'email_unverified'` + "앱 화면이 예전 버전이에요. 새로고침하거나 앱을 완전히 닫았다가 다시 연 뒤 가입해 주세요." — 비밀번호 검사보다 먼저 본다. 표가 있는데 틀리거나 지난 경우의 글은 그대로.
- 배경과 확인은 devlog 2026-11-24.

### 진로계획 라이브러리 — 소방간부후보생 PSAT 걸음 (2026-11-24, API 배포 119)
- 240201 간부 갈래에 `cp.psat`을 `p.t-cadet`(이름 '소방간부후보생 필기시험')과 나란히 필수로. 분량은 7급처럼 2차 필기 52주(2,496시간) + PSAT 26주 = 시험 합 78주(오너 결정) — 갈래 합계 전업 111주 그대로, 하루 3시간 242주.
- 근거: 소방공무원임용령 별표 4 개정(2028-01-01 시행), 원서를 접수하는 해의 PSAT만 인정, 1차 10배수, 최종 성적에 PSAT 미반영. 전환 회차·다시 볼 때의 사실을 메모·주의 문구에.
- 소방 가산점 개편(2027-09-01 이후 공고하는 시험부터 제1종 대형 운전면허 1%만) 안내를 계획 주의 문구에.

### 진로계획 라이브러리 — 공식 안내·응시료 · 직업 고유 걸음 1차 (2026-11-23, API 배포 118)
- `data/plan-library/resources.json`(기관 10곳, 제휴 칸은 비어 있어야 검사 통과) + 걸음·계획 안 걸음의 `links`·`cost`(`lines`·`of`·`when`·`source`·`at`·다시 확인할 날) — `fabecb2`·`fbfaf86`
- 응답: `projects[ref].links`·`cost`, `items[].links`·`cost`(항목 값 먼저). 비회원 응답의 가린 걸음에는 싣지 않음. 칸 더하기라 옛 앱 그대로
- 검사 `scripts/lib/planResources.js`: 링크는 기관 목록의 기관만, 응시료는 기준·출처·확인 날짜 필수, 민간 시험 금지, 감면·지원 문구 금지, 숫자 없는 '회독'도 오류
- 직업 고유 걸음 1차(IT 3계획 3걸음), '회독' 14곳·HRD-Net 문구 정리
- 런타임 Node 24(`df0884f` — Dockerfile·work24-refresh·restore-unmapped)

### 이메일 가입 메일 확인 · 비밀번호 찾기 (2026-11-23, API 배포 115·116 · 117에서 모두에게)
- 경로: `POST /api/auth/email/send-code`·`/email/verify-code`(가입), `/password/forgot`·`/password/check-code`·`/password/reset`(찾기) — `970b29a`·`b1a26c5`
- 스위치(환경값): `EMAIL_CODE` off·team·on(꺼지면 새 경로 404, 응답 모양 예전 그대로), `MAIL_MODE` log·allowlist·live. on은 live와 함께만(아니면 503), 새 앱이 퍼진 뒤에
- `email_codes`: 코드·표는 HMAC 해시만, 마지막 발송 1시간 뒤 TTL 삭제, 탈퇴(`userPurge`) 때 삭제. 시도 수·발송 제한은 조건부 update로 원자적
- User 칸 더하기: `emailVerifiedAt`, `tokenVersion`. 로그인 표에 판(`pv`) — 비밀번호를 바꾸면 다른 기기 401 `token_revoked`, 탈퇴 계정 401 `account_gone`(스위치와 상관없이). 판은 1분 기억, 불일치면 DB 재확인
- 표 발급은 `services/authToken` 한 곳(이메일·카카오·구글·me 연장). 메일은 `services/mailer`(SES v2 서울, 전용 키, 기록엔 도메인만)
- 비밀번호 찾기는 가입 여부·종류를 응답으로 드러내지 않는다(없는 메일엔 보내지 않는 가짜 코드 문서)

### 진로계획 라이브러리 — 긴 단계 분량 기준 (2026-11-22, API 배포 114 · 앱 운영 v0.1.44)
- 단계 이름 = 끝난 모습, 할 일 = 결과가 남는 행동. '이번 주 몫'은 자료에 쓰지 않고 앱이 주차 이름 (k/n)으로 계산한다 — `8b902a3`·`d5e5a29`·`ddeaffa`
- 큰 시험 42걸음 99 → 148단계, 그 밖 75걸음 128 → 186단계. 주 수 합·`studyHours`·걸음 id 그대로(기간 계산 대조 불일치 0)
- 검사(`scripts/plan-library-validate.js` + `scripts/lib/planPhaseRules.js`): 한 걸음 안 이웃 단계 이름 중복 오류(앱이 속도를 바꿀 때 한 단계로 합쳐진다) · '○회독'은 모든 걸음에서 오류 · 큰 시험 할 일의 주 단위 횟수 오류 · 한 단계짜리 12주 이상 진도 걸음 알림(활동·루틴 대상 제외)
- 과락·합격 기준은 법령 조문과 함께(`checked`·FACTCHECK). 최소합격인원 문구는 시행령에 그 규정이 있는 2차에만
- 테스트 `test/planPhaseRules.test.js` — 큰 시험 41걸음을 주 8가지 속도로 돌려도 단계가 합쳐지거나 0주가 되지 않음
- 남은 것: 소방간부후보생(240201) 간부 갈래에 PSAT 걸음(2028년 제도) — 기간 합이 바뀌어 따로

### 루틴 리뉴얼 (2026-11-22, API 배포 113 · 앱 운영 v0.1.42)
- `RoutineSchema` 칸 더하기(모두 선택 — 옛 루틴·옛 앱 그대로): `kind`(target·level·keep) · `projectId` · `measure{label, unit, better, suffix}` · `minMinutes` · `safety`(body·voice·start 목록, 옛 문자열도 받음) · `onCourseDays` · `pauseWeeks` · `endedAt` · `records[{week, date, value}]` — `7e17e8d`
- 기간 칸은 두지 않는다 — 붙은 루틴은 그 프로젝트가 놓인 주를 따른다. 주 1회 기록은 루틴 안(주차가 열쇠)에 둬 계획과 함께 읽히고 지워진다
- `cleanRoutine`·`cleanRecord`: 추가·수정 모두 칸·값을 거른다(수정의 `$set` 이 스키마 검사를 거치지 않던 구멍). 일정에 영향 있는 칸이 바뀌면 이번 주부터 일정 다시 만들기. 기록 방향은 단위로 정한다(시간은 낮을수록)
- 진로계획 라이브러리 `data/plan-library/routines.json` — 반복 연습 프로젝트의 루틴 제안 14개(쓰는 계획 64곳), 갈래별 제안(`tracks`). 응답 `projects[ref].routine`. 자료의 프로젝트 분량은 그대로(앱이 넣을 때만 줄임) — 비회원 응답은 원래 규칙대로 첫 걸음 밖 프로젝트를 비우므로 제안도 없다
- 진로상담 검토 반영 `b8af632`(체력 기록 단위 `measure.choices`, 코딩 분수 기록 `unit ratio`, 연주·무용 제안), 법률 검토 반영 `a23b872`(메모 칸 없앰 — 화면에 없는 칸은 받지 않는다)

### 주간 일정 (WeeklySchedule) — 2026-05-28 Phase 1
진로계획 본체는 마스터 데이터로 가볍게 두고, 매주 한 번씩 그 주에 실제로 잡힌 일정만 별도 컬렉션에 저장한다.
일정이 밀리거나 변경되면 그 주 schedule 1건만 수정 → 진로계획 본체 무변동 → 가벼움.

| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/career-plan/:planId/weekly-schedule` | 그 plan 의 모든 주간 일정 (weekStart desc) |
| `GET /api/career-plan/:planId/weekly-schedule/:weekStart` | 특정 주 1건 (없으면 schedule=null) |
| `POST /api/career-plan/:planId/weekly-schedule` | 신규 생성 (body: weekStart, weekEnd, items?). 중복 weekStart 면 409 + 기존 schedule 반환 |
| `PUT /api/career-plan/:planId/weekly-schedule/:weekStart` | 부분 업데이트 (items / weekEnd / reviewNote / status). status='reviewed' 면 reviewedAt 자동 기록 |
| `DELETE /api/career-plan/:planId/weekly-schedule/:weekStart` | 삭제 |

**스키마** (`user_data.weekly_schedules`, planId+weekStart 유니크 인덱스):
- `scheduleId` (uuid), `planId`, `userUid`, `weekStart`/`weekEnd` ('YYYY-MM-DD')
- `items: [{ id, itemType:'project'|'routine', itemId, date, curriculumWeek?, note }]`
- `status:'pending'|'reviewed'`, `reviewedAt`, `reviewNote`

**구현 파일**: `models/WeeklySchedule.js`, `controllers/weeklyScheduleController.js`, `routes/careerPlan.js` (기존 라우터에 endpoint 추가)

### 주간결산 기록 (WeeklyReview) — 2026-10-30 구현 ✅ 배포(`a3223df`, Lightsail v69)
계획·주 단위 결산 기록. 주간 일정 문서에 붙이지 않고 별도 컬렉션 — 지난 주에 빈 일정 문서가 생기면 그 주 '그날 할 일'이 비어 버리기 때문.

| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/career-plan/:planId/weekly-reviews` | 그 계획의 결산 기록 목록(모아보기) |
| `GET /api/career-plan/:planId/weekly-reviews/:weekStart` | 특정 주 1건 |
| `PUT /api/career-plan/:planId/weekly-reviews/:weekStart` | upsert — `prompted`(팝업 띄움) / `complete`(만족도 1~5 필수·메모·다짐·속도 변경·성과 수치) |

- 스키마 `user_data.weekly_reviews`(`models/WeeklyReview.js`). purgePlan·purgeUser·단계별 리셋에 포함
- `CareerPlan.paceKey`·`paceHours`(진행 속도) 생성·수정 수용. **reviewDay 변경도 주간 일정 초기화(services/scheduleReset) 조건**에 포함

### 진로달성 기록 (Achievement) — 2026-06-15 구현 ✅ 배포 완료
진로달성 모듈의 실제 달성 행위(완료 토글 / 인증사진·난이도·메모 / 커리큘럼 체크)를 서버 영속화.
이전에는 전부 브라우저 localStorage 에만 저장되어 기기 변경 시 소실되던 데이터. 인증사진은 base64 를 DB 에 넣지 않고 **S3 presigned 업로드 후 URL 만 저장**.

> 상태: **운영 반영 완료** (2026-08-07 실측 확인). 오랫동안 "배포 대기"로 잘못 적혀 있던 항목 — 정정함.
> - 프로덕션 `POST /api/career-plan/uploads/presign`, `GET/PUT/DELETE /api/career-plan/:planId/achievements/...` 모두 **401 응답**(=라우트 생존, 인증 요구).
> - S3 `lighthouse-uploads` 버킷 CORS 설정 완료 — `AllowedMethods: PUT/GET/HEAD`, `AllowedOrigins: app·test.lighthouse.career + localhost:5173`.
> - FE(`modules/career-achievement/achievement.api.ts`)도 `presignUpload`/`uploadPhoto`까지 배선 완료. localStorage는 **오프라인 캐시**일 뿐 서버가 source of truth.
>
> ⚠️ 찾을 때 주의: 라우트가 `routes/achievement.js`가 아니라 **`routes/careerPlan.js`**에 들어있다. 파일명으로 찾으면 없는 것처럼 보인다.

| 엔드포인트 | 설명 |
|-----------|------|
| `GET /api/career-plan/:planId/achievements?from=&to=` | 달성 기록 목록 (완료상태 복원 + 피드, date 범위) |
| `PUT /api/career-plan/:planId/achievements/:date/:itemType/:itemId` | upsert (단순 완료 토글 ~ 전체 인증 기록) |
| `DELETE /api/career-plan/:planId/achievements/:date/:itemType/:itemId` | 삭제 (완료 토글 off) |
| `GET /api/career-plan/:planId/curriculum` | 커리큘럼 항목 완료 목록 |
| `PUT /api/career-plan/:planId/curriculum/:projectId/:week/:idx` | 커리큘럼 항목 토글 (body.done=false 면 해제) |
| `POST /api/career-plan/uploads/presign` | 인증사진 S3 presigned PUT URL 발급 (body: contentType → uploadUrl/fileUrl/key) |

**스키마**:
- `user_data.achievement_records` — `(userUid, planId, date, itemType, itemId)` 유니크 + `(userUid, planId, doneAt desc)` 피드 인덱스. 필드: `done`, `itemName`, `itemCategory`, `duration`, `elapsedSec`, `doneAt`, `photoUrl`, `difficulty`(1~5), `note`, `curriculumWeek`(프로젝트 커리큘럼 주차 — 2026-11-30부터 앱이 채움), `doneItems`, `curriculumItems`(2026-11-30 칸 더하기)
- `user_data.curriculum_completions` — `(userUid, planId, projectId, week, idx)` 유니크, `done`

**S3**: `config/s3.js` (region `ap-northeast-2`, env 또는 ~/.aws 자격증명), key `uploads/achievements/{uid}/{uuid}.jpg`, presign 만료 5분. 의존성 `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`.

**구현 파일**: `models/AchievementRecord.js`, `models/CurriculumCompletion.js`, `config/s3.js`, `controllers/achievementController.js`, `routes/careerPlan.js`. 소유권 검증은 weeklyScheduleController 의 `ensureOwnedPlan` 패턴 재사용.

### 관리자 (Admin)
| 엔드포인트 | 설명 |
|-----------|------|
| `GET/POST/PUT/DELETE /api/admin/questions/:collection_type` | 질문 CRUD |
| `GET /api/admin/t1-types` | T1 유형 목록 |
| `PUT /api/admin/t1-types/:type_code` | T1 유형 텍스트 수정 |

---

## 미완성 기능 ⚠️

| 항목 | 비고 |
|------|------|
| ~~`GET /api/job/:jobCode/recruitment`~~ | **구현(2026-10-15 `411b019`, 운영)** — 고용24 채용정보·공채속보. 아래 '진로백과 채용' 절. 앱 채용 탭 운영 `v0.1.18` |
| ~~`GET /api/job/:jobCode/preparation`~~ | **구현(2026-11-15, 운영)** — 진로계획 라이브러리. 아래 '진로계획 라이브러리' 절 |
| OAuth 로그인 | **카카오 완료(2026-09-10)** · **구글 완료**(API 2026-09-17 `8d91ddc`, 앱 운영 `v0.1.11` 2026-09-25 — 동의화면 프로덕션 게시). **Apple 만** `providers` 에서 false 고정, 미구현 |
| 테스트 코드 | 없음 |
| CORS 오리진 화이트리스트 | 현재 전체 허용(`app.use(cors())`). 모바일 오리진 확정 후 예정 |

---

## 보안 (2026-07-31 강화) 🔒

관리자/서비스 API 인증 감사 후 다음을 적용(배포·라이브 검증 완료).

| 조치 | 내용 |
|------|------|
| `/api/admin/*` 인증 | `adminAuth` 미들웨어(`x-admin-key` 상수시간 비교, `ADMIN_API_KEY` 미설정 시 503 fail-closed). Admin은 Vercel 서버 프록시(`/api/proxy`)가 NextAuth 세션 검증 후 키를 서버사이드 주입 |
| 공개 쓰기 차단 | `job` `POST/PUT/DELETE`, `reference` `POST/PUT/DELETE`(survey-elements·career-attributes), `survey` `POST /statistics/update`·`GET /result/list`에 `adminAuth`. GET 조회는 공개 유지 |
| 검사결과 IDOR | `GET /analysis/:survey_id`·`/t1-result/:survey_id`에 `authenticate` + 소유권(`User.surveyResults`, 미소유 시 claim-on-read). `POST /report`는 관리자 전용(`adminAuth`) |
| 레이트리밋 | `express-rate-limit` + `trust proxy 1`. `/login`(실패 10회/10분, 성공 제외), `/check-email`(30회/10분) |
| env | `ADMIN_API_KEY`를 GitHub Secret(lighthouse-api)·Vercel(lighthouse-admin) 양쪽 동일값. 배포 순서 Admin→API |

---

## 인프라 / 배포

### 🚨 Lightsail 배포 경쟁 (2026-10-05 교정)

Lightsail 은 **한 번에 하나의 deployment 만** 허용한다. 커밋을 연달아 push 하면
뒤 배포가 `InvalidInputException: deployment N is in progress` 로 **실패한다.**
2026-09-28 에 2번, 10-05 에 1번 실제로 밟았다. 10-05 건은 컨트롤러 코드라 미배포가 문제였다
(9/28 두 건은 `scripts/`·`.github/` 만 건드려 컨테이너와 무관했고 무해했다).

고침(`deploy.yml`): `concurrency: group: deploy-api` 로 직렬화 +
배포 생성 전 서비스 상태가 `DEPLOYING`/`UPDATING` 이 아닐 때까지 대기(최대 10분) +
생성 실패 시 10회 재시도.
⚠️ concurrency 만으로는 부족하다 — **Lightsail 배포는 워크플로가 끝난 뒤에도 수 분간 계속된다.**

> ⚠️ **push 후 Actions 결과를 확인할 것.** 그리고 컨테이너 반영은 **uptime 이 아니라 기능으로**
> 판정할 것 — uptime 이 낮아도 그게 *이전* 배포의 교체일 수 있다.

### 배포 방식
- GitHub `main` 브랜치 push → `.github/workflows/deploy.yml`(Build & Deploy API) 자동 실행. `**.md`·`docs/**` 만 바뀐 push 는 건너뛴다(`paths-ignore`)
- Docker 빌드 → **Lightsail 자체 저장소**(`:lighthouse-api.app.N`, 로그에 커밋 sha 대응) → AWS Lightsail 컨테이너 `lighthouse-api` 새 배포(env 는 워크플로가 GitHub Secrets 에서 한 줄씩 넣는다). 2026-11-17 전에는 공개 ghcr(커밋 sha + latest)였다
- ~~홈서버 `git pull` → `pm2 reload` · SSH 인증~~ — 2026-06-25 클라우드 이전으로 폐기(2026-11-17 바로잡음)

### 라이브 로그 (2026-09-23 정리)

요청 로그(morgan)는 **AWS Lightsail 컨테이너 로그에만** 남는다. 파일도 pm2 도 CloudWatch 도 아니다.
**보존은 약 3일.**

```bash
aws lightsail get-container-log --region ap-northeast-2 \
  --service-name lighthouse-api --container-name app \
  --start-time <epoch> --end-time <epoch> --filter-pattern 'auth' \
  --query 'logEvents[].{t:createdAt,m:message}' --output text
```

> ⚠️ **`--filter-pattern` 은 지정 구간 전체를 스캔하지 않는다.** 한 페이지(100건)만 훑고 멈춘다.
> 실측에서 **48h 창은 `auth=1`, 96h 창은 `auth=0`** 이 나왔다 — 넓은 창이 더 적게 잡히는
> 모순이 곧 증거다. 로그의 99%가 헬스체크(ELB 4대 × 10초 = 분당 24건)라 상한을 금방 채운다.
> **창을 4분 단위로 쪼개서** 돌 것(4분 ≈ 100건).

> ⚠️ morgan 이 쿼리스트링을 통째로 찍어 OAuth `code=`·`state=` 가 평문으로 남는다.
> 단명이라 위험은 낮지만 붙여넣을 때는 잘라낼 것. `state` 는 base64 라 디코드하면
> `returnTo` 가 바로 보인다 — 어느 도메인으로 돌아갔는지 확정하는 가장 빠른 방법.

**점검 스크립트**: `scripts/inspect-social-accounts.js` (읽기 전용, `d5c6314`) —
소셜 계정 전량 + 계정별 딸린 데이터 건수. 계정 정리 전 고아 확인용.

### CORS
```js
app.use(cors());
app.options('*', cors());  // OPTIONS preflight 처리
```

---

## DB 현황 (2026-05-21 기준)

| DB | 컬렉션 | 건수 | 비고 |
|----|--------|------|------|
| user_data | users | 2건+ | targetCareer 필드 추가됨 |
| user_data | career_plans | 0건 | 2026-05-21 신규 생성 |
| user_data | public_career_plans | 3건 | 2026-05-21 신규, 마케팅 직군 예시 3종 시드 |
| user_data | weekly_schedules | — | 2026-05-28 신규 |
| user_data | achievement_records | — | 2026-06-15 신규, 배포 완료 |
| user_data | curriculum_completions | — | 2026-06-15 신규, 배포 완료 |
| job_data | job_info | 537건 | details 정규화 완료 |
| job_data | job_reviews | 4건 | 013601 테스트 더미 |
| reference_data | survey_elements | 239건 | |
| reference_data | career_attributes | 202건 | |
| reference_data | t1_types | 145건 | |
| survey_questions | T1_personality | 43건 | |
| survey_questions | T2_1_talent | 61건 | |
| survey_questions | T2_2_interest | 33건 | |
| survey_questions | T2_3_values | 13건 | |
| survey_questions | T3_environmental | 6건 | |
| survey_data | survey_results | 42건+ | |
| survey_data | survey_statistics | 2건+ | |

## 설문 문항 카피 교정 (2026-07-23)

`survey_questions` DB 문항 텍스트 22건 교정 (프로덕션 Atlas 직접 반영, 스키마·유저응답 무관):
- T1(question_text) 오탈자 5 + 따옴표→자기서술 2 + 주어 "나는" 통일 10
- T21(question_text) 유일한 질문형 → 서술형 1 (`편인가요?`→`편이다.`)
- T23(value_question) 오탈자 2 (프로젝트를통해, 주변으로 부터)
- T3(part_name) 파트명 2: 커뮤니케이션 강도→소통 강도, 업무 유동성→업무 변화 강도
- 제외: T3 존댓말 질문 어투(part_question) 통일은 보류.

## Swagger API 문서

- **로컬**: `http://localhost:3000/api-docs`
- **프로덕션**: `https://api.lighthouse.career/api-docs`


## 어드민 고용24 API 탐색기 중계 (2026-10-16, `4027cab`)
| `GET /api/admin/work24/endpoints` | adminAuth. 허용 목록 41개 + 서버 키 설정 여부(값 아님) |
| `POST /api/admin/work24/call` | adminAuth. `{ apiId, params }` → 허용 목록 주소만, **키는 서버에서만** 붙임(화면 authKey 무시). 응답 `{ httpStatus, ms, apiError, body, url(키 가림) }` |
- 허용 목록 `config/work24Endpoints.js`(명세에서 생성), 심리검사 결과 37·38 제외. 키 `WORK24_KEY_*` 13개 GitHub Secrets → deploy.yml(선택 항목)

## 진로백과 채용 — `GET /api/job/:jobCode/recruitment` (2026-10-15 커밋 `411b019` · 일지 `devlog/2026-10-16.md`)

- 쿼리 `limit` 1~20(기본 10). 응답 `{ postings[], sources[], cached }` — 출처가 달라도 공고 모양은 같다
  (`id '<출처>:<번호>'`·회사·제목·지역·급여·경력·학력·등록일·마감{date, untilFilled, label}·원문 URL)
- 구조: `services/recruit/index.js`(합치기·중복 제거·최신순·6시간 캐시·출처별 8초 타임아웃) + `providers/<출처>.js`
  → **사람인·잡코리아는 providers 파일 하나 추가**로 붙는다(잡코리아는 출구 IP 54.117.34.116 경유 예정)
- 고용24 연결: ⚠️ 우리 jobCode 를 채용 직종코드로 그대로 쓰면 안 된다(모양만 같고 버전이 다름).
  `job_info.work24.keco.code`(4자리)+'00' = 상위 직종 → 하위 직종 공고까지 포함. 537개 중 534개 연결, 미연결은 `skipped`
- 키 `WORK24_KEY_RECRUIT`(Secrets). 출처가 하나라도 성공했을 때만 캐시

### 채용 — 기업 공채 `openings` (2026-10-15 커밋 `c0408c8`)
- 응답에 `openings: [{ source, sourceName, total, scope: { code, name }, items: Opening[] }]` 추가 — 고용24 공채속보(210L21)
- 직종 **중분류** 단위(세분류 0건). 세분류→중분류 = `config/work24OccupationTree.json`(재생성 `node --env-file=.env scripts/work24-occupation-tree.js`)
- 출처 약속에 선택 메서드 `searchOpenings` 추가. Posting 의 employmentType = 고용형태(empTpCd), workSchedule = 근무형태

### 채용 — 직무 단위 + 직종 트리 수정 (2026-11-09, `9f93245`)
- `GET /api/job/groups/:code/recruitment` — 채용정보 `occupation`·공채속보 `jobsCd` 에 중분류(3자리, `01A` 포함)를 그대로(실측: 024 → 공고 139·공채 20). 응답에 `group{code,name,fullName}`. 출처 약속에 선택 메서드 `searchGroup`·`searchGroupOpenings`
- 🐛 트리 스크립트가 **영문자 섞인 중분류 14개**(`01A`~`11A`)를 버리고 있었다(정규식 `\d+`). 대분류에 중분류가 10개 넘으면 10번째부터 문자 코드다.
  수정 후 중분류 100 → 114, 세분류 1,130개 전부 상위 연결
- 같은 세분류가 **여러 중분류 밑에 중복**으로 실려 있다(79개). 트리 `parents` 에 전부 남기고, 우리 직업이 걸린 것 중 엉뚱한 11개는
  `services/jobGroups/codes.js` PARENT_OVERRIDE 로 손으로 골랐다(한식조리사 제과·제빵 → 조리사). 표에 아예 없는 직업 3개는 JOB_OVERRIDE
- 진로백과 채용 탭 공채도 같은 규칙(`groupOf`)을 쓴다 → 직업 537개 전부 공채 분야 연결(전에는 트리 미연결·대체 코드 직업은 공채 없음)

## 설문 문항 수정 전용 키 — `QUESTION_EDITOR_KEY` (2026-10-19, `f123236`)
- 헤더 **`x-question-key`** 로는 `PUT /api/admin/questions/:collection_type/:question_id` **만** 된다(팀원 문항 문구 수정용).
  그 밖의 `/api/admin`(회원 삭제·리셋 등)은 기존 `x-admin-key`(ADMIN_API_KEY)로만. 틀린 키·다른 경로는 바로 401
- `middleware/questionEditorAuth.js` 가 `/api/admin` 앞단에서 판정 → 아니면 기존 adminAuth. 키 미설정 시 이 경로만 닫힘
- 문항 수정 로그: `[question-edit] key=question-editor|admin|none status=… PUT …` (컨테이너 로그, 3일 보관, 키 값은 안 남김)
- Secret `QUESTION_EDITOR_KEY`(사용자 등록) → deploy.yml 선택 항목으로 전달

## 어드민 일정관리 — `/api/admin/schedule/*` (2026-11-02, `32070e1`·`76180c5`)
- DB `admin_data`(서비스 사용자 데이터와 분리) — `team_schedule_items`(kind `record`·`schedule`·`plan`·`todo`, category 8개, 담당자, 기간, 완료) · `team_members`. 모델 `models/TeamSchedule.js`, 핸들러 `controllers/teamScheduleController.js`
- `GET/POST /schedule/items`(`?from=&to=` 기간이 겹치는 것) · `PUT/DELETE /schedule/items/:id` · `GET/POST /schedule/members` · `DELETE /schedule/members/:id` — 모두 `/api/admin` 아래(adminAuth)
- 일정 전용 키: 헤더 **`x-schedule-key`**(Secret `SCHEDULE_WRITE_KEY`)로는 **일정 항목 조회·추가·수정만** 된다(삭제·팀원·다른 관리자 경로는 401). 배포 워크플로·개발일지 기록용. 키가 서버에 없으면 이 경로는 닫힌다(`middleware/scheduleKeyAuth.js`)
- 항목 `source`(고유, 예: 태그 자동 기록) — 같은 출처로 다시 오면 새로 만들지 않고 기존 것을 돌려준다(워크플로 재실행 대비). 개발일지는 여기 저장하지 않는다(어드민이 lighthouse-docs 에서 읽음)

## 2026-10-29
- 진로 뉴스 `GET /api/news/career`(routes/news.js, services/news) — 진로엔뉴스 RSS 제목·링크만, 1시간 캐시
- 프로젝트 실행 설정(duration·priority·notification·missedNotification·notificationTime·memo) 저장(addProject·bulkAddProjects·updateProject)
- services/scheduleReset — 계획 변경 시 이번 주 이후 결산 전 주간 일정 삭제
- ⚠️ 운영 이미지엔 devDependencies 없음(axios 는 dev) — 서버 코드에서 쓰지 말 것

## 2026-10-30
- 주간결산 `weekly_reviews` + GET/PUT `/api/career-plan/:id/weekly-reviews[/:weekStart]`, 계획 진행 속도(paceKey·paceHours), reviewDay 변경 시 일정 초기화 — `a3223df`, Lightsail **v69 ACTIVE**

## 진로계획 라이브러리 — 2026-11-13 자료 · 2026-11-15 서비스 연결(`017dfb9`, 운영 반영)
- 직업 537개 전체의 예시 진로설계 **초안**(계획 279개 · 603갈래) + 여러 직업이 함께 쓰는 보편 프로젝트 168개. 폴더 `data/plan-library/`(README 에 구조·규칙)
- **2026-11-15 main 에 합침 + `GET /api/job/:jobCode/preparation`**(공개, DB 안 거침): `services/planLibrary` 가 `taxonomy`·`common-projects`·`priority-jobs`·`plans/*.json` 을 읽어 직업 코드로 찾고 갈래별로 순서까지 풀어 준다
  - 응답 `{ jobCode, title, shared, plan{displayName·summary·gate·caution·checked…}, tracks, defaultTrack, paths[{track, items[{ref, step, major, optional, fromTrack, skip?, note?}], totals}], projects{id→프로젝트} }` · 계획 없는 직업은 `data: null`
  - 대표 직업이 아닌 직업(`covers`)은 대표 직업의 계획(`shared: true`), `covers[].track` 이 기본 갈래. `totals` 의 주 수는 하나씩 차례로 할 때의 합(선택 항목 제외)
  - ⚠️ **이 폴더를 고쳐 main 에 올리면 배포와 함께 사용자 화면이 바뀐다.** `summary`·`gate`·`goal`·`note`·`skip`·`caution`·`checked` 는 그대로 보인다(내부 메모 금지). `source`·`promotedFrom`·`families`·`verify` 는 내주지 않는다
  - 운영 직업 목록과 대조 `node scripts/plan-library-coverage-check.js`(읽기 전용) — 537/537. 새 직업이 생기면 계획 없는 직업으로 나온다
  - 운영 이미지(비공개, 2026-11-17~ Lightsail 저장소)에는 런타임이 읽는 5종만(`pass-stats.json` 더함) — 작성 기록·검토용은 `.dockerignore`. `*.md` 패턴은 루트만 걸러서 `data/plan-library/*.md` 를 따로 적었다
  - 쓰는 곳: 앱 진로백과 준비과정 탭 · 진로설계 템플릿 · 도우미 추천(모두 2026-11-16 운영 `v0.1.25`)
- **2026-11-17 큰 시험 분량 · 필기·실기 나누기(운영, 배포 95)**: 프로젝트 `studyHours`(전업 주 48시간 기준 — 주 6회·480분으로 적어 옛 앱도 읽힘)·`minAge`(응시 나이)·`firstPassRounds`(1차 합격 효력), 항목 `alongside`·`passStat`, 응답 `passStats`(쓰인 것만). 갈래 totals 에 `selfWeeks`·`periodWeeks`·`duringCount`(+ 큰 시험이 있으면 `examHours`·`selfWeeksPart`), 기존 `count`·`weeks`·`courseWeeks` 뜻은 그대로. 9급 합본·결과 보고 다시 정하기·임용은 졸업 뒤. 필기·실기(1·2차) 30개를 두 걸음으로(뒤 걸음이 옛 id, 앞 걸음 `-written`·`-first`), 보건 6직업 `cp.license-written`·`cp.license-practical`
  - CareerPlan 프로젝트에 `studyHours`(0 = 분량 연결 끊김)·`alongside`. `npm test` = `node --test`
- **2026-11-17 자료 반영 2(운영, 배포 96)**: 필기→면접 자격 4개 나누기, 소방시설관리사 큰 시험(1·2차 studyHours), 법정 교육은 과정 걸음(`<자격 id>-training`, 법정 시간은 statedHours) — 검사에 짝·연수 id 규칙
- **2026-11-15 수정 요청 반영**(`1004025`, 운영): 요약(summary) 279개·문장으로 쓴 관문(gate) 41개를 해요체로 / 대학 입학이 필수인 계획에 12개월 입시 준비 — 수능 세트(`cp.csat-concept` 20주 → `cp.csat-past` 16주 → `cp.csat-final` 12주 → `cp.college-apply` 4주) 31자리, 실기 입시(`cp.practical-admission` 52주) 8자리. `cp.dept-admission` 은 뺌. 분류표에 세부 유형 '대학 입시(수능·실기)'. 지금 보편 172개 · 확인함 147 · 주의 194
  - 규칙(README): `summary`·문장 꼴 `gate` 는 해요체, 대입 필수는 12개월 준비, 프로젝트 길이는 제한하지 않는다
- **2026-11-15 직업마다 제 갈래만**(`c8b66f2`, 운영): 갈래에 '세부 분야'와 '같은 계획에 묶인 다른 직업의 길'이 섞여 있어 변호사·판사·검사가 세 길을 다 보여 주던 것(같은 꼴 95개 계획). `priority-jobs.json` 에 대표 직업의 `ownTracks`, 함께 덮는 직업의 `covers[].tracks` — 함께 덮는 직업 + `track` 은 그 갈래 하나만, `track` 없으면 통째로(`shared: true`). 응답에 `displayName` 추가. `cp.major-grades`(전공 성적 관리) 삭제. 지금 보편 171개
- **2026-11-16 진로설계 검토 반영**(`b62589d`, 운영): '지금 고칠 수 있는 것' 12가지
  - 새 필드 — 프로젝트 `course`(학교·수련 과정) · `mayHave`(이미 있을 수 있는 것) · `statedHours`(법정 총 시간, 검사용·안 내줌) / 항목 `during`(앞의 과정 기간 안에 하는 일) · `stepByTrack`(공통 항목의 갈래별 순서) / 계획 `eligibility{lines, checked, tracks?}`(지원 자격) · `reality{kind: career|early, text, via[]}`(먼저 알아 둘 것)
  - 2026-11-21(API 112 `e0cce6f`): `reality.shortName`(경력직 계획 6개 — '이 직업은 ○○를 거쳐서 가요'의 ○○) · 함께 덮는 직업의 `covers[].reality`(판사: 법조 경력 5년, `checked` 법원조직법 제42조제2항)가 계획의 reality보다 먼저(`shapeReality`). validate: 먼저 거치는 직업이 있는 경력직은 shortName 필수(15자 이하). 직업 관문 판사 글 10년→5년
  - 응답: `plan.eligibility`·`plan.reality`, 항목 `during`, 프로젝트 `course`·`mayHave`, `totals.*.courseWeeks`. `totals.*.weeks` 는 과정 중 걸음을 빼고 센다(그 과정이 그 대상에게 들어 있을 때만 — 전공자는 대학 과정을 건너뛰므로 그대로 센다)
  - 자료: 대학·석사 과정 걸음 45자리, 자기소개서·면접을 첫 지원 앞으로(117개 계획), 지원 자격 14개 계획(법령 대조), 시간 맞춤 13개, 현장 채용형 면접 → '현장 채용 지원 준비'(55), 지원·선발 준비 영역 → 자격요건(32). 규칙은 README '규칙', 근거는 FACTCHECK '2026-11-16'
  - 검사 추가: 총 시간 비교(±10%), 대입 원서 뒤 과정 걸음, 첫 지원보다 뒤의 자기소개서·면접, 과정·과정 중·갈래별 순서의 모양
  - 지금 보편 177 · 전용 801 · 확인함 169 · 주의 201
- **2026-11-16 내 진로상황용 자료**(`7dd46e9`, 운영): 계획 `relatedMajor`(학과 질문 이름, 96개 계획 — 전공자 생략 걸음이 있으면 필수, 검사), 법조 항목 `skipFor:'any'`, 보편 자격·근무 프로젝트 `haveLabel`·`haveByNote`(47개). 응답에 `plan.relatedMajor`·항목 `skipFor`·프로젝트 `haveLabel`/`haveByNote`
- 검사 `node scripts/plan-library-validate.js --table` · 작성 도우미 `scripts/plan-library-author.py`
- 2026-11-14 사실 확인 반영: 시험 과목·응시자격·교육 시간 등 233곳을 법령·공고와 대조(확인함 137 · 주의 170 · 확인 필요 0). 기록은 `data/plan-library/FACTCHECK.md`
- 2026-11-14 갈래 세분화: 세부 카테고리가 2개 이하이던 계획 223개를 다시 보고 74개를 더 나눔(473 → 603갈래, 갈래 없는 계획 170 → 103). 세분화 뒤 표시는 확인함 146 · 주의 193 · 확인 필요 0 — 새로 쓴 갈래 내용은 일부만 법령 대조

## 진로백과 검색·둘러보기·'되는 길' 덮어쓰기 — 2026-11-14 (`eb0ab04`, 운영 반영)
- `GET /api/job/search` 세 갈래: ① `?name=` 옛 방식(이름만, 없으면 404 — 바꾸지 말 것) ② `?name=&include=classification` 넓은 검색(이름 + 2차 분류명 + 일상어 사전 `config/jobSearchAliases.js`, 맞는 분류는 `groups`, 없어도 200) ③ `?primary=` / `?secondary=` 분류의 직업 전체
- `GET /api/job/explore?count=5` — 서로 다른 직무에서 무작위(1~12개). `data[].group{code,name}` · `data[].overview`
- `services/jobSearch/` — 직업 이름·분류·하는 일 요약을 메모리 색인(10분, 어드민이 직업을 고치면 비움)
- `services/jobGroups/codes.js` `OCC_OVERRIDE` — 통합조사 묶음에서 대표와 분야가 다른 직업 4개의 세분류 코드(직무 추천·채용 직종 코드가 함께 본다). 고치면 `job-group-null-stats.js` 다시
- `config/jobWayOverrides.json` — 묶음 직업 45개의 '되는 길'을 직접 쓴 글. `GET /api/job/:jobCode` 가 `work24.way` 를 바꾸고 `work24.waySource{by, basis(law|general), sources, caution, updatedAt, reviewed}` 를 붙인다. DB 는 그대로. **검토 전 초안**
- 점검: `node --env-file=.env scripts/job-search-check.js` · `scripts/job-way-check.js`(읽기 전용) — 직업 데이터를 다시 실은 뒤 돌릴 것

## 연구 설문의 검사·결과지 평가 — 2026-11-15 (`8eea7cf`, 운영 반영)
- `POST /api/survey/research/feedback` `{ respondent_id, part: 'test'|'result', answers }` — 완주한 응답에만 붙는다. 같은 part 를 다시 보내면 바꿔 쓴다
- 허용 항목·값: `controllers/researchSurveyController.js` `FEEDBACK_SPEC`(int 1~5 / enum / multi / bool / text). 모르는 항목·범위 밖 값·참여자에 맞지 않는 항목은 400
- 저장: `survey_results_research` 문서의 `feedback.test` · `feedback.result`(+`at`). 보유기간(expireAt)을 응답과 함께 따르고, 완주본의 `updated_at`(검사일)은 바꾸지 않는다(`timestamps: false`)
- `GET /api/survey/research/result/:id` 에 `role` · `feedbackSubmitted{test,result}` 추가
- 평가 집계(2026-11-15 `84d662a`): `GET /api/survey/research/feedback-stats`(adminAuth, `?includeTest=1`) — 문항별 분포(전체·직업인·예비 사용자)·평균·판단 보류, 글 답변 최근 200건, 길이 체감×실제 시간·집중도×의심 표시. 항목 정의는 `config/researchFeedback.js` 한 곳(FEEDBACK_SPEC 도 여기서 만든다), 집계는 `services/researchFeedbackStats.js`



### 진로계획 '학위를 따는 다른 길' (2026-11-19, API 배포 102)
- `data/plan-library/degree-routes.json`(길 9가지: 학점은행제·독학학위제·방송통신대학·사이버대학·편입·전공심화·대학원·교육대학원·일한 경력으로, 비용은 공식 원문 숫자만) + 계획의 `degreeRoutes`(`for`·`lines[{route, ok: yes|no|if, text}]`·`common`·`tracks`·`checked`)
- `GET /api/job/:jobCode/preparation`에 `plan.degreeRoutes`·`degreeRouteItems`(그 상자에 쓰인 길만, 비회원도 같음). 칸 더하기
- 계획 69(면허·자격 32 · 기사 17 · 대학원 공통 20), 줄 113. 검사 `plan-library-validate.js`에 길 id·ok·해요체·checked·for·tracks 규칙
- 임상영양사 `p.nt-clinical` 42주 → 106주(국민영양관리법 시행규칙 제24조①)
- **진로상담 검토 반영(2026-11-19, 배포 106 `81cabe7`, 앱 v0.1.33 뒤):** 동물보건사(수의사법 제16조의2①2호)·교원 3계획(교육대학원은 학부 전공 학점이 있어야)·기사 17계획(별표 4의2 비고 2) 고침 · 학원 강사 214101·예체능 강사 214401 상자 · 임상영양사 '영양사로 1년 이상'
  - 공통 걸음 `cp.credit-bank-associate`(학점은행으로 전문학사 받기, 104주, `skipFor: any`, **`replacesCollege: true`** — 앱이 대학생·졸업자면 빼고 겹친 과목 이수는 따로 센다). 사회복지사 공통 첫 걸음·보육교사 학점은행 갈래 첫 걸음. 아동·청소년 고졸 149주(대학 2학년·졸업 118주)
  - 기록물관리사 413202 갈래 두 개: '석사' / '학사 + 교육과정'(`p.ar-course` 54주, 시행규칙 별표 16)

### 분류로 찾기 2차 · 관련 직업 잇기 · '되는 길' 검토 · 진로계획 자료 (2026-11-19, API 배포 107~110)
- 107 (`a605237`): 분류로 찾기 칩 글 '또는'·'빼기 …'(쌍점 없음). '하나만 빼고 맞아요' 카드에 `missing.parts`·`noData`(칸 더하기, 판정 기준값은 응답에 넣지 않음)
- 108 (`b9346a7`): 직업 상세 관련 직업에 우리 `jobCode`(고용24 코드로 잇기). 2,408개 중 2,334개, 잘못 잇기 0. 묶음 이름·우리에게 없는 직업은 글로 남김
- 109 (`ec132a7`): '되는 길' 직접 쓴 글 45개(`jobWayOverrides`) — 진로상담 검토 반영 · 해요체 · 직업별 `reviewed`·`reviewedAt`(모두 꺼 둠) · 출처 시행일. 읽기는 `services/jobWay.js`, 검사 `scripts/job-way-check.js --offline`
- 110 (`7112b9a`): 진로계획 자료 원문 확인·진로상담 검토 반영(헬리콥터·자전거·해상 관제 갈래, 집배원 공무직 전형 등). 9급 합본을 보편 걸음 `cp.civil9-admin-exam`으로. 일자리 전망 `outlook.official.subjectName`
- 111 (`d119fc9`, 2026-11-20): 분류로 찾기 다듬기 3차 — 업무 환경에 '근무 장소' 칸(실외 근무가 많은 직업 / 적은 직업, 하나만). 판정 기준 그대로. 옛 주소에 실외·재택이 함께 있으면 '그리고'로 읽음

### 진로달성 기록 '오늘 한 일' 칸 · 진로계획 자료 2차 (2026-11-30, API 배포 127)
- **`achievement_records` 칸 더하기:** `doneItems`(직접 적은 한 일 줄 — 문자열만, 공백 한 칸·빈 줄 버림, 20줄·줄당 200자·합계 2000자로 **자름**) · `curriculumItems`(그 기록이 체크한 할 일 칸 번호 0~99, 겹침 하나로·오름차순·50개, 프로젝트만). `curriculumWeek`는 1~1000 정수나 null만, 루틴은 할 일 칸·주차를 버림. 빈 배열 = 비움, 안 보내면 그대로. 객체 값은 `$set`에 넣지 않음. 옛 기록은 두 칸이 없다(`default: undefined`). 글은 기록·오류 문구에 남기지 않는다.
- 정본·사본: 한 일 자르기 규칙의 정본은 서버 `cleanDoneItems`, 앱 `recordLog.cleanDoneLines`가 사본.
- **진로계획 라이브러리 2차 1묶음:** 기술·기능 14계획 25갈래에 직업 고유 걸음(바꾸기 7·더하기 7) · 건설업 기초안전보건교육(도배·타일·목수·건물 배관·중장비 필수, 플랜트 배관 선택) · 기사·기능사 응시료 164종목(큐넷 수수료 표 2026-11-30 기준, 종목 3개 이상이면 '종목마다 따로 내요') · 실기 걸음 메모 14곳 정리. 진로상담 검토 반영.

### 쉬어 간 날 (2026-11-30, API 배포 128)
- `weekly_schedules.restDays[]`(date·at·moved·skipped·kept·late)·`restUndone` — 기존 PUT 주간 일정으로만 저장(칸 더하기, 주 밖 날짜·틀린 모양·모르는 why는 버림, why 5가지). `at`(누른 시각)은 서버가 넣고 처음 값 유지, **모든 응답에서 뺀다**.
- 다시 만들 주 조회 응답에 `rebuild.restDays` — 옛 앱의 POST로 갈아 끼워도 restDays 유지. `scheduleReset`은 restDays가 있는 주를 지우지 않음(탈퇴·단계 리셋·계획 삭제에는 예외 없음 — 시험 고정).
- `weekly_reviews.stats`에 rest 칸 5개. `scripts/rest-day-stats.js`(읽기 전용 집계, 수만 출력, `--exclude-file`로 시험 계정 빼기).

### 쉬어 간 할 일 (2026-11-30 밤, API 배포 129)
- `weekly_schedules.restItems[]`(RestOneSchema — date·itemType·itemId·curriculumWeek·to 또는 why·at)·`restItemsUndone`. 오늘 할 일 하나만 쉬어 간 기록이다. 기존 PUT 주간 일정으로 `items`와 한 번에 보내고, 보낼 때만 통째로 바꾼다. 하루 쉬기처럼 `at`은 **모든 응답에서 뺀다**. 루틴의 to는 버리고, why는 네 가지만 받는다(late 없음).
- `restDays`에 넣지 않는다. 옛 앱(v0.1.59)이 restDays 항목을 모두 '하루를 쉬어 간 날'로 읽기 때문이다.
- `rebuild.restItems`가 함께 내려간다. `scheduleReset`은 restItems가 있는 주도 지우지 않는다. 탈퇴·어드민 삭제·단계 리셋·계획 삭제에서는 함께 지워진다(시험 고정).
- `weekly_reviews.stats`에 쉬어 간 할 일 칸 3개(restItems·restItemsSkipped·restItemsMovedDone)와 계산 판 `calc`(정수, 없으면 1)를 더했다.
- 집계 스크립트의 '옮긴 칸 마침'은 **최종 옮겨 간 날에 그 칸을 끝냈는가**로 바뀌었다(미리 하기로 당겨 끝낸 것 포함). 11-30 하루 쉬기 배포 뒤 저장된 `restMovedDone`은 옛 정의다.
- 옛 앱 + 새 서버 안전(시험·브라우저). 시험 240.
- 앱 짝: `c4486ae`(2026-12-05 스테이징)부터 쓰고, 운영 앱은 `v0.1.61`(2026-12-28)부터 쓴다. 옛 앱의 items만 저장은 restItems를 지킨다(배열로 보낼 때만 바꿈 — 시험 3).
- `scripts/check-method-sync.js`가 쉬기 계산 두 벌(앱 `lib/restDay.ts` 등 정본 ↔ `scripts/rest-day-stats.js` 사본)도 대조한다(API 130, 2026-12-05). 앱 폴더에 node_modules가 있어야 동작까지 돌린다.

### 진행 중 계획은 하나 (2026-12-28, API 배포 137, main `77bf766` — LHT-084 묶음 A)
- 규칙 정본 `services/planActive.js`: 한 사용자에게 진행 중(`active`) 계획은 하나. 시작하기(PUT `status:'active'`)를 하면 다른 진행 중 계획이 **끝난 계획** `completed` + `endedAt` + `endReason:'switched'` + `replacedBy`(새 계획 번호)가 된다. 남는 쪽은 `activatedAt`(새 칸)이 가장 늦은 것.
- 타임라인 저장은 초안이고 다른 진행 중 계획이 없을 때만 진행 중으로 바꾼다 — 첫 계획은 지금처럼 쓰기 단계 끝에 진행 중, 둘째 계획은 '시작하기'를 눌러야 진행 중. 휴지통 계획은 404.
- 동시에 두 요청이 와도 '시작 → 정리'로 하나로 모인다(동시 100번 시험에서 둘 남음·0개 남음 0). 트랜잭션은 쓰지 않아 몇 ms 사이 둘일 수 있다.
- 끝난 계획은 기본 목록에서 빠지고(옛 앱이 빈 순간 목록 첫 계획을 달성 화면에 싣지 않게), 상세·기록 API는 그대로 열린다. 기록은 옮기지 않고 그 계획에 남는다. 탈퇴·리셋 때 함께 지워진다. 지난 계획 목록(`/past`)·한 번에 갈아타기(`/start`)·옛 계획의 앞으로의 주간 일정 정리는 갈아타기 묶음 B.
- 어드민 회원 상세 계획 요약에 `deletedAt`·`endedAt`·`endReason`(화면 표시는 어드민 후속).
- 처리방침 개정 없음(지난 계획 = 진로계획·이용 기록, 탈퇴 시까지). 앱 태그 필요 없음(옛 앱이 보내는 status는 `active`뿐). 운영 수(12-28): 진행 중 둘인 계정 1(시험용, 기록 0 — 다음 시작 때 하나로).
- 확인: 시험 277(새 8, 임시 mongod) · 코드 리뷰 0건 · Lightsail 137 ACTIVE(`:lighthouse-api.app.45`) · 운영 swagger `endReason` · 시험 계정 목록 200.

### 시작 단계 측정 칸 · 어드민 목표 노출 좁히기 (2026-12-28, API 배포 136, main `e1d8f12`)
- `User.targetCareer.setAt`(처음 목표를 정한 때 — 목표를 바꿔도 덮어쓰지 않음, 칸이 생기기 전에 정한 목표엔 찍지 않음)·`setFrom`(`journey`·`browse`·`design`·`return`만). 목표 규칙은 `services/targetCareer.js` `nextTargetCareer`.
- `CareerPlan.origin`(`quick`·`edit`·`manual`) — 만들 때(POST)만 받고 고치기(PUT)는 받지 않는다. 목록 밖 값은 400 대신 버린다(측정 칸 때문에 목표 설정·계획 만들기가 실패하지 않게). 값 목록 `config/startMeasure.js`.
- 어드민 회원 상세는 목표를 `{refType, ref}`만, 목록은 `targetCareer.ref`만 돌려준다(새 칸이 어드민에 드러나지 않게). 목표 지우기·단계별 리셋·탈퇴 때 함께 지워진다(시험으로 고정).
- 처리방침 개정 없음(이미 적힌 '목표 진로'·'진로계획' 항목의 속성, 분석은 수·비율로만). 앱 짝은 스테이징(main `5edb9c5`) — 옛 앱·옛 서버 어느 쪽과 섞여도 칸이 비는 것뿐이다. `quick`·`return`은 걸음 ①-다 화면에서 보낸다.
- 확인: 시험 269(새 8 — 임시 mongod) · 코드 리뷰 0건 · Lightsail 136 ACTIVE(`:lighthouse-api.app.44`) · 운영 swagger에 새 칸.

### 예시 계획 첫 4주 · 기다림 과정 `waitGate` (2026-12-28, API 배포 135, main `1f1deb2`)
- 진로계획 라이브러리: 첫 4주의 오늘 할 일이 그 직업과 이어지게 고쳤다(관리자 6계획 첫 걸음 · 예술·방송·관광 · 서비스·운수·군 · 140101 포트폴리오 순서 · 배우·모델·변호사). 진로상담 평가 반영.
- 프로젝트 칸 `waitGate`(기다림 과정 — 운전 경력 1년·2년 등): 준비과정 응답·계획 저장·검사 스크립트가 함께 다룬다. 운전 기다림 걸음을 단계로 나누고 화물 대형 면허 위치를 고쳤다.
- 앱 짝 운영 `v0.1.61`(앞에 나감 — 옛 앱이 `waitGate`를 모르기 때문). 확인: 시험 261 · `plan-library-validate` 오류 0 · `plan-library-sync-check --base` 불일치 0 · 운영 응답 `GET /api/job/622201/preparation`에 `waitGate`.
