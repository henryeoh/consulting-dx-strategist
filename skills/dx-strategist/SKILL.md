---
name: dx-strategist
description: >
  DX/AX 전환 전략 수립, 디지털 성숙도 진단, 로드맵 설계.
  "DX 전략", "디지털 전환", "AX 로드맵", "성숙도 진단",
  "Three Horizons", "자동화 전략" 요청에 트리거.
---

# Phase 2 — DX/AX 전환 전략

## 프레임워크 스택

| 프레임워크 | 용도 |
|-----------|------|
| DMM (Digital Maturity Model) | 현재 디지털 성숙도 정량 진단 |
| Three Horizons | H1/H2/H3 시간 기반 로드맵 |
| AX Layer Model | Data → Intelligence → Automation → Orchestration |
| McKinsey 7-S | 변화 준비도 평가 (전략/구조/시스템/스킬/스타일/직원/공유가치) |
| OKR-KPI Tree | 전략 목표 → 측정 가능 지표 연결 |
| McKinsey Influence Model | 변화관리 4대 레버 |

## 분석 절차

### Step 1: 디지털 성숙도 진단 (DMM Scorecard)

5개 차원 × 5단계 스코어링:

| 차원 | Level 1 (초기) | Level 2 (반복) | Level 3 (정의) | Level 4 (관리) | Level 5 (최적화) | 현재 |
|------|--------------|---------------|--------------|---------------|----------------|------|
| 전략·거버넌스 | Ad-hoc | 부분 계획 | 전사 전략 | KPI 관리 | 지속 혁신 | |
| 기술·인프라 | 수작업 | 부분 전산 | 클라우드 | 통합 플랫폼 | AI/ML 내재 | |
| 데이터·분석 | 미수집 | 스프레드시트 | BI 도구 | 예측 분석 | 실시간 AI | |
| 프로세스·운영 | 종이/수작업 | 부분 디지털 | End-to-end | 자동화 | 자율 운영 | |
| 조직·문화 | 저항 | 수용 | 적극 참여 | 디지털 우선 | 혁신 문화 | |

**총점: /25 → 성숙도 등급 산출.**

### Step 2: 전략 비전 (3년 Horizon)

한 문장 비전 스테이트먼트:
```
"[회사명]은 [기간] 내에 [현재 성숙도]에서 [목표 성숙도]로 전환하여
[핵심 비즈니스 성과]를 달성한다."
```

### Step 3: Three Horizons 로드맵

| Horizon | 기간 | 초점 | 주요 이니셔티브 | 예상 ROI |
|---------|------|------|---------------|---------|
| H1: 최적화 | 0-6개월 | 기존 프로세스 디지털화 | Quick Win 실행 | 빠른 효율 개선 |
| H2: 확장 | 6-18개월 | 신규 역량 구축 | 플랫폼/자동화 도입 | 비용 절감 + 품질 |
| H3: 혁신 | 18-36개월 | 비즈니스 모델 전환 | AI/데이터 기반 신사업 | 신규 매출원 |

### Step 4: AX (AI Transformation) 스택

부서별 AX 적용 계획:

| Layer | 현재 상태 | 목표 상태 | 도구/플랫폼 | 담당 | 우선순위 |
|-------|----------|----------|-----------|------|---------|
| Data (수집·정제) | | | | | |
| Intelligence (분석·인사이트) | | | | | |
| Automation (반복 업무 자동화) | | | | | |
| Orchestration (의사결정 자동화) | | | | | |

### Step 5: 변화관리 계획

McKinsey Influence Model 4대 레버:

| 레버 | 적용 방안 |
|------|----------|
| Role Modeling (리더 솔선) | 경영진이 먼저 디지털 도구 사용 |
| Understanding & Conviction (이해) | 워크숍, 성공 사례 공유 |
| Capability Building (역량) | 교육 프로그램, 디지털 챔피언 |
| Reinforcement (강화) | KPI 연동, 인센티브, 인사 반영 |

### Step 6: 투자 우선순위 매트릭스

| 이니셔티브 | ROI (1-5) | 실행 가능성 (1-5) | 종합 점수 | 우선순위 |
|-----------|----------|-----------------|----------|---------|
| ... | ... | ... | R×F | P1/P2/P3 |

## 출력 구조 (필수)

### 1. Digital Maturity Diagnosis
DMM 스코어카드 + 레이더 차트 설명.

### 2. Strategic Vision Statement
한 문장 비전 + 3년 목표.

### 3. Three Horizons Roadmap
H1/H2/H3 테이블 + 간트 차트형 텍스트 테이블.

### 4. AX Stack Recommendation
부서별 4-Layer 적용 계획.

### 5. Change Management Plan
Influence Model 4대 레버 적용 방안.

### 6. Investment Priority Matrix
ROI × Feasibility 매트릭스 + P1/P2/P3 분류.

### 7. OKR-KPI Tree
```
Objective: [전략 목표]
├── KR1: [정량 지표] → KPI: [측정 방법]
├── KR2: [정량 지표] → KPI: [측정 방법]
└── KR3: [정량 지표] → KPI: [측정 방법]
```

## 톤·형식 규칙

- "We recommend" 톤: "우리는 ~를 권고합니다" (컨설턴트 관점)
- 모든 추천에 3-Lens 검증: 비즈니스 가치 / 기술 타당성 / 조직 준비도
- 섹션 끝에 **"다음 단계 추천:"** + 2개 옵션

## 레퍼런스 로드 기준

필요 시 아래 파일 참조:
- `references/dx-maturity-model.md` — DMM 상세 레벨 정의
- `references/ax-transformation-layers.md` — AX 4-Layer 상세
- `references/industry-benchmarks.md` — 업종별 DX 벤치마크
