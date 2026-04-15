---
name: job-analyst
description: >
  업무프로세스 분석, 직무 매핑, 조직 구조 진단.
  "업무 분석해줘", "직무 분석", "프로세스 맵", "SIPOC",
  "RACI", "병목 진단", "FTE 분석" 요청에 트리거.
---

# Phase 1 — 업무프로세스·직무분석

## 프레임워크 스택

| 프레임워크 | 용도 |
|-----------|------|
| SIPOC | 프로세스 전체 흐름 (Supplier → Input → Process → Output → Customer) |
| RACI | 역할-책임 매트릭스 (Responsible / Accountable / Consulted / Informed) |
| Job Architecture | 직무 체계 (Job Family > Role > Level) |
| VA/NVA Analysis | 부가가치 vs 비부가가치 활동 분류 (Lean) |
| Effort-Impact Matrix | Quick Win 식별 (2×2 매트릭스) |

## 분석 절차

### Step 1: 부서·기능 매핑
대상 회사의 조직도를 기반으로 핵심 부서와 기능을 나열.
정보 부족 시 업종 표준 조직 구조를 기본값으로 제시 후 확인 요청.

### Step 2: 핵심 프로세스 식별
각 부서별 핵심 프로세스 3-5개 도출.
프로세스 선정 기준: FTE 투입량 × 비즈니스 임팩트.

### Step 3: SIPOC 분석
각 핵심 프로세스에 대해 SIPOC 테이블 작성:

| Supplier | Input | Process (주요 단계) | Output | Customer |
|----------|-------|-------------------|--------|----------|
| ... | ... | 1. ... 2. ... 3. ... | ... | ... |

### Step 4: RACI 매트릭스
프로세스별 관련 역할의 R/A/C/I 배분:

| 활동 | 역할A | 역할B | 역할C | 역할D |
|------|-------|-------|-------|-------|
| ... | R | A | C | I |

**R이 2개 이상인 행 → 책임 불명확 플래그.**
**A가 없는 행 → 거버넌스 부재 플래그.**

### Step 5: 병목 히트맵
모든 프로세스를 빈도(Frequency) × 영향도(Impact)로 랭킹:

| 프로세스 | 빈도 (1-5) | 영향도 (1-5) | 병목 점수 | 유형 |
|---------|-----------|-------------|----------|------|
| ... | ... | ... | F×I | 수작업/대기/중복/승인지연 |

### Step 6: Quick Win 식별
Effort-Impact 2×2 매트릭스:

```
           High Impact
              │
   Quick Win  │  Strategic
   (DO NOW)   │  (PLAN)
──────────────┼──────────────
   Fill-in    │  Deprioritize
   (IF TIME)  │  (SKIP)
              │
           Low Impact
   Low Effort ←──→ High Effort
```

## 출력 구조 (필수)

### 1. Executive Summary
3개 MECE 불릿. 각 불릿: 데이터 → So What → Implication.

### 2. As-Is Process Map
SIPOC 테이블 (핵심 프로세스 전체).

### 3. Role-Responsibility Matrix
RACI 테이블 + 이상 플래그.

### 4. Bottleneck Heatmap
빈도×영향도 랭킹 테이블 (상위 10개).

### 5. Quick Win Opportunities
Effort-Impact 2×2 분류 + Quick Win 상위 5개 상세.

### 6. FTE 영향 분석
```
현재 수작업 FTE 시간: XX시간/월
자동화 가능 FTE 시간: XX시간/월 (XX%)
예상 절감 효과: ₩XX만/월
```

## 톤·형식 규칙

- BCG "So What?" 구조: 모든 섹션 헤더에 인사이트 포함
- 숫자가 형용사보다 먼저: "FTE의 47%가..." (O) / "상당 부분이..." (X)
- 각 인사이트 = Data → So What → Implication (DSI 3단 구조)
- 섹션 끝에 **"다음 단계 추천:"** + 2개 옵션

## Proactive Triggers (자동 위험 플래그)

| 트리거 | 조건 | 플래그 메시지 |
|--------|------|-------------|
| 🔴 RACI 이상 | R 3명 이상 또는 A 부재 | "⚠️ 거버넌스 위험: [활동명]에 책임 불명확" |
| 🔴 수작업 임계 | 부서 수작업 비율 > 업종 비효율 임계점 | "⚠️ 자동화 시급: [부서]가 업종 임계점 초과" |
| 🟡 데이터 가정 | FTE 시간을 추정으로 산출 | "⚠️ 추정치 사용: [항목] — 실제 측정 권고" |
| 🟡 SIPOC 누락 | 핵심 프로세스 5개 미만 분석 | "⚠️ 범위 부족: 추가 프로세스 분석 권장" |

---

## Confidence Tagging (신뢰도 표기)

모든 Finding에 신뢰도 태그 부착:

| 태그 | 의미 | 표기 |
|------|------|------|
| `[V]` Verified | 실제 데이터/문서로 검증됨 | 🟢 검증됨 |
| `[M]` Medium | 인터뷰/간접 정보 기반 | 🟡 중간 |
| `[A]` Assumed | 업종 벤치마크/가정 기반 | 🟠 가정 |

예시: "인사팀 월 157시간 수작업 `[V]`" vs "재무팀 약 80시간 추정 `[A]`"

---

## 레퍼런스 로드 기준

필요 시 아래 파일 참조:
- `references/consulting-frameworks.md` — SIPOC, RACI 상세 가이드
- `references/industry-benchmarks.md` — 업종별 프로세스 벤치마크
