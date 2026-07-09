# NX Live — v5 (NXlive_0709_V5)

넥슨 게임 라이브 스트리밍 서비스 **UX 시제품**(가상 데이터 · 로그인 없음).
D2A 보일러플레이트 × 자체 UX 검증 스킬 개선판 v2.0 적용 사례 — **NX Basic 1.0v 디자인 시스템** 기반 React 시제품.

## 🔗 라이브 데모 (GitHub Pages)

| 페이지 | 링크 |
|---|---|
| **라이브 홈 (React 앱)** | https://sooyachoco.github.io/NXlive_0709_V5/ |
| **디자인 시안 (A / N 비교)** | https://sooyachoco.github.io/NXlive_0709_V5/samples.html |

> 홈에서 라이브 카드·히어로의 "시청"을 누르면 **메인 기능인 라이브 시청 플레이어(오버레이)** 가 열립니다.
> (영상은 placeholder, 채팅은 Mock 실시간 스트림)

## 구성

- **홈 1개 화면** + **라이브 시청 플레이어 오버레이**(메인 기능)
- 기능 F-01~F-10: Hero · 라이브 카드 · Tab/Category 필터 · 플레이어 · 크리에이터 · 편성표 · 알림 토글 · 다시보기 · 검색
- 디자인: **NX Basic 1.0v Light** 토큰·컴포넌트 (Button · Card · Tag · Tab · Table · Search)
- 스택: Vite + React + TypeScript + Zustand + Mock 데이터 계층

## 산출물 문서 (`deliverables/`)

| 파일 | 내용 |
|---|---|
| `design-direction.md` | 디자인 방향 확정 (N안 · NX Basic 1.0v) |
| `spec.md` | 기능 명세 (F-01~F-10, 외부연동 0) |
| `ut/UT_PLAN.md` ~ `REDESIGN_PROPOSAL.md` | AI 사용성 테스트 5종 (S4=0 게이트 통과) |

## 로컬 실행

```bash
cd frontend        # (원본 프로젝트 기준)
npm install
npm run dev        # http://localhost:5173/
npm run build      # docs/ 로 배포되는 프로덕션 번들
```

---
*가상 데이터 기반 UX 시제품 · 실제 인증/서버/스트림 미연동*
