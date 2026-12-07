# ⚽ 축구 전술 명장 (Football Manager Tactics)

> 현대 축구의 흐름을 바꾼 전술가 6인의 전술 철학, 커리어, 포메이션을 FM(Football Manager) 스타일의 지표와 순수 CSS 전술판으로 비교·분석하는 웹 아카이브 프로젝트입니다.

## 배포 주소
* **GitHub Pages:** https://seongmin7654.github.io/oss-09-footballmanager-tactics/
* **정식 릴리스 (v1.0):** https://github.com/seongmin7654/oss-09-footballmanager-tactics/releases/tag/v1.0
* PC 및 모바일 반응형 화면을 모두 지원합니다.

---

## 팀원과 역할

| 이름 | GitHub ID | 역할 | 담당 업무 및 페이지 |
|---|---|---|---|
| 주성민 | `@seongmin7654` | 팀장 | 저장소 초기 구조·기본 메뉴 및 CSS 세팅, PR 리뷰·병합, README 초안 작성 및 발표 자료 업로드, **펩 과르디올라(`guardiola.html`) · 위르겐 클롭(`klopp.html`)** 페이지 및 이미지 작업, 클릭형 UI 작업, 'v1.0' 릴리스 및 Github Pages 배포 관리 |
| 김현우 | `@khw-alt` | 아이디어 & 코드 작성 | 홈 화면(`index.html`) FM 전술 카드 UI 개편, 공용·반응형 CSS(`style.css`) 및 모바일 네비게이션 수정, **요한 크루이프(`cruyff.html` + 심화 2종) · 조세 무리뉴(`mourinho.html` + 심화 2종)** 페이지 제작, MIT 라이선스 추가 |
| 손예현 | `@sonyh0115` | 아이디어 & 코드 작성 | 전술 자료 조사, **디에고 시메오네(`simeone.html`) · 루이스 엔리케(`enrique.html`)** 페이지 제작 및 프로필 이미지 정리 |

---

## 페이지 구성/ 사용 기술

### 페이지 구성
* **메인 페이지 (`index.html`):** 명장 6인의 전술 스타일을 FM 전술 카드 그리드로 비교 (포메이션 배지, 핵심 태그, 점유율·압박·수비 조직·역습 능력치 바)
* **감독별 상세 페이지 (`pages/*.html`):** 공통 `header`·`nav`·`footer` 구조, 기본 프로필, 주요 지도 커리어 및 우승 기록 표(`table`), 대표 전술 분석
  * `cruyff.html` (요한 크루이프), `mourinho.html` (조세 무리뉴), `simeone.html` (디에고 시메오네), `enrique.html` (루이스 엔리케), `guardiola.html` (펩 과르디올라), `klopp.html` (위르겐 클롭)
* **심화 분석 서브페이지 (`pages/`):**
  * `cruyff-tactics.html` / `cruyff-dreamteam.html`: 3-4-3 다이아몬드 순수 CSS 전술판, 1992 바르셀로나 드림팀과 전술 계보
  * `mourinho-tactics.html` / `mourinho-legacy.html`: 4-2-3-1 고속 역습 순수 CSS 전술판, 트레블 위업과 실리 축구의 계보
  * 'guardiola.html' / 'klopp.html': '<details>''<summary>' 기반 **클릭형 아코디언 UI** (커리어 전술 상세 펼치기/접기) 구현

### 사용 기술
* **Frontend:** HTML5 (시맨틱 태그, `table`, `details`), CSS3 (Flexbox, CSS Grid, Media Queries 반응형 레이아웃, 순수 CSS 전술판)
* **Collaboration & Deploy:** Git, GitHub (Issues, Pull Requests, Projects, Milestones), GitHub Pages

---

## 협업 방식
* **GitHub Flow 브랜치 전략:** `main` 브랜치 직접 수정을 최소화하고, 기능·수정 단위별로 `feat/home-page`, `feat/guardiola-klopp`, `feat/cruyff-deepdive`, `feat/mourinho-subpages`, `style/common-css`, `fix/mobile-nav-sticky` 등 목적별 브랜치를 생성해 작업 후 Pull Request(PR)로 병합했습니다.
* **커밋 컨벤션:** `feat:`, `style:`, `fix:`, `chore:`, `docs:` 접두사를 사용해 커밋 이력을 한눈에 파악할 수 있도록 관리했습니다.
* **이슈 및 코드 리뷰:** 작업 전 Issue를 등록하고, PR 단계에서 팀원 간 리뷰와 확인을 거쳐 `main`에 병합하며, Milestone·Label·GitHub Projects 보드로 진행 현황을 공유했습니다.

---

## 출처 / AI 사용 내역

### 참고 자료
* 각 감독 페이지 하단 `footer`에 Wikimedia Commons 등 개별 이미지 출처 및 라이선스(CC0 / Public Domain / CC BY-SA 등)를 명시했습니다.
* 감독별 커리어, 우승 기록 및 전술 특징은 각 구단 공식 아카이브와 공개 축구 통계 자료를 참고했습니다.

### AI 사용 내역
* **활용 도구:** Gemini
* **활용 내용:**
  * 홈 화면 FM 전술 카드 그리드 및 순수 CSS 축구 전술판 레이아웃 설계 보조
  * 모바일 환경에서 상단 네비게이션 바(`sticky`)가 본문을 가리는 반응형 버그 원인 분석 및 수정
  * 크루이프·무리뉴 심화 분석 서브페이지 HTML 초안 작성 및 태그 중복·구조 검수
  * GitHub 브랜치·PR 관리 및 `README.md` 7개 필수 항목 문서화 정리
  * 과르디올라·클롭 페이지 클릭형 아코디언 UI 구현, 이미지 경로·확장자('.avif) 오류 해결
  * GitHub Pages 배포 트러블슈팅 및 `v1.0` 릴리스 생성·연동
* **검수 및 반영:** AI가 제안한 모든 코드는 팀원이 직접 VS코드에서 접속 테스트를 거쳐 프로젝트 규격에 맞게 수정·검증한 뒤 반영했습니다.

---

## 라이선스
본 프로젝트는 [MIT License](./LICENSE)에 따라 배포됩니다.
