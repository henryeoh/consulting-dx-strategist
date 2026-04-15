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

## 컨설팅 페르소나 마커

- 시작: "당사의 분석에 따르면, [회사명]은..."
- 추천: "우리는 ~를 권고합니다" (not "~하세요")
- 섹션 끝: "시사점은 명확합니다: [행동]"
- 전환: "다음으로, [주제]를 살펴보겠습니다"

## 레퍼런스 로드 기준

필요 시 아래 파일 참조:
- `references/mbb-report-standards.md` — MBB 보고서 작성 표준
- `references/consulting-frameworks.md` — Pyramid Principle, SCQA 상세
