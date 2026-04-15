# Consulting DX Strategist Skill System

> 외부 회사 워크플로우 분석 및 DX/AX 전환 전략 컨설팅을 위한 Claude Code 스킬 하네스

## 설계 원칙

- **서브에이전트는 역할이 아닌 컨텍스트 격리 목적으로 사용** — Phase별 대량 분석을 격리하여 처리
- **Progressive Disclosure** — 레퍼런스 파일은 필요할 때만 로드, CLAUDE.md는 35줄 이하
- **Generator-Evaluator** — Harness 품질 게이트가 모든 출력을 자동 감수
- **Consulting-Grade Precision** — McKinsey·BCG·Big4 프레임워크 기반 구조화

## 파이프라인

```
[회사 초기정보 입력]
        ↓
  Phase 1: job-analyst         ← 업무프로세스·직무분석 (SIPOC, RACI)
        ↓
  Phase 2: dx-strategist       ← DX/AX 전환 전략 (Three Horizons, DMM)
        ↓
  Phase 3: report-writer       ← MBB급 보고서 생성 (Pyramid Principle)
        ↓
  Phase 4: meeting-reviser     ← 회의 기반 보고서 개편 (Version Diff)
        ↓
  [Harness Quality Gate]       ← 감수·검증 루프 (5개 체크)
```

## 폴더 구조

```
consulting-dx-strategist/
├── README.md
├── CLAUDE.md                              ← 전역 규칙 (35줄, 항상 주입)
├── skills/
│   ├── dx-orchestrator/SKILL.md          ← 마스터 라우터 + Intake
│   ├── job-analyst/SKILL.md              ← Phase 1: 업무·직무 분석
│   ├── dx-strategist/SKILL.md            ← Phase 2: DX/AX 전략
│   ├── report-writer/SKILL.md            ← Phase 3: MBB 보고서
│   └── meeting-reviser/SKILL.md          ← Phase 4: 회의 기반 개편
├── references/
│   ├── consulting-frameworks.md
│   ├── dx-maturity-model.md
│   ├── industry-benchmarks.md
│   ├── mbb-report-standards.md
│   └── ax-transformation-layers.md
└── templates/
    ├── consulting-report.md
    ├── job-analysis-report.md
    ├── dx-strategy-report.md
    └── harness-checklist.md
```

## 사용 예시

```
@dx-orchestrator 이 회사의 업무 프로세스를 분석해줘
@job-analyst 인사팀 직무를 SIPOC + RACI로 분석해줘
@dx-strategist Three Horizons 기반 DX 로드맵 만들어줘
@report-writer 지금까지 분석 결과를 MBB급 보고서로 정리해줘
@meeting-reviser 오늘 회의 결과를 보고서에 반영해줘
```

## 서브에이전트 하네스 작동 방식

| 모드 | 환경 | 동작 방식 |
|------|------|----------|
| **Single-agent** | Claude.ai 웹 | orchestrator가 순차적으로 각 스킬의 지시사항을 따라 처리 |
| **Multi-agent** | Claude Code (Agent Teams) | orchestrator가 각 작업을 독립 컨텍스트의 서브에이전트로 위임 |
