# PRISM — AI 창작 · 프롬프트 커뮤니티 (v2.0 · 무료 오픈·유입 중심)

AI로 만든 결과물을 올리면, **그 뒤의 프롬프트가 함께 붙는** 커뮤니티 웹앱입니다.
빌드 서버도, CDN도, 로그인 서버도 없이 **`index.html` 하나만 열면 100% 동작**합니다.

> **v2.0 — 무료 오픈·사용자 유입 중심 개편 (2026-12-30).** v1.2의 유료 상품 판매 동선(마켓 탭·유료 카드·프로모 스트립·프롬프트 잠금)을 모두 걷어내고, **첫 방문(Lv.1)부터 프롬프트 원문 열람 · 원클릭 복사 · 개선 제안 댓글 · 작품 업로드**가 바로 가능하도록 열었습니다. 하단 4번째 탭은 **리소스(무료 허브)** 로 바뀌어 무료 스타터 프롬프트 킷 3종 · 친구 초대/공유 카드 · 오늘의 AI 소식/주간 챌린지 바로 가기를 제공합니다. 등급(Seed → Builder → Master → Curator)은 결제 수단이 아니라 **성장·명예·참여 동기**(리믹스 · 베스트 프롬프트 투표 · 큐레이터 픽 · 주간 챌린지 개설)로 남아 있습니다.
>
> 인계·운영 문서: [`HANDOFF-INSTINCT.md`](./HANDOFF-INSTINCT.md) · v1.2 백업: `work/prism-v1.2-backup/`

- 모바일 390~430px 최적화 앱형 UI, 데스크톱에서는 중앙 폰 프레임 + 좌우 가이드 패널
- 다크 글래스 UI · Pretendard(로컬 번들) · 인라인 SVG 아이콘 · 로컬 SVG 아트워크
- **리소스**: 무료 스타터 프롬프트 킷 3종(4개 국어) · 친구 초대/공유 카드 · 오늘의 AI 소식·주간 챌린지 바로 가기
- 업로드·댓글·리액션·북마크·리믹스·투표·큐레이터 픽·킷 복사가 모두 `localStorage`에 저장됩니다
- KO / EN / ZH / JA 완전 다국어

---

## 1. 실행 방법

**가장 간단하게**

```
ai-community-site/index.html 을 브라우저로 연다
```

파일을 더블클릭하면 끝입니다. 외부 요청이 0건이라 오프라인에서도 그대로 뜹니다.

**로컬 서버로 열고 싶다면**

```bash
cd ai-community-site
python3 -m http.server 8080
# http://localhost:8080
```

**배포**

폴더를 그대로 올리면 됩니다. 빌드 단계가 없습니다.

- **Vercel (현재 라이브)**: https://prism-community-green.vercel.app/ — 프로젝트 Root Directory를 이 폴더로 지정 → Deploy
- **GitHub 저장소**: `CM-jccho/prism-community` (main 브랜치 루트에 이 폴더 내용). GitHub Pages로도 열 수 있습니다(Settings → Pages → Deploy from a branch → `main` / `/(root)` → `https://cm-jccho.github.io/prism-community/`).
- Netlify: 폴더를 드래그 앤 드롭

---

## 2. 첫 화면 (온보딩)

1. **닉네임** 입력 (2~14자)
2. **관심 AI 툴** 1개 이상 선택 (Claude, ChatGPT, Midjourney, Sora, Kling, Cursor, Runway, Suno, n8n …)
3. **시작하기** → `🌱 Lv.1 Seed`로 가입 완료 — 이 순간부터 프롬프트 원문 열람·복사·업로드·개선 제안이 모두 열려 있습니다

로그인 서버가 없는 데모이므로 입력값은 브라우저에만 저장됩니다. 다시 열면 온보딩은 건너뜁니다.

---

## 3. 등급과 참여 범위

| 할 수 있는 것 | 🌱 Lv.1 Seed | ⚡ Lv.2 Builder | 🔥 Lv.3 Master | 👑 Lv.4 Curator |
|---|:---:|:---:|:---:|:---:|
| 작품 감상 · 공감 리액션 | ✓ | ✓ | ✓ | ✓ |
| 일반 의견 댓글 | ✓ | ✓ | ✓ | ✓ |
| 프롬프트 원문 열람 | ✓ | ✓ | ✓ | ✓ |
| 프롬프트 복사 | ✓ | ✓ | ✓ | ✓ |
| 프롬프트 개선 제안 댓글 | ✓ | ✓ | ✓ | ✓ |
| 작품 업로드 | ✓ | ✓ | ✓ | ✓ |
| 리믹스(포크) 게시 | · | ✓ | ✓ | ✓ |
| 베스트 프롬프트 투표 | · | · | ✓ | ✓ |
| 큐레이터 픽 지정 | · | · | · | ✓ |
| 주간 챌린지 개설 | · | · | · | ✓ |

- **Lv.1부터 모두 무료·개방**: 프롬프트 원문·복사·업로드·개선 제안은 가입 즉시 가능합니다. 첫 방문자가 막히는 곳이 없습니다.
- **자동 승급(성장 동기)**: 프롬프트 3개 업로드 → Lv.2 Builder(리믹스 열림), 받은 추천 30개 → Lv.3 Master(베스트 투표 열림). Lv.4 Curator는 운영진이 직접 부여(큐레이터 픽·주간 챌린지 개설). 액션 직후 골드 토스트로 알림.
- **데모 등급 스위치**: `등급·랭킹` 탭의 내 등급 카드에서 `🌱 ⚡ 🔥 👑 / 자동`을 눌러 즉시 전환(데모 확인용). 전환하면 배지에 `데모` 표시가 붙고 `자동`을 누르면 활동 기반으로 돌아갑니다.
- **비공개 프롬프트**: 작성자가 업로드 시 “프롬프트 공개”를 끄면 원문 대신 비공개 안내만 보입니다(작성자 본인은 그대로 보임). 그 외의 잠금·블러 UI는 없습니다.

---

## 4. 화면과 기능

### 피드
- 상단: 인사말 + 내 등급 진행 바, 이번 주 챌린지 배너, **오늘의 AI 소식**(매일 자동 업데이트), 검색·카테고리 필터(전체/이미지/앱·툴/영상/자동화)·최신/인기 정렬
- 스크롤하면 검색·필터 바가 상단에 고정됩니다
- 카드: 작성자 등급 배지 · 툴 · 카테고리 · 시간, 큐레이터 픽 배지, **프롬프트 원문 + 원클릭 `복사` 버튼**, 🔥💡👏 리액션, 댓글 수, 북마크, 공유, 팔로우

### 작품 상세 (바텀시트)
- 결과물 · 작성자 · 제목 · 설명 · 태그
- 프롬프트 카드: **원문 전체**(스크롤), 공개/비공개 표시, 복사 횟수, **프롬프트 복사**(primary), **리믹스**(Lv.1에서는 “리믹스 · Lv.2”로 표시)
- 리액션 3종 토글, 저장·공유, **베스트 프롬프트 투표**(Lv.3+), **큐레이터 픽**(Lv.4)
- 댓글/답글: 등급 배지, `💬 의견` / `💡 프롬프트 개선 제안`(Lv.1부터) 유형 선택, 답글, 좋아요
- 하단 고정 입력창, `Shift+Enter` 줄바꿈, `Enter` 등록

### 업로드 (＋ 버튼)
- Lv.1부터 바로 폼이 열립니다(잠금 화면 없음)
- 결과물 이미지: 샘플 아트워크 6종 선택 **또는 파일 업로드**(자동 리사이즈 → JPEG)
- 제목, 카테고리, AI 툴, 사용한 프롬프트, 설명, 프롬프트 공개 여부
- 올리면 즉시 피드 최상단 반영 +120 XP, 챌린지 참여 수 증가, 3개째에 Lv.2 Builder 승급 토스트

### 탐색
- 검색(작품·프롬프트·크리에이터·툴·태그), 지금 뜨는 태그, 툴별 모아보기, 카테고리, 큐레이터 픽 그리드, 새로 올라온 작품

### 리소스 (무료 허브)
- **무료 스타터 프롬프트 킷 3종** — `아침 5분 업무 브리핑` · `SNS 카드뉴스 5장 기획` · `AI 티 나는 문장 다듬기`. 카드에 프롬프트 원문이 그대로 보이고 `프롬프트 복사` → 클립보드 + 토스트 + “📋 N회 복사됨”(`state.kitCopies`, 브라우저 저장). 문구·프롬프트는 `content.js`의 `kits`(4개 국어).
- **친구 초대 · 공유 카드** — 정규 주소 `https://prism-community-green.vercel.app/`(`app.js`의 `SITE_URL`) 표시. `링크 복사` = URL 복사, `초대 문구 복사` = 4개 국어 초대 문구 + URL 복사.
- **바로 가기** — `오늘의 AI 소식 보기`(피드의 일일 소식으로 스크롤+강조), `이번 주 챌린지 {tag} 참여하기`(등급·랭킹의 챌린지 블록으로 이동)

### 등급·랭킹
- 내 등급 카드: 등급 링, 다음 등급까지 진행 바, 활동 XP, 데모 등급 스위치
- 등급별 참여 범위 비교표(현재 등급 열 강조)
- 주간 인기 크리에이터 랭킹(내 순위 포함), 베스트 프롬프트 투표 순위
- 주간 챌린지 현황 · 참여하기, **Lv.4는 새 챌린지 개설 폼**

### 마이
- 프로필 카드(아바타·등급·가입일·관심 툴), 활동 통계 4종, 등급 진행 바
- 내 작품 / 저장한 작품 목록
- 설정: **무료 리소스**(리소스 탭 이동), 데모 등급 전환, 알림 토글, **데모 데이터 초기화**(두 번 눌러 확인), 저장 방식 안내(`v2.0`)

---

## 5. 다국어 (KO · EN · ZH · JA)

상단 헤더의 **🌐 KO** 칩(온보딩 화면에서는 오른쪽 위 언어 버튼)을 눌러 **한국어 / English / 中文 / 日本語**를 즉시 전환합니다.
선택 언어는 `localStorage`의 `prism.lang`에 저장되어 새로고침·재방문 후에도 유지되고, `<html lang>`과 문서 제목도 함께 바뀝니다.

**바뀌는 것** — 네비게이션·탭 이름(피드/탐색/**리소스**/등급·랭킹/마이), 온보딩, 등급명과 참여 범위 표, 챌린지 배너, 검색·필터·정렬, 업로드/상세/알림 시트의 모든 라벨·버튼·플레이스홀더·`aria-label`, 리액션 이름, 댓글 입력창, 토스트 메시지, 데스크톱 가이드 패널, **리소스 화면 전체(킷 이름·설명·프롬프트 원문·초대 문구·바로 가기)**, 샘플 작품 12편의 제목·설명·태그·댓글·작성자 표시 이름까지.

**바뀌지 않는 것** — 사용자가 입력한 닉네임과 작품 텍스트(원문 그대로), 샘플 프롬프트 원문(영문 프롬프트는 번역하지 않음), `@핸들`, PRISM 로고, 킷 프롬프트의 사용자가 채워 넣는 칸. 숫자·날짜·상대시간은 언어에 맞게 바뀝니다(`1.2K` / `1.2만` / `1.2万`, `42m ago` / `42분 전` / `42分钟前` / `42分前`).

| 파일 | 역할 |
|---|---|
| `i18n.js` | `KO` / `EN` / `ZH` / `JA` 사전(동일 키셋 373개), 언어 상태·저장, `t()`·숫자·상대시간 포맷 |
| `content.js` | 샘플 작품·댓글·챌린지·알림 + **무료 스타터 킷 3종(`kits`)**의 4개 국어 콘텐츠 |
| `index.html` | `data-i18n` / `data-i18n-html` / `data-i18n-ph` / `data-i18n-aria` 속성으로 정적 문구 연결 |
| `app.js` | 모든 렌더링 문자열을 `t('key')`로, 언어 변경 시 전체 재렌더 |

번역 키는 의미 단위(`nav.resources`, `res.kitsTitle` …)이고 한국어 사전이 기본값이자 폴백입니다. 언어를 추가하려면 `i18n.js`의 `LANGS`와 사전, `content.js`의 `texts`에 항목을 넣고, `index.html`의 `#lang-menu`와 `.ob-langs`에 버튼을 하나씩 추가하면 됩니다.

---

## 6. 데이터 · 저장

- 저장 위치: 브라우저 `localStorage` — 앱 상태 `prism.demo.v2`, 선택 언어 `prism.lang` (서버 전송 없음)
- 저장 항목: 가입 정보, 등급·데모 등급, 업로드한 작품(이미지는 리사이즈된 data URL), 댓글·답글, 리액션, 북마크, 투표, 팔로우, 챌린지, 알림 읽음 여부, **킷 복사 횟수(`kitCopies`)**
- 초기화: `마이 → 데모 데이터 초기화` 두 번 탭, 또는 브라우저 콘솔에서
  ```js
  localStorage.removeItem('prism.demo.v2'); location.reload();
  ```
- 저장 공간이 부족하면 토스트로 안내하고 앱은 계속 동작합니다(메모리 상태 유지)
- QA용 핸들: `window.PRISM_DEMO.state`, `window.PRISM_DEMO.lang`, `window.PRISM_DEMO.setLang('en')`, `window.PRISM_DEMO.version`(`'2.0.0'`)
- **결제 없음**: 앱 안에는 어떤 결제·판매 링크도 없습니다. 외부 판매 링크도 두지 않았습니다.

---

## 7. 매일 자동 업데이트되는 AI 소식 피드

피드 상단의 **“오늘의 AI 소식”** 섹션은 저장소의 `data/community-feed.json`을 읽어 그립니다. 그 파일은 GitHub Actions가 매일 09:10 KST에 공개 소스에서 실제 항목만 모아 갱신합니다.

**수집 소스 (전부 공개·무료·API 키 불필요)**

| 소스 | 엔드포인트 | 담는 것 |
|---|---|---|
| Hugging Face 모델 | `huggingface.co/api/models?sort=trendingScore` | 트렌딩 모델 12건 (좋아요·다운로드·태스크) |
| Hugging Face Daily Papers | `huggingface.co/api/daily_papers` | 오늘의 논문 10건 |
| Hugging Face Spaces | `huggingface.co/api/spaces?sort=trendingScore` | 바로 실행 가능한 데모 12건 |
| GitHub | `api.github.com/search/repositories` | 최근 2주 안에 푸시된 프롬프트/AI 저장소 16건 |
| Hacker News | `hn.algolia.com/api/v1/search` | 3일 안 포인트 40+ 스토리 10건 |

**동작 규칙**

- 항목 id는 `소스:원본id`라서 다시 돌려도 중복이 생기지 않습니다.
- 한 소스가 실패해도 나머지는 저장되고, **모든 소스가 실패하면 기존 파일을 건드리지 않고 종료코드 1**로 끝납니다(워크플로가 빈 파일을 커밋하지 않음).
- 내용이 실제로 바뀔 때만 파일을 다시 쓰고 커밋합니다.
- 사이트는 `raw.githubusercontent.com/CM-jccho/prism-community/main/data/community-feed.json`을 먼저 읽고, 실패하면 배포본에 포함된 `data/community-feed.json`으로 폴백합니다 → **재배포 없이 매일 갱신**.
- 2026-12-30 확인: 원격 파일은 2026-12-29 15:59 KST · 80건으로 갱신되고 있으며, 배포본 폴백 파일도 같은 내용으로 맞춰 두었습니다.
- 네트워크가 없거나 JSON이 없으면 섹션만 조용히 사라지고 앱은 그대로 동작합니다.

**직접 실행**

```bash
python3 scripts/update_feed.py          # 수집 → data/community-feed.json
python3 -c "import json;d=json.load(open('data/community-feed.json'));print(d['updatedAtKst'],d['count'])"
```

**워크플로**: `.github/workflows/daily-feed.yml` (매일 09:10 KST + 수동 실행, `contents: write`, 변경분만 커밋)

> ⚠️ 이 워크플로 파일은 GitHub App의 `workflows` 권한이 없어 자동화 도구로 푸시할 수 없습니다. GitHub 웹에서 파일을 추가해야 스케줄이 켜집니다. 자세한 체크리스트는 `HANDOFF-INSTINCT.md` 3장.

---

## 8. Supabase 연동 (실제 방문자가 서로의 글을 보는 커뮤니티)

지금 상태로도 앱은 완전히 동작합니다(로컬 `localStorage`). 아래 세 단계를 채우면 **모든 방문자가 같은 글·댓글을 보고 쓸 수 있는 실제 커뮤니티**가 됩니다.

1. **프로젝트 생성** — supabase.com 무료 플랜 → New project (리전: Northeast Asia (Tokyo) 권장)
2. **스키마 실행** — SQL Editor에 `supabase/schema.sql` 전체를 붙여 넣고 Run
   - `prism_posts`(작품명·프롬프트·도구·카테고리·태그·이미지·닉네임·좋아요·created_at)
   - `prism_comments`(post_id·닉네임·본문·종류·좋아요·created_at)
   - RLS: 읽기 전체 공개 · 익명 insert 허용(좋아요 0으로만) · update/delete 정책 없음 → 남의 글을 고치거나 지울 수 없음
   - 좋아요는 `security definer` RPC `prism_like_post` / `prism_like_comment`로만 +1
3. **키 연결** — `supabase.js` 맨 위 `CONFIG`에 Project URL과 **anon(publishable) 키**를 넣습니다. `service_role` 키는 절대 넣지 마세요.

```js
const CONFIG = window.PRISM_SUPABASE || {
  url: 'https://<project-ref>.supabase.co',
  anonKey: '<anon public key>'
};
```

연결되면 앱은 시작할 때 최근 글 60건을 불러와 피드에 합치고, 새 작품 업로드·댓글·🔥 좋아요를 서버에 기록합니다. 서버 호출이 실패하면 토스트로 알리고 로컬 상태는 유지합니다.

> 공개 쓰기 정책은 누구나 글을 쓸 수 있다는 뜻입니다. 스팸이 문제가 되면 Supabase Auth(익명 로그인)나 Edge Function의 rate limit을 추가하는 것을 권장합니다.

---

## 9. 파일 구조

```
ai-community-site/
├── index.html                  # 앱 셸 (탭, 시트, 온보딩 마크업, 언어 메뉴)
├── styles.css                  # 디자인 시스템 · 레이아웃 · 애니메이션 (리소스 스타일 포함)
├── i18n.js                     # KO/EN/ZH/JA 사전 + 언어 전환·포맷 (373키 × 4)
├── content.js                  # 샘플 작품·댓글·챌린지 + 무료 스타터 프롬프트 킷 3종 (4개 국어)
├── app.js                      # 상태 · 등급 로직 · 리소스 허브 · 렌더링 · 인터랙션
├── supabase.js                 # (선택) Supabase REST 클라이언트 — 키가 비면 완전 무동작
├── data/community-feed.json    # 매일 자동 갱신되는 AI 소식 (워크플로가 커밋)
├── scripts/update_feed.py      # 공개 소스 수집 스크립트
├── supabase/schema.sql         # 테이블 2개 + RLS + 좋아요 RPC
├── .github/workflows/daily-feed.yml  # 매일 09:10 KST 수집·커밋 (웹에서 추가 필요)
├── favicon.svg
├── images/                     # 로컬 SVG 아트워크 12종 (외부 CDN 없음)
│   ├── art-neon-city.svg       ├── art-brand.svg
│   ├── art-app-ui.svg          ├── art-shapes.svg
│   ├── art-film.svg            ├── art-audio.svg
│   ├── art-automation.svg      ├── art-storybook.svg
│   ├── art-botanical.svg       ├── art-nebula.svg
│   ├── art-portrait.svg        └── art-poster.svg
├── promo/                      # v2.0 런칭 홍보 문구 (KO/EN/ZH/JA + 발행 순서·체크)
│   ├── ko.md · en.md · zh.md · ja.md
│   └── README.md
├── assets/fonts/
│   ├── PretendardVariable.woff2
│   └── OFL.txt                 # Pretendard 라이선스 (SIL Open Font License)
├── preview-feed.png            # 검증 스크린샷 (390×844 @2x, KO)
├── preview-detail.png
├── preview-resources.png
├── preview-ranks.png
├── preview-en.png              # 영어 화면 검수용
├── preview-en-ranks.png
├── HANDOFF-INSTINCT.md         # Instinct 인계 문서 (v2.0)
└── README.md
```

---

## 10. 기술 메모

- **프레임워크 없음**: 바닐라 JS + CSS. `index.html`을 직접 열어도 동작하도록 `file://` 환경까지 고려했습니다.
- **핵심 자산 외부 요청 0건**: 아이콘은 전부 인라인 SVG, 아트워크는 로컬 SVG, 폰트는 로컬 woff2. CDN이 죽어도 깨지지 않습니다. 예외는 7장의 AI 소식 JSON 1건(실패해도 섹션만 숨김)과, Supabase 키를 넣었을 때의 글·댓글 API 호출뿐입니다.
- **모바일 퍼스트**: 390px 기준 설계, 430px까지 자연스럽게 확장, 560px 이하에서는 전체 화면. 320px에서도 가로 오버플로 0.
  데스크톱(1180px+)에서는 중앙 폰 프레임과 좌우 가이드 패널이 함께 보입니다.
- **접근성**: 시맨틱 버튼, `aria-pressed`/`aria-label`, 키보드 `Esc`로 시트 닫기, `prefers-reduced-motion` 대응.
- **바텀시트**: 스크림 탭 닫기, 핸들 드래그로 닫기, 내부 스크롤과 하단 고정 입력창.

### 커스터마이징 포인트

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 색상 · 라운드 · 탭 높이 | `styles.css` 맨 위 `:root` 변수 |
| 등급 이름 · 조건 · 참여 범위 | `app.js`의 `LEVELS`, `PERMS`, `BENEFITS` |
| **리소스 킷 3종 (이름·설명·프롬프트, 4개 국어)** | `content.js`의 `kits` |
| **초대/공유에 쓰는 사이트 주소** | `app.js`의 `SITE_URL` |
| AI 툴 목록 · 브랜드 색 | `app.js`의 `TOOLS` |
| 카테고리 | `app.js`의 `CATS` |
| 예시 작품 · 댓글 · 챌린지 (4개 국어) | `content.js`의 `PRISM_SEED_DATA` |
| UI 문구 · 번역 | `i18n.js`의 `KO` / `EN` / `ZH` / `JA` 사전 |
| 언어 목록 · 기본 언어 | `i18n.js`의 `LANGS` (`prism.lang`이 없을 때는 한국어) |
| 아트워크 | `images/*.svg` 교체 (카드가 4:5로 잘라 보여줍니다) |

---

## 11. 검증 결과 (v2.0 · 2026-12-30)

헤드리스 Chromium 자동화 **127개 체크 전부 통과**. 스크립트 `work/prism-v2-qa/verify_v2.py`, 결과 `work/prism-v2-qa/verify_v2_results.json`, 스크린샷 `work/prism-v2-qa/01~06-*.png`.

| 항목 | 결과 |
|---|---|
| 첫 진입(Lv.1) | 프롬프트 원문 그대로 노출(12/12 카드, blur 없음), 카드 원클릭 복사 → 클립보드 일치 + 복사 카운터 증가 |
| 잔존 유료·잠금 요소 | 유료 배지·가격·판매 링크·프로모 스트립·상품 카드·blur 잠금 UI **0건**(앱 소스 6개 파일 정적 스캔 + 4개 국어 화면 텍스트 스캔) |
| 리소스 탭 | 무료 킷 3종 표시·복사(클립보드 일치·토스트·카운터), 링크 복사 = `https://prism-community-green.vercel.app/`, 초대 문구 복사(URL 포함), 오늘의 AI 소식·주간 챌린지 바로 가기 |
| 등급·성장 | 참여 범위 표 10행(첫 6행 Lv.1 개방, 리믹스 Lv.2, 투표 Lv.3, 픽·챌린지 Lv.4), 업로드 3회 → Lv.2 자동 승급, 데모 Lv.4에서 큐레이터 도구·챌린지 개설 노출 |
| 기존 기능 회귀 | 피드·탐색 검색·업로드·상세 복사·개선 제안 댓글·리액션·북마크·랭킹·마이·알림 모두 정상 |
| 언어 | KO/EN/ZH/JA 전환 시 5개 탭+상세 시트+토스트에 한국어 잔존 0건, 리소스·킷·초대 문구까지 번역 |
| 레이아웃 | 390·320·1280·1440px 모두 가로 오버플로 0, 탭 라벨 잘림 0, 업로드 FAB 뷰포트 내 |
| 데스크톱 | 폰 프레임(430px) + 좌우 가이드 패널, 가이드 6단계 |
| 오류 | 콘솔 에러·페이지 에러 0건 (모든 컨텍스트) |

> 검증은 `python3 -m http.server`로 배포와 같은 HTTP 조건에서 수행했습니다. 실행 명령:
> `LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu:/workspace/.libs/flat python3 work/prism-v2-qa/verify_v2.py`

이전 이력: v1.2(수익화 버전, 2026-11-20 · 59체크)는 `work/prism-v1.2-backup/`에 원본과 함께 보존되어 있습니다.

스크린샷: `preview-feed.png`, `preview-detail.png`, `preview-resources.png`, `preview-en.png`, `preview-ranks.png`, `preview-en-ranks.png` (원본: `work/prism-v2-qa/01~09-*.png`)

---

## 12. 라이선스

- 코드: 이 데모 프로젝트용으로 자유롭게 수정·배포 가능
- Pretendard: Copyright (c) 2021 Kil Hyung-jin, SIL Open Font License 1.1 (`assets/fonts/OFL.txt`)
