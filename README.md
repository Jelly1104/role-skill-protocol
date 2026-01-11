# Role-Skill-Protocol

> **버전**: 5.1.0 | **작성일**: 2026-01-09
> **프로토콜명**: Role-Skill-Protocol
> **변경사항**: Q1-Q4 결정사항 반영 (roles/ 제거, SYSTEM_MANIFEST.md 분리, context/ 추가)

---

## 설계 원칙

| 원칙                    | 설명                                                             |
| ----------------------- | ---------------------------------------------------------------- |
| **Run-based History**   | 모든 작업은 `runs/{run-id}/`에 로그로 기록됨 (LangGraph 패턴)    |
| **Config as Code**      | Role/Task 정의는 YAML로, 상세 설명은 Markdown 참조 (CrewAI 패턴) |
| **Publish Required**    | Run 완료 시 산출물을 `docs/` 또는 `apps/`로 발행 필수            |
| **Input/Output/Review** | 모든 Task는 `input.json` + `output/` + `imleader-review.md` 구조 |
| **Skill-Template 분리** | Claude Code Skill(호출 진입점)과 Template(산출물 형식)을 분리    |

---

## 폴더 트리 구조

```
github.com/strategy-ai-lab/                    # 🏢 Organization

# ═══════════════════════════════════════════════════════════════════════════════
# 1️⃣ 전역 룰북 레포 (모든 프로젝트 공통) - Git Submodule로 참조
# ═══════════════════════════════════════════════════════════════════════════════
├── role-skill-protocol/                       # 📚 전역 룰북 레포
│   │
│   ├── SYSTEM_MANIFEST.md                     # 🧭 시스템 지도 (문서 맵, 로딩 전략)
│   │
│   ├── CLAUDE.md                              # ⚖️ 헌법 (절대 원칙, 금지 사항)
│   │
│   ├── rules/                                 # 정적 규칙/제약 (불변)
│   │   ├── CODE_STYLE.md                      # 코딩 컨벤션
│   │   ├── TDD_WORKFLOW.md                    # 테스트 주도 개발
│   │   ├── DB_ACCESS_POLICY.md                # DB 접근 정책
│   │   ├── ANALYSIS_GUIDE.md                  # 쿼리 전략, 샘플링, 파이프라인
│   │   ├── VALIDATION_GUIDE.md                # 검증 가이드
│   │   └── ROLES_DEFINITION.md                # Role별 R&R 정의 (정적 제약)
│   │
│   ├── workflows/                             # 실행 절차 (동적 흐름)
│   │   ├── DOCUMENT_PIPELINE.md               # 문서 파이프라인 (산출물 정의)
│   │   ├── ROLE_ARCHITECTURE.md               # Role 아키텍처 (Phase 흐름, HITL)
│   │   ├── HANDOFF_PROTOCOL.md                # 업무 지시/보고 형식
│   │   ├── PRD_GUIDE.md                       # PRD Gap Check, 완성도 체크
│   │   ├── ERROR_HANDLING_GUIDE.md            # 재시도/폴백 로직
│   │   └── INCIDENT_PLAYBOOK.md               # 에스컬레이션 절차
│   │
│   ├── context/                               # 배경 지식/철학 (불변)
│   │   └── AI_Playbook.md                     # 팀 철학, 행동 강령
│   │
│   # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
│   # ⭐ NEW: Claude Code Skills (호출 진입점)
│   # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
│   ├── skills/                                # Claude Code가 인지하는 Skill 진입점
│   │   │
│   │   ├── leader/
│   │   │   └── SKILL.md                       # /leader 명령어 호출 시 로딩
│   │   │       # - PRD 분석, HANDOFF 생성
│   │   │       # - 파이프라인 완료 후 최종 검토
│   │   │       # - templates/prd/* 참조
│   │   │
│   │   ├── imleader/
│   │   │   └── SKILL.md                       # /imleader 명령어 호출 시 로딩
│   │   │       # - Phase별 품질 검증 (QA)
│   │   │       # - rules/VALIDATION_GUIDE.md 참조
│   │   │       # - 산출물: imleader-review.md
│   │   │
│   │   ├── designer/
│   │   │   └── SKILL.md                       # /designer 명령어 호출 시 로딩
│   │   │       # - IA, Wireframe, SDD 생성
│   │   │       # - templates/designer/* 참조
│   │   │       # - 산출물: IA.md, Wireframe.md, SDD.md
│   │   │
│   │   ├── profiler/
│   │   │   └── SKILL.md                       # /profiler 명령어 호출 시 로딩
│   │   │       # - 세그먼트 정의, SQL 조건 명세
│   │   │       # - templates/profiler/* 참조
│   │   │       # - 산출물: TARGET_DEFINITION.md
│   │   │
│   │   ├── coder/
│   │   │   └── SKILL.md                       # /coder 명령어 호출 시 로딩
│   │   │       # - SDD 기반 코드 구현
│   │   │       # - 산출물: src/*, tests/*.test.ts
│   │   │
│   │   └── query/
│   │       └── SKILL.md                       # /query 명령어 호출 시 로딩
│   │           # - SQL 생성, 데이터 분석
│   │           # - rules/DOMAIN_SCHEMA.md 참조
│   │           # - 산출물: *.sql, analysis_result.json, analysis_report.md, fixture_source.json
│   │
│   # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
│   # ⭐ NEW: Templates (산출물 형식 정의)
│   # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
│   ├── templates/                             # 산출물 템플릿 (Skill이 참조)
│   │   │
│   │   ├── prd/                               # PRD 템플릿 (Leader 참조)
│   │   │   ├── PRD_FULL.md                    # 전체 PRD 템플릿
│   │   │   └── PRD_LITE.md                    # 간소화 PRD 템플릿
│   │   │
│   │   ├── designer/                          # 설계 템플릿 (Designer 참조)
│   │   │   ├── IA_TEMPLATE.md                 # 정보 구조 템플릿 → IA.md
│   │   │   ├── WF_TEMPLATE.md                 # 와이어프레임 템플릿 → Wireframe.md
│   │   │   └── SDD_TEMPLATE.md                # 상세 설계 템플릿 → SDD.md
│   │   │
│   │   └── profiler/                          # 프로파일 템플릿 (Profiler 참조)
│   │       └── TARGET_TEMPLATE.md            # 세그먼트 정의 템플릿 → TARGET_DEFINITION.md
│   │
│   └── config/                                # YAML Config (Markdown 참조)
│       ├── agents.yaml                        # Role → Markdown 매핑
│       └── tasks.yaml                         # Task 타입 정의

# ═══════════════════════════════════════════════════════════════════════════════
# 2️⃣ 프로젝트 레포 (고객사�� 독립)
# ═══════════════════════════════════════════════════════════════════════════════
└── {project-name}/                            # 예: medigate-ato, fintech-payment
    │
    # ───────────────────────────────────────────────────────────────────────────
    # 🔷 프로젝트 설정 (.claude/)
    # ───────────────────────────────────────────────────────────────────────────
    ├── .claude/
    │   │
    │   │   # ⚠️ Claude Code 필수 위치 (.claude/ 직하)
    │   ├── CLAUDE.md                          # ⚖️ 헌법 (절대 원칙) - 프로젝트 진입점
    │   │
    │   ├── skills/                            # Claude Code Skills (직하 위치 필수)
    │   │   ├── leader/SKILL.md
    │   │   ├── imleader/SKILL.md
    │   │   ├── designer/SKILL.md
    │   │   ├── profiler/SKILL.md
    │   │   ├── coder/SKILL.md
    │   │   └── query/SKILL.md
    │   │
    │   │   # ─────────────────────────────────────────────────────────────
    │   │   # 📚 Submodule (전역 룰북 참조)
    │   │   # ─────────────────────────────────────────────────────────────
    │   ├── rulebook/                          # [submodule] → role-skill-protocol/
    │   │   # 포함 내용:
    │   │   # ├── SYSTEM_MANIFEST.md  ← 시스템 지도
    │   │   # ├── rules/              ← ROLES_DEFINITION.md 포함
    │   │   # ├── workflows/          ← ROLE_ARCHITECTURE.md 등
    │   │   # ├── context/            ← AI_Playbook.md
    │   │   # ├── templates/          ← 산출물 템플릿
    │   │   # └── config/
    │   │
    │   └── project/                           # 프로젝트 오버라이드
    │       ├── PROJECT_STACK.md               # 기술스택 (React/Vue, Node/Spring 등)
    │       ├── DOMAIN_SCHEMA.md               # DB스키마 (테이블/컬럼 정의)
    │
    # ───────────────────────────────────────────────────────────────────────────
    # 🔷 서비스 계층 (services/)
    # ───────────────────────────────────────────────────────────────────────────
    ├── services/
    │   │
    │   └── {service-name}/                    # 예: community, recruitment, marketing
    │       │
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       # 📦 코드 (apps/) - 최종 발행된 코드만 위치
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       ├── apps/
    │       │   ├── web/                       # Frontend
    │       │   │   └── src/
    │       │   │       ├── features/
    │       │   │       │   └── {feature-name}/        # 예: daily-best, comments
    │       │   │       │       ├── components/
    │       │   │       │       ├── hooks/
    │       │   │       │       └── index.ts
    │       │   │       └── mocks/
    │       │   │           └── {feature-name}.mock.ts # Fixture (발행됨)
    │       │   │
    │       │   └── api/                       # Backend
    │       │       └── src/
    │       │           ├── features/
    │       │           │   └── {feature-name}/
    │       │           │       ├── controller.ts
    │       │           │       ├── service.ts
    │       │           │       └── repository.ts
    │       │           └── mocks/
    │       │               └── {feature-name}.mock.ts
    │       │
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       # 🧪 테스트 (tests/) - 발행된 테스트
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       ├── tests/
    │       │   └── {feature-name}.test.ts
    │       │
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       # 📄 문서 (docs/) - 발행된 산출물 + 실행 이력
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       ├── docs/
    │       │   └── features/
    │       │       │
    │       │       └── {feature-name}/        # 예: daily-best
    │       │           │
    │       │           # ─────────────────────────────────────────────────────
    │       │           # 📌 발행된 산출물 (Published) - DOCUMENT_PIPELINE.md 참조
    │       │           # ─────────────────────────────────────────────────────
    │       │           ├── PRD.md                     # 요구사항 (Leader → prd/* 템플릿)
    │       │           ├── HANDOFF.md                 # 작업 지시서 (Leader 생성)
    │       │           ├── TARGET_DEFINITION.md     # 세그먼트 정의 (Profiler → profiler/*)
    │       │           ├── IA.md                      # 정보 구조 (Designer → designer/IA_TEMPLATE.md)
    │       │           ├── Wireframe.md               # 와이어프레임 (Designer → designer/WF_TEMPLATE.md)
    │       │           ├── SDD.md                     # 상세 설계 (Designer → designer/SDD_TEMPLATE.md)
    │       │           │
    │       │           ├── analysis/                  # 분석 산출물 (Query → query/*)
    │       │           │   ├── *.sql                  # 쿼리 파일
    │       │           │   ├── analysis_result.json   # 분석 결과
    │       │           │   ├── analysis_report.md     # 분석 리포트
    │       │           │   └── fixture_source.json    # [계약] 발행된 데이터 계약 ✅
    │       │           │
    │       │           # ────────────���────────────────────────────────────────
    │       │           # ⭐ Config (YAML + Markdown 참조)
    │       │           # ─────────────────────────────────────────────────────
    │       │           ├── config/
    │       │           │   ├── agents.yaml            # 이 피쳐에서 사용할 Role
    │       │           │   └── tasks.yaml             # 이 피쳐의 Task 정의
    │       │           │
    │       │           # ─────────────────────────────────────────────────────
    │       │           # ⭐ 실행 이력 (runs/) - Run/Task 로그
    │       │           # ─────────────────────────────────────────────────────
    │       │           └── runs/
    │       │               │
    │       │               └── {run-id}/              # 예: 260109-initial, 260115-enhancement
    │       │                   │
    │       │                   ├── state.json         # Run 상태 (LangGraph State)
    │       │                   │
    │       │                   └── {task-id}/         # 예: task-001-analysis, task-002-design
    │       │                       │
    │       │                       ├── input.json     # Task 입력 메타데이터
    │       │                       ├── output/        # Task 산출물 (로그)
    │       │                       │   └── {산출물들}  # *.sql, *.json, *.md 등
    │       │                       └── imleader-review.md  # ImLeader 검증 결과 (PASS 시 output/ 발행)
    │       │
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       # 🚫 임시 파일 (.temp/) - Git 제외
    │       # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │       └── .temp/
    │           ├── scripts/                   # 일회성 스크립트
    │           │   └── {script-name}.mjs
    │           ├── results/                   # 🔴 Raw Data (PII 포함, Git 제외)
    │           │   └── raw_*.json
    │           └── sandbox/                   # 실험 코드
    │
    # ───────────────────────────────────────────────────────────────────────────
    # 🔷 공유 계층 (shared/) - 서비스 간 재사용
    # ───────────────────────────────────────────────────────────────────────────
    ├── shared/
    │   ├── ui-components/                     # 공용 UI 컴포넌트
    │   ├── utils/                             # 공용 유틸리티
    │   ├── types/                             # 공용 타입 정의
    │   └── api-client/                        # 공용 API 클라이언트
    │
    # ───────────────────────────────────────────────────────────────────────────
    # 🔷 프로젝트 전역 임시 (.temp/) - Git 제외
    # ───────────────────────────────────────────────────────────────────────────
    ├── .temp/
    │   ├── cross-service/                     # 서비스 걸친 임시 작업
    │   └── onboarding/                        # 신규 투입자 연습용
    │
    # ───────────────────────────────────────────────────────────────────────────
    # 🔷 환경/보안
    # ───────────────────────────────────────────────────────────────────────────
    ├── .env.example                           # ✅ 커밋 (템플릿)
    ├── .env                                   # 🚫 gitignore
    ├── .env.{environment}                     # 🚫 gitignore (development, production 등)
    │
    └── .gitignore
```

---

## 🔗 사용 방법

### 신규 프로젝트에 추가

```bash
cd your-project
git submodule add https://github.com/eunahjeong/role-skill-protocol .claude/rulebook
git submodule update --init --recursive
```

### 기존 프로젝트에서 업데이트

```bash
git submodule update --remote .claude/rulebook
git add .claude/rulebook
git commit -m "chore: update rulebook to latest"
```

---

## 📖 주요 문서

### 시스템 헌법 및 지도

| 문서 | 용도 |
|------|------|
| `CLAUDE.md` | 팀 공통 헌법 (절대 기준) |
| `SYSTEM_MANIFEST.md` | 문서 지도 및 로딩 전략 |

### 정적 규칙 (rules/)

| 문서 | 용도 |
|------|------|
| `ROLES_DEFINITION.md` | Role별 R&R 정의 |
| `CODE_STYLE.md` | 코딩 컨벤션 |
| `TDD_WORKFLOW.md` | 테스트 주도 개발 워크플로우 |
| `DB_ACCESS_POLICY.md` | DB 접근 권한 및 안전성 |
| `ANALYSIS_GUIDE.md` | 데이터 분석 가이드 |
| `VALIDATION_GUIDE.md` | 품질 검증 기준 |

### 동적 흐름 (workflows/)

| 문서 | 용도 |
|------|------|
| `DOCUMENT_PIPELINE.md` | 산출물 흐름 정의 |
| `ROLE_ARCHITECTURE.md` | Role 아키텍처 및 Phase 흐름 |
| `HANDOFF_PROTOCOL.md` | 업무 지시/보고 형식 |
| `PRD_GUIDE.md` | PRD 완성도 체크 |
| `ERROR_HANDLING_GUIDE.md` | 재시도/폴백 로직 |
| `INCIDENT_PLAYBOOK.md` | 에스컬레이션 절차 |

### Skills (skills/)

| Skill | 트리거 명령 | 역할 |
|-------|------------|------|
| Leader | `/leader` | PRD 분석, HANDOFF 생성, 최종 검토 |
| ImLeader | `/imleader` | Phase별 품질 검증 (QA) |
| Designer | `/designer` | IA/Wireframe/SDD 설계 |
| Profiler | `/profiler` | 세그먼트 정의, SQL 조건 명세 |
| Coder | `/coder` | SDD 기반 코드 구현 |
| Query | `/query` | SQL 쿼리 생성 및 데이터 분석 |

### Templates (templates/)

| Template | Skill | 산출물 |
|----------|-------|--------|
| `prd/PRD_FULL.md` | Leader | PRD.md |
| `prd/PRD_LITE.md` | Leader | PRD.md (간소화) |
| `designer/IA_TEMPLATE.md` | Designer | IA.md |
| `designer/WF_TEMPLATE.md` | Designer | Wireframe.md |
| `designer/SDD_TEMPLATE.md` | Designer | SDD.md |
| `profiler/TARGET_TEMPLATE.md` | Profiler | TARGET_DEFINITION.md |

---

## 🚀 파이프라인 흐름

| 파이프라인 타입 | Skill 실행 순서 |
|----------------|----------------|
| `analysis` | Leader → Profiler → Query → ImLeader |
| `design` | Leader → Designer → ImLeader |
| `analyzed_design` | Leader → Profiler → Query → Designer → ImLeader |
| `code` | Leader → Coder → ImLeader |
| `ui_mockup` | Leader → Designer → Coder → ImLeader |
| `full` | Leader → Profiler → Query → Designer → Coder → ImLeader |

---

## 📤 Publish (발행) 프로세스

### 흐름

```
runs/{run-id}/{task-id}/output/
    │
    │  ImLeader 검증
    ▼
imleader-review.md → PASS?
    │
    ├─ YES → 📤 PUBLISH (발행 경로로 복사)
    └─ NO  → 재작업 또는 HITL
```

### 주의사항

- `runs/`는 **로그(이력)** 용도
- 개발자/AI 참조 시 **발행된 경로** 사용
- 발행 시 기존 파일 덮어쓰기 (최신 버전 유지)

---

## 🔄 버전 관리

### 룰북 업데이트 방법

#### 1. 룰북 관리자 (Tech Lead / 아키텍트)

```bash
cd ~/repos/role-skill-protocol
vim rules/CODE_STYLE.md   # 규칙 수정

git add rules/CODE_STYLE.md
git commit -m "chore(rules): 함수 길이 제한 30줄 → 25줄로 강화"
git push origin main

# 버전 태깅 (선택)
git tag v1.2.0
git push origin v1.2.0
```

#### 2. 각 프로젝트에서 업데이트 적용

```bash
cd ~/projects/medigate-ato

# Submodule 최신화
git submodule update --remote .claude/rulebook

# 변경사항 커밋
git add .claude/rulebook
git commit -m "chore: 전역 룰북 v1.2.0 업데이트 (CODE_STYLE 강화)"
git push origin main
```

#### 3. 다른 개발자들 (팀원)

```bash
# pull 시 자동으로 submodule도 업데이트
git pull origin main
git submodule update --init --recursive

# 변경된 룰 확인
cat .claude/rulebook/rules/CODE_STYLE.md
```

### 버전 정책

- **메이저 변경** (v2.0.0): 프로토콜 구조 변경 (예: Role 추가/제거)
- **마이너 변경** (v1.2.0): 문서 내용 업데이트 (예: 검증 기준 추가)
- **패치 변경** (v1.1.1): 오타 수정, 예시 개선

---

## 🛡️ 충돌 해결

### 프로젝트 오버라이드 (권장)

```markdown
# PROJECT_STACK.md - medigate-ato

## 전역 룰 오버라이드

| 규칙     | 전역 기준 | 이 프로젝트 | 사유                           |
| -------- | --------- | ----------- | ------------------------------ |
| 커버리지 | 90%       | 85%         | 레거시 코드 존재, 점진 개선 중 |

> 참조: CLAUDE.md의 우선순위 규칙에 따라 PROJECT_STACK.md가 전역 룰보다 우선함
```

---

## 📝 라이선스

Internal Use Only - 미래전략실 ATO Team

---

**END OF README.md**
