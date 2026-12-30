# PRISM — Instinct 인계 문서 (v2.0 · 무료 오픈·유입 중심)

- 인계일: 2026-12-30 · 전달: MOA (조재철 님) → Instinct
- 소스 위치: `ai-community-site/` · v1.2 백업: `work/prism-v1.2-backup/`
- **현재 상태(2026-12-30 10:50 KST): v2.0 프로덕션 배포·실서버 검증 완료(61/61 PASS) + `CM-jccho/prism-community` main 반영 완료.** 인계 후 첫 단계는 운영·유입 고도화(7장 권장 과제)입니다.

---

## 1. 한눈에

| 항목 | 값 |
|---|---|
| 서비스 | AI로 만든 결과물과 **그 뒤의 프롬프트**를 나누는 무료 모바일 퍼스트 커뮤니티 |
| 라이브 URL | https://prism-community-green.vercel.app/ (v2.0 배포·실서버 검증 완료 · 2026-12-30, 배포 `dpl_DGcV18xsXurHv84i1mLp1TFsXJmr`) |
| GitHub 저장소 | `CM-jccho/prism-community` (main 브랜치 루트 = 이 폴더 내용) |
| 스택 | 빌드 없는 정적 사이트 — `index.html` + `app.js` + `i18n.js` + `content.js` + `styles.css` + `supabase.js` |
| 외부 요청 | CDN·폰트 0건(로컬 Pretendard woff2, 로컬 SVG 아트워크). 예외: 매일 AI 소식 JSON 1건(실패 시 로컬 폴백), Supabase 키를 넣었을 때만 REST 호출 |
| 언어 | 한국어 · English · 中文 · 日本語 (KO가 기본이자 폴백) |
| 저장 | 브라우저 `localStorage` — 앱 상태 `prism.demo.v2`, 언어 `prism.lang`. 서버 없이도 전 기능 동작 |

**로컬 실행**

```bash
cd ai-community-site
python3 -m http.server 8080          # http://localhost:8080
# 또는 index.html을 브라우저로 바로 열어도 동작(file://)
```

---

## 2. v1.2 → v2.0 무엇이 바뀌었나

사용자 지시: *“유료팩을 바로 구매하기보다 사용자를 늘리기 위한 걸로 재정비”*.

| 영역 | v1.2 | v2.0 |
|---|---|---|
| 하단 탭 4번째 | **마켓** (유료 상품 카드 2종·가격/할인·환불 고지·외부 판매 링크·프로모 스트립) | **리소스** (무료 허브, 4개 국어) |
| 프롬프트 접근 | Lv.1은 블러 잠금, Lv.2부터 원문·복사·개선 제안·업로드 | **Lv.1(첫 방문)부터 원문 열람·원클릭 복사·개선 제안 댓글·작품 업로드 전부 가능** |
| 피드 카드 | 잠긴 프롬프트 + “레벨업/유료팩으로 열기” 두 버튼 | 프롬프트 원문 + **원클릭 복사 버튼**(`data-act="copy"`) |
| 등급(Seed→Builder→Master→Curator) | 결제·잠금 해제 수단 | **성장·명예·참여 동기**: Lv.2 리믹스 · Lv.3 베스트 프롬프트 투표 · Lv.4 큐레이터 픽·주간 챌린지 개설 |
| 상세 시트 | 잠금 안내 안에 레벨업/구매 버튼 | 원문 카드 + 복사(primary) + 리믹스(Lv.1은 “리믹스 · Lv.2” 표기) |
| 마이 | 프로 배지·프로 패스 상태 행 | **무료 리소스** 행(리소스 탭으로 이동) |
| 제거된 것 | — | 프로모 스트립, 프로 체험용 데모 플래그(`user`의 데모 스위치), 상품 커버 이미지 2종, 결제/환불 고지, 관련 i18n 키 87개 |
| 추가된 것 | — | 무료 스타터 프롬프트 킷 **3종**(4개 국어, `content.js`의 `kits`), 친구 초대/공유 카드(라이브 링크 원클릭 복사 + 초대 문구 복사), 오늘의 AI 소식·주간 챌린지 바로가기, 카드 원클릭 복사, 비공개 프롬프트 안내 문구 |

**리소스 탭 구성**

1. **무료 스타터 프롬프트 킷 3종** — `아침 5분 업무 브리핑`(업무 요약), `SNS 카드뉴스 5장 기획`, `AI 티 나는 문장 다듬기`(퇴고). 각 카드에 프롬프트 원문을 그대로 보여 주고 **프롬프트 복사** 버튼 → 클립보드 + 토스트 + “N회 복사됨” 카운터(`state.kitCopies`).
2. **친구 초대 · 공유 카드** — 정규 URL `https://prism-community-green.vercel.app/` 표시. `링크 복사`(= URL) / `초대 문구 복사`(= 4개 국어 초대 문구 + URL). 위치: `app.js`의 `SITE_URL` 상수.
3. **바로 가기** — `오늘의 AI 소식 보기`(피드의 일일 소식 섹션으로 스크롤+강조), `이번 주 챌린지 {tag} 참여하기`(등급·랭킹의 챌린지 블록으로 이동).

### 바뀐 파일 (모두 `ai-community-site/` 안)

| 파일 | 변경 |
|---|---|
| `app.js` | `PERMS[1]` 개방, `BENEFITS` 최소 등급 재배치(promptView·copy·suggest·upload=1), `SHOP`/`krw`/`isPro`/`setPro`/`openMarket`/`renderMarket` 제거 → `SITE_URL`·`KITS`·`renderResources`·`kitCard`·`copyKit`·`copySiteLink`·`copyInviteText`·`goDaily` 추가. 카드/상세의 잠금 UI 제거, 카드 복사 버튼 추가, 마이 탭 프로 행→무료 리소스 행, `PRISM_DEMO.version = '2.0.0'` |
| `i18n.js` | KO/EN/ZH/JA에서 유료·잠금 키 87개 제거, 32개 문구를 무료 오픈 톤으로 갱신, `res.*`·`nav.resources`·`aria.resourcesScreen`·`post.private*`·`post.copy`·`my.res*`·`toast.kitCopied`·`toast.inviteCopied`·`toast.privateLocked` 등 29개 추가(4개 국어 동일 키셋 373개) |
| `content.js` | `kits` 배열 추가 — 3종 × 4개 국어(`name`, `tag`, `desc`, `prompt`). `PRISM_SEED_DATA`가 `{ authors, posts, challenge, notifications, kits }` 반환 |
| `index.html` | 마켓 탭/스크린 → 리소스 탭/스크린(선물 상자 아이콘), 정적 문구·가이드 6단계·메타 description 갱신, 스크립트 `?v=2.0.0` |
| `styles.css` | 마켓/프로/상품/잠금(blur·lock-veil·unlock-row) 규칙 제거 → 리소스(킷 카드·공유 카드·바로 가기·복사 버튼) 스타일 추가. `daily.flash` 추가 |
| `images/` | `shop-moa-hive.svg`, `shop-cast-iron.svg` 삭제 (v1.2 백업에 보존) |
| `README.md` | v2.0 기준으로 전면 갱신 |
| `promo/*` | 런칭 홍보 문구를 v2.0(무료 오픈·초대)용으로 재작성(KO/EN/ZH/JA) |
| `HANDOFF-INSTINCT.md` | 이 문서 |

### 롤백

`work/prism-v1.2-backup/`의 내용을 `ai-community-site/`에 덮어쓰면 v1.2로 그대로 돌아갑니다(백업은 2026-12-30 10:12 KST 시점 원본).

---

## 3. 매일 자동 업데이트 (오늘의 AI 소식) — 실행·활성화 체크리스트

**구성**

- 수집기: `scripts/update_feed.py` — 무료·공개·키 불필요 소스 5곳에서 실제 항목만 모아 `data/community-feed.json`에 저장.
  - Hugging Face 모델(`/api/models?sort=trendingScore`), HF Daily Papers, HF Spaces(트렌딩), GitHub 검색(최근 2주 푸시된 prompt/AI 저장소), Hacker News(Algolia, 3일 내 40+ 포인트).
  - 항목 id = `소스:원본id` → 재실행해도 중복 없음. 모든 소스 실패 시 기존 파일 유지 + 종료코드 1(빈 파일 커밋 방지). 내용이 바뀔 때만 파일 기록.
- 워크플로: `.github/workflows/daily-feed.yml` — `cron: '10 0 * * *'`(= 매일 09:10 KST), `workflow_dispatch`(수동 실행), `permissions: contents: write`, 변경분만 커밋(`prism-feed-bot`).
- 사이트 쪽: `app.js`의 `DAILY_FEED_URLS`가 **① `raw.githubusercontent.com/CM-jccho/prism-community/main/data/community-feed.json` → ② 배포본의 `data/community-feed.json`** 순으로 읽음. 그래서 **재배포 없이 매일 갱신**되고, 네트워크가 없으면 섹션만 조용히 숨습니다.

**체크리스트 (순서대로)**

1. **워크플로 파일이 저장소에 실제로 있는지 확인** — 이전 단계에서 GitHub App 토큰에 `workflows` 권한이 없어 자동 푸시가 막혔습니다. 없으면 GitHub 웹 UI에서 `.github/workflows/daily-feed.yml`을 직접 추가하거나, `workflow` 스코프가 있는 계정 PAT로 커밋하세요.
2. **Actions 권한 확인** — 저장소 Settings → Actions → General → Workflow permissions가 *Read and write* 인지(또는 워크플로 파일의 `permissions: contents: write`가 동작하는지).
3. **수동 1회 실행** — Actions 탭 → “Daily AI feed update” → *Run workflow*. 로그에서 소스별 수집 건수(`Hugging Face models (12)` 등)와 커밋 생성 여부를 확인.
4. **상태 확인(2026-12-30 기준)** — 원격 `data/community-feed.json`은 **2026-12-29 15:59 KST · 80건**으로 최신이었습니다 → 워크플로가 이미 돌고 있는 것으로 보입니다. 사이트가 먼저 읽는 것도 이 원격 파일이라 피드 상단 날짜가 매일 바뀝니다. 배포본에 들어가는 폴백 파일(`ai-community-site/data/community-feed.json`)도 같은 내용(2026-12-29 15:59 KST · 80건)으로 갱신해 두었습니다.
   - 수동 확인: `python3 -c "import json;d=json.load(open('data/community-feed.json'));print(d['updatedAtKst'],d['count'])"`
   - Actions 탭에서 최근 실행이 초록인지, 실패가 이어지면 로그의 `failedSources`를 확인하세요. 로컬에서 새로 돌리려면 `python3 scripts/update_feed.py`.
5. **사이트에서 확인** — 피드 상단 “오늘의 AI 소식” 헤더의 `YYYY.MM.DD 업데이트` 날짜가 새 날짜로 바뀌는지 확인(재배포 없이 바뀌면 정상).
6. **실패 동작 이해** — 한 소스가 실패해도 나머지는 저장. 전부 실패하면 exit 1 → 커밋 없음. 사이트 fetch가 실패하면 배포본 로컬 JSON으로 폴백, 그것도 없으면 섹션 숨김.

---

## 4. Supabase 실제 커뮤니티 연동 절차

지금 상태로도 앱은 100% 동작합니다(로컬 데모). 아래를 채우면 **모든 방문자가 같은 글·댓글을 보고 쓰는 실제 커뮤니티**가 됩니다.

1. **프로젝트 생성** — supabase.com 무료 플랜 → New project (리전: Northeast Asia (Tokyo) 권장).
2. **스키마 실행** — Dashboard → SQL Editor에 `supabase/schema.sql` **전체**를 붙여 넣고 Run.
   - `prism_posts`(제목·설명·프롬프트·툴·카테고리·태그·이미지 URL·닉네임·핸들·likes·created_at) / `prism_comments`(post_id·닉네임·본문·kind·likes·created_at)
   - RLS: select 전체 공개 · insert는 anon/authenticated 허용하되 `likes = 0` & `created_at <= now() + 5분`만 · update/delete 정책 없음(남의 글을 고치거나 지울 수 없음)
   - 좋아요는 `SECURITY DEFINER` RPC `prism_like_post` / `prism_like_comment`로만 +1 (anon에 execute 권한 부여)
3. **키 연결** — `supabase.js` 맨 위 `CONFIG`(또는 `window.PRISM_SUPABASE`)에 **Project URL**과 **anon(publishable) 키만** 넣습니다.

```js
const CONFIG = window.PRISM_SUPABASE || {
  url: 'https://<project-ref>.supabase.co',
  anonKey: '<anon public key>'
};
```

4. **동작 확인** — 키를 넣으면 시작 시 최근 글 60건을 불러와 피드에 합치고, 업로드·댓글·좋아요를 서버에 기록합니다. 서버 호출 실패 시 토스트 안내 후 로컬 상태는 유지. 키가 비어 있으면 요청을 한 번도 보내지 않습니다(`ready()`).
5. **알아 둘 한계** — 공개 insert 정책은 누구나 글을 쓸 수 있다는 뜻입니다. 스팸이 문제가 되면 Supabase Auth(익명 로그인) 또는 Edge Function rate limit·moderation을 추가하세요. 이미지는 400KB 이하 data URL/외부 URL만 저장됩니다. 서버 글은 author level 1로 표시됩니다.
6. **키 노출 범위** — anon 키는 클라이언트에 넣는 공개 키입니다(RLS가 방어). **`service_role` 키·DB 비밀번호·JWT secret은 절대 넣지 마세요.**

---

## 5. 배포 체크리스트 (v2.0를 라이브로 올리기)

- [x] `ai-community-site/` 변경분을 `CM-jccho/prism-community` main에 커밋·push (index.html, app.js, i18n.js, content.js, styles.css, README.md, HANDOFF-INSTINCT.md, promo/*, images/shop-*.svg 삭제) — 2026-12-30 완료
- [x] Vercel 프로덕션 배포 — 2026-12-30 `vercel deploy --prod` 완료 (`dpl_DGcV18xsXurHv84i1mLp1TFsXJmr`, READY, alias `prism-community-green.vercel.app` 유지). **참고: 이 Vercel 프로젝트는 GitHub 저장소와 자동 배포 연결(`gitRepository`)이 없습니다.** 코드를 바꾼 뒤에는 push만으로 반영되지 않으니 다시 `vercel deploy --prod`(또는 Vercel 대시보드 배포)로 올려야 합니다. 프로젝트 ID `prj_rpSVtxr5yD3E9qtkcWakpNKFyD6W`, 팀 `jojos-projects-ae81ae4b`.
- [x] 배포 후 https://prism-community-green.vercel.app/ 에서 확인 (실서버 QA 61/61 PASS, `work/prism-v2-live-qa/verify_live.py`):
  - [x] 첫 화면에서 온보딩 → 피드 카드의 **프롬프트 원문이 그대로 보이고**, 카드의 **복사** 버튼 → “프롬프트를 복사했어요” 토스트
  - [x] 하단 탭: 피드 · 탐색 · **리소스** · 등급·랭킹 · 마이
  - [x] 리소스 탭: 무료 킷 3종 복사·”N회 복사됨”, 링크 복사 = `https://prism-community-green.vercel.app/`, 초대 문구 복사, 오늘의 AI 소식·주간 챌린지 바로 가기
  - [x] KO/EN/ZH/JA 전환 시 한국어 잔존 0건 (로컬 E2E 127/127에 포함 · 실서버는 KO·EN 확인)
- [ ] Actions에서 AI 소식 1회 수동 실행 → 피드 상단 날짜 갱신 확인 (2026-12-30 기준 원격 `data/community-feed.json`이 2026-12-29 15:59 KST · 80건으로 최신 — 워크플로가 매일 커밋 중)
- [ ] (선택) Supabase 키 연결 → 새 글/댓글이 다른 브라우저에서도 보이는지

---

## 6. 보안 주의 (반드시 지킬 것)

- **절대 커밋·문서·스크린샷에 넣지 말 것**: Vercel 토큰(예: `work/moa-office/.vercel-token` 같은 로컬 파일), GitHub PAT, Supabase `service_role` 키·DB 비밀번호, Slack 토큰, 기타 `.env`.
- 배포용 토큰은 저장소 밖 환경변수로만 주입하고, 로그·에러 메시지에 출력하지 마세요.
- 클라이언트에 들어가는 비밀은 **Supabase anon(publishable) 키뿐**입니다. 그 외 키가 `supabase.js`/`app.js`/`index.html`에 들어가면 즉시 제거.
- `supabase/schema.sql`의 RLS 정책(update/delete 없음, likes=0 insert 고정, 좋아요는 RPC만)을 약화하지 마세요.
- 저장소는 공개 상태를 전제로 하며, 현재 사용자 개인정보(이메일·전화번호 등)는 코드·데이터에 없습니다(닉네임만 브라우저 localStorage).
- 이 문서에는 어떤 토큰도 적지 않았습니다.

---

## 7. 다음 권장 과제 (우선순위 순)

1. **공유 OG 메타 강화** — 현재 `index.html`에는 `title`·`description`·`theme-color`·`favicon`만 있고 `og:*` / `twitter:card` / `og:image`가 없습니다. 1200×630 OG 이미지 1장(브랜드 + 4개 국어 문구)과 `og:title/og:description/og:image/og:url`, `twitter:card=summary_large_image`를 추가하면 카톡·스레드·X·디스코드 링크 미리보기가 좋아집니다. 개별 작품 공유(`#post-<id>`) 딥링크는 아직 OG에 반영되지 않으니, 필요하면 정적 호스팅에서도 동작하는 방식(쿼리 파라미터 + 엣지 함수/Vercel OG)을 검토하세요.
2. **주간 챌린지 리텐션** — 챌린지 마감 D-day 알림·새 주제 교체 루틴, 참여자 수 실제 집계(Supabase 집계 또는 글 태그 카운트), “이번 주 챌린지 참여 0/1” 넛지, 챌린지 태그 필터·배너에서 참여 작품 모아보기.
3. **성장 지표 추적** — Vercel Analytics(웹) 또는 Plausible로 다음 퍼널을 계측: 첫 방문 → 프롬프트 복사 → 업로드 → 리소스 킷 복사 → 초대 문구/링크 복사 → 재방문. 초대 링크에 `?ref=` 파라미터를 붙여 초대 유입을 구분하고, Supabase 글·댓글 수·일간 활성 작가 수를 주 1회 기록.
4. **리소스 킷 운영 루틴** — `content.js`의 `kits` 배열만 바꾸면 4개 국어로 반영됩니다. 계절/트렌드에 맞춰 월 1회 교체·추가하고, “복사됨” 카운터는 로컬 값이므로 실제 인기 순위는 이벤트 계측으로 보완하세요.
5. **첫 방문 마찰 줄이기(선택)** — 온보딩 오버레이(닉네임 2자 + 관심 툴 1개)를 ‘구경하기’로 건너뛰는 선택지를 둘지 검토. 지금은 닉네임만 넣으면 바로 참여 가능한 수준입니다.
6. **접근성·성능 유지** — 시맨틱 버튼, `aria-label`/`aria-pressed`, `Esc` 닫기, `prefers-reduced-motion`, 320px 가로 오버플로 0을 회귀 체크로 유지하세요(`work/prism-v2-qa/verify_v2.py`).

---

## 8. v2.0 검증 기록 (2026-12-30)

- 로컬 서빙: `python3 -m http.server` (배포와 같은 HTTP 조건), 헤드리스 Chromium(Playwright)
- 스크립트: `work/prism-v2-qa/verify_v2.py` · 결과 JSON: `work/prism-v2-qa/verify_v2_results.json`
- **127개 체크 전부 통과** — 390×844 KO 전체 플로우(첫 진입 Lv.1 프롬프트 원문·원클릭 복사·상세 복사·개선 제안 댓글·업로드 3회→Lv.2 승급·리소스 킷 복사·초대 링크/문구 복사·바로 가기·등급 혜택표·데모 Lv.4 큐레이터 도구·탐색 검색·마이·알림·언어 전환), 320×568 전 탭 오버플로 0, 1280×800·1440×900 데스크톱, EN/ZH/JA 전 탭+상세 한국어 잔존 0·오버플로 0, 콘솔/페이지 에러 0, 소스 잔존 유료 문구 0.
- 스크린샷: `work/prism-v2-qa/01-feed-mobile-ko.png`, `02-detail-prompt-open-ko.png`, `03-resources-mobile-ko.png`, `04-feed-desktop-en.png`, `05-resources-mobile-{en,zh,ja}.png`, `06-resources-desktop-en.png`, `07-feed-first-card-ko.png`(카드의 열린 프롬프트+복사 버튼), `08-ranks-mobile-ko.png`, `09-ranks-mobile-en.png`
- 재검증 명령:
  ```bash
  LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu:/workspace/.libs/flat \
    python3 work/prism-v2-qa/verify_v2.py
  ```
- **실서버 검증(2026-12-30 10:51 KST)** — `https://prism-community-green.vercel.app/` 대상 `work/prism-v2-live-qa/verify_live.py` → **61/61 PASS** (HTTP 200, v2.0.0, Lv.1 프롬프트 원문·복사, 리소스 킷 3종·초대 링크/문구, `PRO`/마켓/래피드 0건, `community-feed.json` 80건·2026.12.29 표시, EN 5개 탭 한국어 잔존 0, 콘솔·페이지 에러 0). 스크린샷 `work/prism-v2-live-qa/01~08-*.png`.

---

## 9. 문의·경계

- 서비스 문구·디자인 방향의 최종 결정권은 조재철 님에게 있습니다. 제품 성격을 바꾸는 변경(다시 유료 요소 도입, 랭킹 제도 변경 등)은 먼저 조재철 님께 확인하세요.
- 2026-12-30 10:48~10:55 KST에 **Vercel 프로덕션 재배포 → 실서버 검증(61/61 PASS) → GitHub main push → Slack Instinct DM 인계**를 완료했습니다.
- 배포 수단: Vercel CLI(`vercel deploy --prod`, 토큰은 저장소 밖에서만 주입). `.vercelignore`로 `HANDOFF-INSTINCT.md`는 공개 사이트 배포에서 제외됩니다(저장소에는 포함).
