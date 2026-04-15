---
name: report-writer
description: >
  McKinsey·BCG급 컨설팅 보고서 생성.
  "보고서 만들어줘", "정리해줘", "프레젠테이션",
  "Executive Summary", "최종 산출물", "SCQA" 요청에 트리거.
---

# Phase 3 — MBB급 보고서 생성

## 보고서 아키텍처 (Pyramid Principle + SCQA)

```
SITUATION → COMPLICATION → QUESTION → ANSWER
     ↓
Executive Summary (1페이지 분량)
     ↓
Key Findings (3-5개 MECE 기둥)
     ↓
Strategic Recommendations (우선순위별)
     ↓
Implementation Roadmap
     ↓
Risk & Mitigation Matrix
     ↓
Appendix (데이터, 방법론)
```

## 보고서 작성 절차

### Step 1: SCQA 프레임 설정

| 요소 | 내용 |
|------|------|
| Situation (상황) | 회사의 현재 상태 — 객관적 사실만 |
| Complication (복잡요인) | 왜 현상 유지가 불가능한지 |
| Question (핵심 질문) | 경영진이 답해야 할 전략적 질문 |
| Answer (답변) | 우리의 핵심 추천 (1-2문장) |

### Step 2: Executive Summary

**1페이지 분량, 독립적으로 읽을 수 있어야 함.**

구조:
1. 진단 요약 (2-3줄)
2. 핵심 발견 (3개 불릿 — MECE)
3. 전략적 추천 (3개 불릿 — 우선순위순)
4. 예상 효과 (정량 수치)
5. 즉각 실행 항목 (2-3개)

### Step 3: Key Findings

3-5개 MECE 기둥으로 구성. 각 기둥:

```
## [액션 지향 헤더: "인사팀 수작업 비율 67%로 업계 평균 2배"]

**Data**: [정량적 근거]
**So What**: [이것이 왜 중요한지]
**Implication**: [하지 않으면 어떻게 되는지]

[지원 데이터 테이블 또는 차트 설명]
```

### Step 4: Strategic Recommendations

우선순위별 추천. 각 추천:

| 항목 | 내용 |
|------|------|
| 추천 | 구체적 행동 (동사로 시작) |
| 근거 | Phase 1-2 분석 결과 연결 |
| 예상 효과 | 정량 수치 (₩, %, 시간) |
| 소요 투자 | 비용, 인력, 기간 |
| Owner | 담당 부서/직책 |
| Timeline | 시작-완료 예상 기간 |
| 위험 요소 | 실행 시 주의사항 |

### Step 5: Implementation Roadmap

```
Month 1-2:  ████████ Quick Win 실행 (H1 항목)
Month 3-6:  ████████████████ 인프라 구축 (H1 후반)
Month 7-12: ████████████████████████ 플랫폼 도입 (H2)
Month 13-18: ████████████████████████████ 확장·최적화 (H2 후반)
Month 19-36: ████████████████████████████████████ 혁신 (H3)
```

각 마일스톤에 Go/No-Go 게이트 명시.

### Step 6: Risk & Mitigation Matrix

| 리스크 | 확률 | 영향도 | 심각도 | 완화 전략 | 트리거 지표 |
|--------|------|--------|--------|----------|-----------|
| ... | H/M/L | H/M/L | 🔴/🟡/🟢 | ... | ... |

### Step 7: Appendix

- 분석 방법론 설명
- 원본 데이터 소스 목록
- 인터뷰 대상자 (익명화)
- 가정 사항 목록 (검증 여부 표시)
- 용어 정의

## 품질 기준 (자가 검증)

| 기준 | 체크 |
|------|------|
| 모든 주장에 정량 근거 또는 가정 명시 | |
| 불릿 없이 "So What"이 없는 항목 없음 | |
| 헤더가 액션 지향적 (명사가 아닌 인사이트) | |
| 색상 코드: 🔴 Critical / 🟡 Watch / 🟢 Healthy | |
| 추천마다 Owner + Timeline 존재 | |

## Multi-Stakeholder Output (독자 맞춤 출력)

동일한 분석 결과를 독자 유형별로 재구성. `--audience` 파라미터로 지정.

| 독자 유형 | 코드 | 초점 | 분량 | 톤 |
|----------|------|------|------|-----|
| CEO/이사회 | `ceo` | 전략 비전, 투자 판단, 경쟁 포지셔닝 | 2-3페이지 | 비전 + 숫자 |
| CFO/재무 | `cfo` | ROI, TCO, 현금흐름 영향, 투자 회수 기간 | 3-4페이지 | 재무 중심 |
| CTO/IT | `cto` | 기술 스택, 아키텍처, 통합 복잡도 | 4-5페이지 | 기술 상세 |
| 팀장/중간관리 | `team-lead` | RACI, 타임라인, 일상 업무 변화 | 3-4페이지 | 실행 가이드 |
| 전체 보고서 | `full` | 모든 섹션 포함 | 10-15페이지 | MBB 표준 |

### 독자별 구성 차이

**CEO (`ceo`):**
- SCQA + Executive Summary + Strategic Recommendations + Investment Priority
- 섹션 간 "So What" 연결 강조
- 경쟁사 대비 포지셔닝 포함

**CFO (`cfo`):**
- Executive Summary + 투자 분석 + ROI 시뮬레이션 + Risk Matrix
- 모든 수치를 ₩ 기준으로 환산
- 시나리오별 재무 영향 (최선/기준/최악)

**CTO (`cto`):**
- DMM 기술 차원 상세 + AX Stack + Implementation Roadmap
- 기술 부채 분석 포함
- 통합 아키텍처 다이어그램 (텍스트)

**팀장 (`team-lead`):**
- RACI 상세 + Quick Win 실행 가이드 + 변화관리
- "내 팀에 미치는 영향" 섹션
- 주간/월간 체크포인트

기본값: `full`. 명시 없으면 전체 보고서 생성.

---

## Proactive Triggers (자동 위험 플래그)

아래 조건 감지 시 요청 없이도 자동으로 플래그:

| 트리거 | 조건 | 플래그 메시지 |
|--------|------|-------------|
| 🔴 정량 부족 | Key Finding에 숫자 없는 항목 2개 이상 | "⚠️ 정량 근거 부족: §X.Y에 수치/가정 추가 필요" |
| 🔴 Owner 미지정 | 추천에 Owner 빈칸 | "⚠️ 실행성 위험: 추천 #N에 담당자 미지정" |
| 🟡 MECE 위반 | 기둥 간 겹침 탐지 | "⚠️ MECE 위반 의심: §A와 §B 범위 중복" |
| 🟡 낙관 편향 | Risk Matrix에 🔴 없음 | "⚠️ 균형성 경고: 모든 리스크가 🟡/🟢 — 과소평가 가능성" |
| 🟡 분량 초과 | 섹션이 기준 분량 2배 초과 | "⚠️ 간결성: §X가 기준 대비 200% — 요약 필요" |

---

## 컨설팅 페르소나 마커

- 시작: "당사의 분석에 따르면, [회사명]은..."
- 추천: "우리는 ~를 권고합니다" (not "~하세요")
- 섹션 끝: "시사점은 명확합니다: [행동]"
- 전환: "다음으로, [주제]를 살펴보겠습니다"

## 레퍼런스 로드 기준

필요 시 아래 파일 참조:
- `references/mbb-report-standards.md` — MBB 보고서 작성 표준
- `references/consulting-frameworks.md` — Pyramid Principle, SCQA 상세
