# Changelog

이 문서는 유천엔바이로 수처리 계산기(`YC_Calc`)의 주요 변경 사항을 기록합니다.

## [1.0.1] - 2026-12-02

약품투입량 계산기를 처음 열 때 보이는 기본값을 바꿨습니다. ↻ 입력 초기화 버튼의 동작과 다른 계산기의 기본값은 그대로입니다.

### 변경

#### 약품투입량 → PAC 투입량 초기값 (`874ed41`)

| 항목 | 이전 | 이후 |
| --- | --- | --- |
| 시설용량 (`capacity`) | `1000` | `0` |
| 투입량 (`dose`) / 분당 투입량 (`minuteDose`) | `20` / `10` | `0` / `0` |
| 비중 (`specificGravity`) | `1.2` | `1.368` |
| 가동시간 (`operationHours`) | `24` | `24` (유지) |

#### 약품투입량 → 폴리머 투입량 초기값 (`874ed41`)

| 항목 | 이전 | 이후 |
| --- | --- | --- |
| 시설용량 (`capacity`) | `1000` | `0` |
| 투입량 (`dose`) | `2` | `0.1` |
| 용해농도 (`dissolution`) | `0.2` | `0.1` |

#### 반영 파일

- `app/page.js`
- `outputs/index.html`
- `outputs/waterwork-offline.html`
- `outputs/yucheon-enviro-calculator-offline.html`

#### 버전

- `package.json` 버전을 `1.0.0`에서 `1.0.1`로 올렸습니다.

## [1.0.0] - 2026-12-01

`2026-07-28`부터 `2026-10-06`까지 작성된 초기 12개 커밋(`6a957cd` ~ `d1b4419`)을 하나로 묶은 첫 기준 버전입니다.

### 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | 유천엔바이로 수처리 계산기 (`YC_Calc`) |
| 저장소 | <https://github.com/bskyd96-lgtm/YC_Calc> |
| 배포 URL | <https://yc-calc-swart.vercel.app/> |
| `package.json` 버전 | `1.0.0` (패키지명 `waterwork-calculator`) |
| 주요 스택 | Next.js `15.5.9`, React `19.0.0`, pnpm, Vercel |
| 통합 범위 | 커밋 12건, `2026-07-28 13:30` ~ `2026-10-06 10:52` (KST) |

### 주요 변경 요약

#### 핵심 기능 및 초기 구축

- "워터워크 계산실"이라는 이름으로 수처리 계산 데스크를 처음 구축했습니다. 유량 환산, 체류시간, 약품 주입, 오염 부하, 제거 효율 등 범용 계산기 5종과 Next.js 앱 구조(`app/page.js`, `app/layout.js`, `app/globals.css`), pnpm 설정이 포함되었습니다. (`6a957cd`)
- 유천엔바이로 브랜딩(로고, 사이트명)을 적용하고, 초기 계산기 5종을 유천엔바이로 실무 계산식 9종으로 모두 교체했습니다. 9종은 4개 대분류로 묶었고, 기존 사이드 메뉴를 대분류 메뉴로 바꿔 ☰ 버튼으로 접고 펼 수 있게 했습니다. (`018bb99`)
  - 수리계산: 월류수심, 시설용량(평웨어), 오리피스, V-노치, 필요구경
  - 혼화조: 혼화조
  - 약품투입량: PAC 투입량, 폴리머 투입량
  - 무기응집제투입량계산식: 무기응집제 투입량
- 계산기 대분류를 고르는 홈 화면을 추가했습니다. (`e08ebff`)

#### UI/UX 개선

- 로고 표시 크기를 조정했습니다. (`3c1d2bc`)
- 카테고리에 들어가면 화면 맨 위로 스크롤되도록 했습니다. (`4ef5b45`)
- 홈 화면에서 카테고리를 열 때 화면이 다 그려진 뒤에 맨 위로 스크롤되도록 시점을 보정해, 스크롤 위치가 어긋나지 않게 했습니다. (`1fa7c3b`)
- 홈 화면 카드나 사이드 메뉴에서 카테고리를 고르면 메뉴가 닫히고 화면이 부드럽게 맨 위로 이동합니다. 동작 줄이기(`prefers-reduced-motion`) 설정에서는 애니메이션 없이 바로 이동합니다. (`7bdf182`)
- 홈 화면과 계산기 화면이 같은 Sticky 사이드 내비게이션을 쓰도록 통합했습니다. 상단 스크롤 시간을 0.81초에서 0.5초로 줄였고, 쓰지 않는 CSS와 `Field`의 `hint` 속성을 정리했습니다. (`26f3cf6`)

#### PWA·오프라인·배포 환경

- PWA 지원을 추가했습니다. `manifest.webmanifest`, 192/512 아이콘, Service Worker(`public/sw.js`), 등록 스크립트(`app/pwa-register.js`)가 포함됩니다. (`018bb99`)
- 오프라인 HTML 산출물 2종을 추가했습니다. (`018bb99`)
  - `outputs/yucheon-enviro-calculator-offline.html`: 로고를 Base64로 내장한 단일 파일
  - `outputs/waterwork-offline.html`: 같은 폴더의 로고 파일(`outputs/yucheon-enviro-logo.png`)을 참조
- 온라인일 때는 최신 콘텐츠를 받아오고, 오프라인일 때는 캐시된 화면을 보여주도록 Service Worker 전략을 개선했습니다. (`d531139`)
- Vercel 빌드 설정(`vercel.json`: Next.js 프레임워크, `pnpm install --frozen-lockfile`, `pnpm run build`)과 정적 진입점 `outputs/index.html`을 추가했습니다. `outputs/index.html`은 `outputs/yucheon-enviro-calculator-offline.html`과 같은 내용입니다. (`07b7cd9`)
- pnpm에서 `sharp` 빌드 스크립트를 승인했습니다(`pnpm-workspace.yaml`). (`7abccb9`)
- UI가 바뀔 때마다 `outputs/` 아래 HTML 3종도 같이 갱신했습니다. (`e08ebff`, `4ef5b45`, `3c1d2bc`, `1fa7c3b`, `7bdf182`, `26f3cf6`)

#### 워크플로 및 문서화

- `AGENTS.md`에 작업 저장소 경로, Google Drive 동기화 확인 절차, GitHub 푸시와 Vercel 배포 검증을 포함한 릴리스 절차를 기록했습니다. (`d1b4419`)

### 전체 커밋 이력 (시간순, 총 12건)

| # | SHA | 날짜 (KST) | 작성자 | 원본 커밋 메시지 | 주요 변경 파일 / 요약 |
| --- | --- | --- | --- | --- | --- |
| 1 | `6a957cd` | 2026-07-28 13:30 | Codex | Build water treatment calculation desk | `app/page.js`, `app/layout.js`, `app/globals.css`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `.gitignore`, `.openai/hosting.json` — "워터워크 계산실" 최초 구축, 범용 계산기 5종 (8개 파일, +896) |
| 2 | `7abccb9` | 2026-07-28 13:33 | Codex | Approve required sharp build | `pnpm-workspace.yaml` — `sharp` 빌드 승인 |
| 3 | `018bb99` | 2026-08-03 11:35 | bskyd96-lgtm | Publish Yucheon Enviro calculator | `app/page.js`, `app/layout.js`, `app/globals.css`, `app/pwa-register.js`, `public/manifest.webmanifest`, `public/sw.js`, `public/pwa-icon-192.png`, `public/pwa-icon-512.png`, `public/yucheon-enviro-logo.png`, `outputs/waterwork-offline.html`, `outputs/yucheon-enviro-calculator-offline.html`, `outputs/yucheon-enviro-logo.png` — 유천엔바이로 브랜딩, 실무 계산식 9종(4개 대분류)으로 교체, 사이드 메뉴 접기/펼치기(☰), PWA, 오프라인 HTML (12개 파일) |
| 4 | `07b7cd9` | 2026-08-03 11:43 | bskyd96-lgtm | Fix Vercel deployment entrypoints | `vercel.json`, `outputs/index.html` — Vercel 빌드 설정, 정적 진입점 추가 |
| 5 | `e08ebff` | 2026-08-03 15:23 | bskyd96-lgtm | Add calculator category home screen | `app/page.js`, `app/globals.css`, `outputs/*.html` — 카테고리 홈 화면 추가 |
| 6 | `4ef5b45` | 2026-08-03 16:23 | bskyd96-lgtm | Scroll to top when opening calculator category | `app/page.js`, `outputs/*.html` — 카테고리 진입 시 맨 위로 스크롤 |
| 7 | `3c1d2bc` | 2026-08-03 16:26 | bskyd96-lgtm | Refine logo display size | `app/globals.css`, `outputs/*.html` — 로고 크기 조정 |
| 8 | `1fa7c3b` | 2026-09-01 11:34 | bskyd96-lgtm | Fix category navigation scroll position | `app/page.js`, `outputs/*.html` — 홈에서 카테고리를 열 때 렌더링 후 스크롤하도록 시점 보정 |
| 9 | `7bdf182` | 2026-09-07 15:10 | bskyd96-lgtm | Close category menu and animate scrolling to top | `app/page.js`, `app/globals.css`, `outputs/*.html` — 메뉴 닫기, 부드러운 상단 스크롤(동작 줄이기 설정 시 즉시 이동) |
| 10 | `26f3cf6` | 2026-09-07 15:30 | bskyd96-lgtm | Unify sticky navigation and remove unused code | `app/page.js`, `app/globals.css`, `outputs/*.html` — 홈·계산기 공용 Sticky 사이드 내비게이션, 스크롤 0.81초→0.5초, 미사용 코드 정리 |
| 11 | `d531139` | 2026-09-07 15:44 | bskyd96-lgtm | Refresh online content and preserve offline fallback | `public/sw.js`, `app/pwa-register.js` — 온라인 갱신, 오프라인 폴백 유지 |
| 12 | `d1b4419` | 2026-10-06 10:52 | bskyd96-lgtm | Document Drive workspace and release verification workflow | `AGENTS.md` — Drive 작업 경로와 릴리스 검증 절차 문서화 |

> `outputs/*.html`은 `outputs/index.html`, `outputs/waterwork-offline.html`, `outputs/yucheon-enviro-calculator-offline.html`을 가리킵니다. 커밋 #5부터 #10까지는 이 세 파일을 매번 함께 갱신했습니다.
