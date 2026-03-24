# JobBlueprint

## link : https://chenluc1a.github.io/JobBlueprint/

> 직무별 산출물 · 역량 로드맵 · 복사형 템플릿을 한 화면에서 — 단일 HTML 파일

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen?logo=github)](https://[username].github.io/JobBlueprint)
![Version](https://img.shields.io/badge/version-3.0-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 소개

**JobBlueprint**는 소프트웨어 개발·기획/PM·데이터·디자인·마케팅·인프라 6개 직무의 실무 가이드를 단일 HTML 파일로 제공합니다.

"어떤 문서를 만들어야 하는가", "어떤 역량을 키워야 하는가", "어떤 도구를 써야 하는가"에 대한 답을 직무별로 정리했습니다. 1인 개발자를 위한 기획→개발→운영 전 사이클 로드맵도 포함합니다.

---

## 주요 기능

- **8개 탭** — 6개 직무 + 1인 개발자 + 일정·템플릿
- **산출물 vs 문서 구분** — 결과물 전반(산출물)과 설명·기록용 텍스트(문서)를 명확히 분리
- **필수 / 권장 / 선택 기준 명시** — 뱃지마다 적용 조건을 히어로 섹션에서 설명
- **복사형 템플릿 25+** — 클릭으로 펼치고, 📋 버튼으로 클립보드 복사
- **1인 개발자 로드맵** — 단계별 완료 조건 · 금지 목록 · 수익 모델 포함
- **외부 JS 의존성 없음** — Google Fonts CDN만 사용, 오프라인 배포 가능

---

## 탭 구성

| 탭 | 주요 내용 |
|---|---|
| 💻 소프트웨어 개발 | 산출물 · 핵심 문서 · 직군별 초점(FE/BE/Mobile/Fullstack) · Tech Spec 템플릿 |
| 📋 기획 / PM | PRD · OKR · 이해관계자 맵 · 우선순위 프레임워크(RICE/ICE/MoSCoW) |
| 📊 데이터 | 분석형(EDA/대시보드) / 엔지니어링형(ETL/dbt) / ML형(실험 로그/모델 카드) 3블록 분리 |
| 🎨 UI/UX 디자인 | 리서치 → 와이어프레임 → 시스템 → QA 실무 흐름 · 케이스 스터디 구조 |
| 📣 마케팅 | 퍼포먼스 / 콘텐츠·브랜드 / CRM 3영역 구분 · 캠페인 보고서 템플릿 |
| 🏗️ 인프라 / DevOps | IaC · 관찰가능성(로그/메트릭/트레이스) · 보안 · Post-mortem 템플릿 |
| 🧑‍💻 1인 개발자 | 기획~유지보수 9단계 · 단계별 이동 조건 · 금지 목록 · 추천 스택 |
| 📅 일정 · 템플릿 | 문서 흐름도 · WBS · 스프린트 · 칸반 · 리스크 레지스터 · KPI 리포트 |

---

## 포함된 복사형 템플릿

<details>
<summary>전체 목록 보기 (25+개)</summary>

**개발**
- 요구사항 명세서 (SRS)
- API 엔드포인트 명세 (REST)

**기획 / PM**
- PRD (Product Requirements Document)

**데이터**
- EDA 분석 보고서
- 지표 정의서 (Metrics Spec)

**디자인**
- UX 리서치 보고서

**마케팅**
- 캠페인 결과 보고서

**인프라 / DevOps**
- 장애 사후 보고서 (Post-mortem / Blameless RCA)

**일정 · 공통**
- 회의록 (MoM)
- WBS (작업 분류 체계)
- 스프린트 계획서 (Agile)
- 월간 실행 계획표 (칸반 / 비애자일)
- 리스크 레지스터
- 주간 업무 보고서
- 월간 KPI 리포트
- 배포 체크리스트
- 직무 × 문서 우선순위 매트릭스

</details>

---

## 사용 방법

### GitHub Pages로 배포

```bash
# 1. 레포지토리 클론
git clone https://github.com/[username]/JobBlueprint.git

# 2. index.html 확인
ls index.html

# 3. GitHub → Settings → Pages → Branch: main / root 선택
# 4. https://[username].github.io/JobBlueprint 접근
```

### 로컬에서 열기

별도 서버 없이 브라우저에서 `index.html`을 직접 열어도 동작합니다.

```bash
open index.html         # macOS
start index.html        # Windows
xdg-open index.html     # Linux
```

---

## 파일 구조

```
JobBlueprint/
├── index.html    # 전체 가이드 (단일 파일)
└── README.md
```

외부 의존성 없이 `index.html` 하나로 동작합니다.

---

## 뱃지 기준

| 뱃지 | 의미 |
|---|---|
| 🔴 **필수** | 대부분의 실무 환경에서 기본으로 요구됨 |
| 🟡 **권장** | 팀 규모·운영 복잡도·프로젝트 단계에 따라 필요 |
| ⚪ **선택** | 특정 산업·조직·규모에서 유용 |

---

## 주요 설계 원칙

- **산출물 ≠ 문서** — 결과물 전반(코드, 프로토타입, 대시보드)과 설명·기록용 텍스트를 구분합니다
- **TDD = Tech Spec** — Test-Driven Development와 혼동을 방지하기 위해 기술 설계 문서는 Tech Spec으로 표기합니다
- **기준은 제시하되 강박은 없게** — "커버리지 80% 이상"이 아닌 "70~80% 권장, 팀 상황에 맞게 조정"처럼 맥락을 함께 씁니다
- **약어 첫 등장 시 풀이** — EDA, SRS, IaC, WCAG 등 약어는 첫 사용 시 한국어 설명을 병기합니다

---

## 기여

오류 수정, 내용 보강, 새 템플릿 추가 등 PR을 환영합니다.

1. 이 레포를 Fork 합니다
2. 브랜치를 생성합니다 (`git checkout -b feature/add-template`)
3. 변경 후 커밋합니다 (`git commit -m "feat: add [템플릿명] template"`)
4. PR을 올립니다

---

## 라이선스

MIT License — 자유롭게 사용, 수정, 배포할 수 있습니다.
