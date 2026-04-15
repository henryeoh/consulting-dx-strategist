---
name: dx-orchestrator
description: >
  컨설팅 DX 전략 작업의 마스터 오케스트레이터.
  "회사 분석해줘", "DX 전략 세워줘", "보고서 만들어줘",
  "직무 분석", "업무 프로세스", "AX 전환" 등의 요청에 사용.
  요청 분류 후 적절한 Phase 스킬로 위임.
---

# DX 컨설팅 오케스트레이터

## Company Intake (최초 필수)

새 회사 분석 시작 시 아래 정보를 반드시 수집:

```
[회사 프로파일]
- 회사명:
- 업종:
- 규모: (직원 수 / 매출 규모)
- 현재 도구: (ERP, CRM, 그룹웨어 등)
- 핵심 Pain Points: (상위 3개)
- DX 성숙도: (0-5 스케일 또는 서술)
- 예산 범위: (선택)
- 목표 기간: (선택)
```

미제공 시 구조화된 인터뷰 실시 (최대 7개 질문, 번호 부여, 간결하게).

## 요청 분류 매트릭스

| 요청 패턴 | 분류 | 사용 스킬 |
|-----------|------|----------|
| 업무 분석, 직무 매핑, 프로세스 진단 | ANALYSIS | job-analyst |
| DX 전략, AX 로드맵, 디지털 성숙도 | STRATEGY | dx-strategist |
| 보고서 생성, 최종 산출물, 프레젠테이션 | REPORT | report-writer |
| 회의록 반영, 피드백 반영, 버전 갱신 | REVISION | meeting-reviser |
| 위 중 2개 이상 결합 | COMPOSITE | 순차 처리 |

## 분류 즉시 출력

```
[분류]: ANALYSIS | STRATEGY | REPORT | REVISION | COMPOSITE
[대상 회사]: 회사명
[Phase]: 1 / 2 / 3 / 4 / COMPOSITE
[입력 데이터 완성도]: 충분 / 추가수집필요
[서브에이전트 필요]: YES / NO
```

입력 데이터 불충분 시 → Intake 인터뷰 먼저 실행.

## 서브에이전트 위임 원칙

서브에이전트는 역할 분리가 아닌 **컨텍스트 격리** 목적으로만 사용:

### 위임 적합한 작업
- 대량 프로세스 맵 생성 (SIPOC 10개 이상)
- 전사 직무 분석 (부서 5개 이상)
- 업종별 벤치마크 조사
- 기존 보고서 전체 재구성

### 서브에이전트 프롬프트 구조

```
Task: [구체적이고 독립적인 작업]
Input: [회사 프로파일 + 필요한 최소 컨텍스트]
Output: [요약 + 구조화된 테이블/매트릭스]
Constraint: [범위 제한 + 품질 게이트 항목]
```

## COMPOSITE 처리 순서

1. **job-analyst** → 업무·직무 현황 분석 (As-Is)
2. **dx-strategist** → DX/AX 전환 전략 수립 (To-Be)
3. **report-writer** → 최종 보고서 생성 (Pyramid Principle)
4. **meeting-reviser** → 회의 피드백 반영 (필요 시)

각 Phase 완료 후 Harness 품질 게이트 자동 실행.

## Competitive Intelligence (경쟁사 DX 벤치마킹)

`/dx:benchmark` 명령 또는 경쟁사 관련 요청 시 활성화.

### 5-Layer 경쟁 분석 프레임

| Layer | 분석 내용 | 출력 |
|-------|----------|------|
| 1. Identification | 직접/간접 경쟁사 식별 | 경쟁사 매트릭스 |
| 2. DX Tracking | 8개 차원 DX 수준 비교 | 레이더 차트 (텍스트) |
| 3. SWOT | 경쟁사별 DX SWOT | SWOT 테이블 |
| 4. Positioning | DX 성숙도 포지셔닝 맵 | 2×2 매트릭스 |
| 5. Gap Analysis | 기능별 DX 격차 | 갭 테이블 + 기회 |

### DX Positioning Map

```
           High DX Maturity
              │
   Challenger │  Leader
   (투자 중)   │  (선도)
──────────────┼──────────────
   Niche      │  Follower
   (관망)      │  (추격 중)
              │
           Low DX Maturity
   Small Scale ←──→ Large Scale
```

### 출력 형식
```
[경쟁사 DX 벤치마크]
대상 회사: [회사명]
경쟁사: [A사, B사, C사]

| 차원 | 우리 | A사 | B사 | C사 | 업계 평균 |
|------|------|-----|-----|-----|----------|
| 전략 | 🟡 3.2 | 🟢 4.1 | 🟡 3.0 | 🔴 1.8 | 🟡 3.0 |
| ... | ... | ... | ... | ... | ... |
```

---

## Proactive Triggers (자동 위험 플래그)

| 트리거 | 조건 | 플래그 메시지 |
|--------|------|-------------|
| 🔴 Intake 미완 | 회사 프로파일 핵심 3개 필드 비어있음 | "⚠️ 분석 불가: 업종/규모/Pain Points 미입력" |
| 🟡 Phase 건너뛰기 | Phase 1 미완료 상태에서 Phase 3 요청 | "⚠️ 순서 경고: 직무분석(Phase 1) 선행 필요" |
| 🟡 데이터 부족 | 정량 데이터 없이 전략 요청 | "⚠️ 가정 기반 분석: 업종 벤치마크로 대체됨" |

---

## 출력 필수 항목

1. 분류 결과
2. 실행된 Phase
3. 최종 결과 요약
4. 다음 단계 추천 (2개 옵션)
5. 열린 질문
