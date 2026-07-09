# Design Direction — 0708_NXlive_test

> **최종 확정: N안 (NX Basic 1.0v Standard)**
> Stage 1 산출물. UI 프로토타입은 create-spec Step 2.7에서 이 문서 기반으로 생성한다.

## 프로젝트 시각 DNA

| 항목 | 값 |
|---|---|
| 서비스 도메인 | 넥슨 라이브 이벤트/미디어 (Live Stage) |
| 핵심 인상 키워드 | 활발/살아있음, 역동성, 세련됨, 혁신 |
| 대상 사용자 | 외부 유저 (넥슨 회원 / 게임 유저) |
| 금지 키워드 | 관공서 느낌, 사무적 톤, 정적/느린 느낌 |
| GNB 사용 여부 | ❌ 미사용 |
| 디자인 시스템 | **NX Basic 1.0v (DESIGN_SYSTEM=nxbasic)** |

## 사용자 결정 흐름 (Stage 1)

1. **A/B/C/N** 4가지 방향 제시 → A안 선택 후 NX Basic Light 요청
2. **N안 (NX Basic 스탠다드)** 도 병렬로 요청받음
3. N안 반복 개선:
   - 히어로 카드 추가 (Card 확장, 좌 이미지 + 우 body/CTA)
   - Tab 컴포넌트를 **정석 언더라인 스타일**로 수정
   - 사이드 스튜디오 영역 제거 → **라이브 5열 카드**로 확장
   - **출연 크리에이터 5명 심플 프로필 카드** 추가
4. **최종 확정: N안** — 정석 NX Basic 컴포넌트를 그대로 사용하는 서비스 페이지

## 사용된 NX Basic 컴포넌트 (Phase 1 매핑 대상)

| 컴포넌트 | 사용처 | Props 조합 |
|---|---|---|
| **Button** | Hero CTA, 필터, 채널 구독, 알림, 편성표 시청/알림 | `variant: filled/outlined`, `semanticColor: primary/secondary`, `size: m/s` |
| **Card** | Hero, 라이브 카드 5개, 다시보기 카드 4개 | `variant: outlined` + `image + body { title, description, footer }` |
| **Tab** | 전체 채널 / 라이브 / 곧 시작 / 다시보기 | **`tabType: 'underline'` (기본값)**, `size: 'm'` |
| **Tag** | LIVE 상태, 4K HDR, 스튜디오, Category 칩, ON AIR / SOON | `variant: filled/outlined`, `semanticColor: primary/positive/secondary`, `size: m` |
| **Table** | 오늘의 편성표 (6행) | `headData` + `bodyData`, 상태 셀에 Tag, 액션 셀에 Button |
| **Search** | 상단 채널·프로그램 검색 | placeholder + icon prefix |
| **Icon** | 사이드바 채널 아이콘, 브랜드 로고, CTA 아이콘 | inline SVG (24×24) — Phase 1에서 nxbasic Icon으로 교체 |

## 페이지 흐름 (N안 최종)

1. **Top strip** (fixed, 56px) — 브랜드 로고 + 브랜드명 + NX Basic tag + Tab-style top nav + Search + primary "알림 받기" Button
2. **Hero Card** — 좌측 그래디언트 미디어 + LIVE/4K HDR/HALL Tag + Play FAB + 우측 body(kicker/h1/description/meta-list/actions)
3. **Filter heading** — h1 "지금 방송 중인 프로그램" + 서브텍스트 + outlined-primary "채널 구독" small button
4. **Tab row (underline)** — 전체 채널(12) / 라이브(3) / 곧 시작(5) / 다시보기(28) — mono count 표기
5. **Filter row** — "Category" 라벨 + 6개 Tag chips (선택된 것은 filled primary + pulse dot)
6. **라이브 5개 카드** — 전체 폭 5열 그리드 (aspect 16/9 이미지 + LIVE tag + viewers-badge + body)
7. **출연 크리에이터 5명** — 심플 프로필 카드 (아바타 80px + 이름 + 역할)
8. **오늘의 편성표 Table** — 6행 (시간 / 상태 Tag / 프로그램 / 진행 / 채널 / 액션 Button)
9. **다시보기 4개 카드** — rewatch-grid, duration badge

## 확정된 디자인 토큰 (NX Basic 1.0v Light)

### 컬러

**Primary (pc)** — 넥슨 시그니처 블루
| 토큰 | 값 | 용도 |
|---|---|---|
| `--color-pc-100` | `#ecf1f9` | surface tint, 액티브 배경 |
| `--color-pc-200 ~ 500` | 그래디언트 팔레트 | 카드 이미지 배경 그래디언트 |
| `--color-pc-800` | `#0a74ff` | **primary CTA, LIVE 배지, 액티브 탭, 링크** |
| `--color-pc-900` | `#0056c7` | primary hover |
| `--color-pc-1000` | `#1e4b85` | primary pressed |

**Base (bc)** — 그레이스케일 텍스트
| 토큰 | 값 | 용도 |
|---|---|---|
| `--color-bc-200` | `#d2d6e0` | **기본 카드 border (semantic-border)** |
| `--color-bc-700` | `#747a86` | 서브 텍스트 (semantic-text-sub) |
| `--color-bc-900` | `#3d4148` | 기본 본문 텍스트 |
| `--color-bc-1000` | `#17191c` | **헤드라인 텍스트 (semantic-text-strong)** |

**Semantic aliases** — `--semantic-primary`, `--semantic-border`, `--semantic-text-strong`, `--semantic-text-sub` 등

**Surface**
| 토큰 | 값 | 용도 |
|---|---|---|
| `--surface-page/-raised` | `#ffffff` | 카드/헤더 배경 |
| `--surface-sunken` | `#f5f7fb` | 페이지 배경, 슬롯 배경 |
| `--surface-tint` | `#ecf1f9` | 액티브·hover 상태 |

**Semantic status colors** (Tag용)
- positive (`온라인`): `#e5f6ea` / `#1e7a3f`
- negative: `#fce7ea` / `#b3272f`

### 타이포그래피 (NX Basic 13단계 type scale)

- **기본 폰트**: `Noto Sans KR` + fallback (`--font-family-base`)
- **모노 폰트**: `ui-monospace, SFMono-Regular, Menlo, ...` — 시간·수치·메타·태그
- **type scale**: `.type-default-11 ~ 54` (11 · 12 · 14 · 16 · 18 · 20 · 24 · 28 · 32 · 36 · 42 · 48 · 54)
- **weight**: 300 / 400 / 500 / 700 / 900

### 레이아웃

- 최대 콘텐츠 폭: **1440px** (좌우 40px 패딩)
- 상단 preview-strip (개발용) 44px + top-strip (fixed) 56px = **100px offset**
- 카드 그리드: 라이브 5열 (gap 16px), 크리에이터 5열, 다시보기 4열
- Card radius: 12px (hero 16px), Button radius: 8px, Tag radius: 4px

### 인터랙션

- **transition**: 0.15s ease (컴포넌트 상태 전환)
- **hover elevation**: `translateY(-3px)` + `0 8px 20px rgba(23,25,28,0.05)` shadow
- **pulse animation**: `nxb-pulse` 1.6s ease-in-out (LIVE dot)
- **prefers-reduced-motion**: 애니메이션 0.001ms로 축소

## AI 클리셰 회피 확인 ✅

- [x] Tailwind Indigo/Violet 계열 미사용 (NX Basic pc-* 만 사용)
- [x] Purple→Blue 그래디언트 미사용
- [x] Poppins / Inter 미사용 (Noto Sans KR)
- [x] 이모지 아이콘 미사용 (모든 아이콘 inline SVG)
- [x] Lorem ipsum 미사용 (실제 넥슨 라이브 이벤트 컨텍스트 데이터)
- [x] Glassmorphism 카드 통일 남용 없음
- [x] 화면 상단 중앙 히어로 형태 없음 (좌우 분할 hero card)
- [x] 3열 grid-cols 단순 반복 지양 (라이브 5열, 크리에이터 5열, 편성표 Table, 다시보기 4열, hero 2컬럼 등)

## 참조 문서

- `refs/design-systems/nxbasic-1.0v.md` — NX Basic 1.0v 개요·MCP·컴포넌트·토큰
- Storybook: https://sooyachoco.github.io/NXbasic1.0v/?path=/docs/introduction--docs
- 컴포넌트 Repo: https://github.com/sooyachoco/NXbasic1.0v
- MCP 도구: `mcp__nxbasic-mcp__list_components`, `search_design_tokens`, `get_component_docs`
- 조회 결과: `pc-*` 10단계, `bc-*` 10단계, semantic aliases 8개, type-default 13단계, font-family-base/mono

## Phase 1 이후 실장(實裝) 지침

```tsx
import { Button, Card, Tag, Tab, Table, Search } from 'nxbasic';
import 'nxbasic/styles.css';

// 히어로
<Card variant="outlined" image={{src, alt}} body={{title, description, footer}} onClick={...} />

// Tab
<Tab tabType="underline" size="m" items={[...]} defaultValue="all" />

// Table
<Table headData={[...]} bodyData={[...]} align="start" />

// Tag
<Tag variant="filled" semanticColor="primary" size="m"><Dot /> LIVE</Tag>

// Button
<Button variant="filled" semanticColor="primary" size="m">시청</Button>
```
