# 개발 계획서 — qr-attendance

> 작성일: 2026-05-14 | 근거: requirements.md, team-plan-qr-attendance.md

---

## 기본 정보

- 플러그인명: qr-attendance
- 목표: QR 코드 기반 출석 체크 자동화로 교육·워크샵 현장 출석 집계 오류 제거 및 1~2h 절감
- 대상 도메인: 교육·워크샵 운영
- 대상 사용자: 교육·워크샵 담당 인턴 및 운영 담당자

---

## 핵심기능

- QR 코드 생성:
  행사명·날짜·예상 인원을 Sheets 마스터 템플릿에 입력 → GAS 버튼 1클릭으로 고유 QR 자동 생성·삽입.
  Google Charts API 우선, 실패 시 api.qrserver.com 자동 전환.

- 출석 체크 연동:
  참가자 QR 스캔 → Google Forms 이름·소속 자유 입력 → 응답 수신 즉시 출석 집계 Sheet 자동 갱신.
  동일 이름 재입력 시 덮어쓰기(마지막 응답 유지), 중복 항목 색상 표시(감사 추적).

- 실시간 대시보드:
  참석 인원·미참석 인원·참석률 자동 집계. 1클릭 초기화 버튼 제공.

- 출석 요약 자동 생성:
  행사 종료 후 1클릭으로 총 참석자·참석률·집계 소요 시간 요약 행 자동 추가.
  복수 행사 누적 참석률 추이 대시보드(별도 Sheet 탭).

---

## 업무 플로우

### 행사 준비
- Step 1. 행사 설정:
  사용자가 플러그인에 행사명·날짜·예상 인원을 입력하면,
  architect가 Sheets 마스터 템플릿 스키마를 설계하고 executor가 GAS 스크립트 패키지를 생성함.
- Step 2. 시스템 배포:
  생성된 GAS 스크립트를 Google Sheets에 복사·붙여넣기하는 방법을 안내함.
  Forms 연동 및 트리거 설정 단계별 가이드 포함.

### 행사 진행
- Step 1. QR 배포:
  Sheets에서 GAS 버튼 1클릭 → QR 코드 자동 생성·삽입 → A4 이상 출력하여 현장 배포.
- Step 2. 실시간 모니터링:
  참가자 QR 스캔 및 Forms 입력 → 출석 현황 대시보드 Sheet 실시간 확인.

### 결과 정리
- Step 1. 요약 생성:
  행사 종료 후 GAS 버튼 1클릭 → 총 참석자·참석률·소요 시간 요약 자동 생성.
- Step 2. 누적 조회:
  복수 행사 누적 대시보드 Sheet에서 참석률 추이 확인.

---

## 기술 요구사항

### 기술 스택

| 구분 | 기술 | 비고 |
|------|------|------|
| 스크립트 언어 | Google Apps Script (GAS) | JavaScript 기반, Google Workspace 내장 |
| 데이터 저장소 | Google Sheets | 마스터 템플릿 + 출석 집계 + 대시보드 |
| 입력 폼 | Google Forms | QR 스캔 후 이름·소속 입력 |
| QR 생성 API | Google Charts API (1차), api.qrserver.com (폴백) | GAS UrlFetchApp 활용 |

### 외부 의존성

| 도구 | 용도 | 비고 |
|------|------|------|
| Google Charts API | QR 코드 이미지 URL 생성 | GAS 내장 UrlFetchApp |
| api.qrserver.com | QR 코드 생성 폴백 | Google Charts API 실패 시 자동 전환 |

### GAS 트리거 설계

| 트리거 | 이벤트 | 함수 | 목적 |
|--------|--------|------|------|
| onFormSubmit | Forms 응답 제출 | `onAttendanceSubmit()` | 출석 집계 Sheet 자동 갱신 + 중복 처리 |
| 수동 버튼 | Sheets UI 버튼 클릭 | `generateQR()` | QR 코드 생성·삽입 |
| 수동 버튼 | Sheets UI 버튼 클릭 | `generateSummary()` | 행사 요약 행 자동 추가 |
| 수동 버튼 | Sheets UI 버튼 클릭 | `resetDashboard()` | 대시보드 초기화 |

---

## 공유자원

| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|-----------|
| 가이드 | combine-prompt | C:\Users\hiond\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | call-subagent | C:\Users\hiond\plugins\dmap\resources\guides\call-subagent.md |
| 템플릿 | develop | C:\Users\hiond\plugins\dmap\resources\templates\general\develop.md |
| 샘플 | README | C:\Users\hiond\plugins\dmap\resources\samples\plugin\README.md |

### 커스텀 도구 개발 계획

커스텀 도구 없음. 모든 기능은 GAS 스크립트 생성(Write/Bash 빌트인 도구)으로 구현.

---

## 플러그인 구조 설계

### 에이전트 구성 설계

#### 에이전트 목록 및 역할

| 에이전트 | 티어 | 역할 | 책임 |
|---------|------|------|------|
| architect | HIGH | GAS 코드 아키텍처 및 Sheets·Forms 연동 흐름 설계 | Sheets 스키마 설계, QR→Forms→Sheet E2E 흐름 설계, API 폴백 전략 |
| ↳ sheets-designer | - | 행사 마스터 템플릿·출석 집계 Sheet 스키마 설계 | 필드 구조, 수식 레이아웃, 탭 구성 |
| ↳ flow-designer | - | QR 생성→Forms 응답→Sheet 집계 E2E 흐름 설계 | 트리거 설계, 오류 처리, API 대체 전략 |
| executor | MEDIUM | GAS 스크립트 구현 | GAS 함수 작성, Sheets UI 버튼 구성 |
| ↳ qr-builder | - | QR 코드 생성 스크립트 | Google Charts API + qrserver.com 폴백, Sheets 셀 삽입 |
| ↳ attendance-tracker | - | 출석 집계·중복 처리 스크립트 | onFormSubmit 트리거, 덮어쓰기 로직, 중복 색상 표시 |
| ↳ report-generator | - | 요약·누적 대시보드 스크립트 | 행사 요약 행 자동 추가, 누적 집계 Sheet |
| tester | MEDIUM | E2E 테스트 및 파일럿 검증 | QR 스캔→Forms→Sheet 갱신 E2E 확인, 중복 처리 검증 |

#### 에이전트 간 의존성

```
create-attendance 스킬
  → architect (sheets-designer): Sheets 스키마 설계
  → architect (flow-designer): GAS 흐름·트리거 설계
  → executor (qr-builder): QR 생성 스크립트 작성
  → executor (attendance-tracker): 출석 집계 스크립트 작성
  → executor (report-generator): 요약·대시보드 스크립트 작성
  → tester: E2E 검증 및 배포 가이드 생성
```

---

#### 스킬 목록

| 스킬명 | 유형 | 필수 | 설명 | 워크플로우 |
|--------|------|:----:|------|-----------|
| setup | Setup | 필수 | 플러그인 초기 설정 (GAS 권한 안내, 환경 확인) | Phase 0~2 |
| help | Help | 권장 | 사용 가능한 명령 및 플로우 안내 | 즉시 출력 |
| create-attendance | Orchestrator | 핵심 | 행사별 QR 출석 시스템 전체 GAS 스크립트 패키지 생성 | Phase 0~4 |

---

#### 스킬 워크플로우

**create-attendance** (Orchestrator):
```
Phase 0: 행사 정보 수집 (이름, 날짜, 예상 인원, 저장 경로)
Phase 1: 시스템 설계
  → Agent: architect (sub_role=sheets-designer): Sheets 스키마 설계
  → Agent: architect (sub_role=flow-designer): GAS 흐름·트리거 설계
Phase 2: GAS 스크립트 개발
  → Agent: executor (sub_role=qr-builder): QR 생성 스크립트
  → Agent: executor (sub_role=attendance-tracker): 출석 집계 스크립트
  → Agent: executor (sub_role=report-generator): 요약·대시보드 스크립트
Phase 3: 검증
  → Agent: tester: E2E 검증 + 배포 가이드 작성
Phase 4: 결과 패키징 및 사용자 안내
```

**setup** (Setup):
```
Phase 0: 환경변수 셋팅 (PLUGIN_DIR, DMAP_PLUGIN_DIR)
Phase 1: GAS 실행 권한 확인 안내 (IT 부서 확인 체크리스트)
Phase 2: Google Workspace 연결 테스트 가이드
```

---

### Gateway 설정 설계

#### install.yaml

MCP 서버, LSP 서버, 커스텀 도구, 런타임 의존성 모두 없음.
빌트인 도구(Read, Write, Bash)만으로 GAS 스크립트 생성 가능.

```yaml
# qr-attendance 플러그인은 외부 도구·라이브러리 의존성 없음
# GAS 스크립트는 Write/Bash 빌트인 도구로 생성
# (빈 섹션 — 설치 대상 없음)
```

#### runtime-mapping.yaml

```yaml
tier_mapping:
  claude-code:
    default:
      HEAVY: { model: "claude-opus-4-7" }
      HIGH:  { model: "claude-opus-4-7" }
      MEDIUM: { model: "claude-sonnet-4-6" }
      LOW:   { model: "claude-haiku-4-5-20251001" }
  cursor:
    default:
      HEAVY: { model: "claude-opus-4-7" }
      HIGH:  { model: "claude-opus-4-7" }
      MEDIUM: { model: "claude-sonnet-4-6" }
      LOW:   { model: "claude-haiku-4-5-20251001" }
  codex:
    default:
      HEAVY: { model: "gpt-5.4" }
      HIGH:  { model: "gpt-5.4" }
      MEDIUM: { model: "gpt-5.2-codex" }
      LOW:   { model: "gpt-5.4-mini" }
  antigravity:
    default:
      HEAVY: { model: "claude-opus-4-7" }
      HIGH:  { model: "claude-opus-4-7" }
      MEDIUM: { model: "claude-sonnet-4-6" }
      LOW:   { model: "claude-haiku-4-5-20251001" }

tool_mapping: {}  # 빌트인 도구만 사용, 별도 매핑 불필요

action_mapping:
  file_write:   ["Write", "Edit"]
  file_delete:  ["Bash"]
  code_execute: ["Bash"]
  network_access: ["WebFetch", "WebSearch"]
  user_interact:  ["AskUserQuestion"]
  agent_delegate: ["Agent"]
```

---

### 디렉토리 구조 설계

```
C:\Users\hiond\workspace\qr\
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── setup/
│   │   └── SKILL.md
│   ├── help/
│   │   └── SKILL.md
│   └── create-attendance/
│       └── SKILL.md
├── agents/
│   ├── architect/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   ├── executor/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   └── tester/
│       ├── AGENT.md
│       ├── agentcard.yaml
│       └── tools.yaml
├── .claude/
│   └── agents/            # 런타임 어댑터 스텁 (Step 4-A 자동 생성)
├── .cursor/
│   └── agents/
├── .codex/
│   └── agents/
├── .antigravity/
│   └── agents/
├── gateway/
│   ├── install.yaml
│   └── runtime-mapping.yaml
├── commands/
│   ├── setup.md
│   ├── help.md
│   └── create-attendance.md
├── resources/
│   └── guides/
│       ├── combine-prompt.md    # 공유자원 복사
│       └── call-subagent.md     # 공유자원 복사
├── output/                      # 기획 산출물 (Git 포함)
│   ├── requirements.md
│   └── team-plan-qr-attendance.md
├── AGENTS.md
├── CLAUDE.md
├── .gitignore
└── README.md
```

---

## 개발 계획

### 3.1 개발 순서 (순차적)

| 순번 | 단계 | 파일/디렉토리 | 예상 시간 | 검증 방법 |
|------|------|-------------|---------|----------|
| 1 | 플러그인 스켈레톤 | .claude-plugin/, .gitignore | 5분 | 파일 존재 확인 |
| 2 | Gateway 설정 | gateway/install.yaml, runtime-mapping.yaml | 5분 | YAML 문법 확인 |
| 3 | 공유자원 복사 | resources/guides/ | 2분 | 파일 존재 확인 |
| 4 | architect 에이전트 | agents/architect/ | 15분 | agentcard.yaml 검증 |
| 5 | executor 에이전트 | agents/executor/ | 15분 | agentcard.yaml 검증 |
| 6 | tester 에이전트 | agents/tester/ | 10분 | agentcard.yaml 검증 |
| 7 | 런타임 어댑터 스텁 | .claude/agents/, .cursor/agents/ 등 | 10분 | 4런타임 파일 존재 확인 |
| 8 | setup 스킬 | skills/setup/SKILL.md | 10분 | frontmatter 검증 |
| 9 | help 스킬 | skills/help/SKILL.md | 5분 | 즉시 출력 방식 확인 |
| 10 | create-attendance 스킬 | skills/create-attendance/SKILL.md | 20분 | 에이전트 호출 규칙 섹션 확인 |
| 11 | commands/ 진입점 | commands/*.md | 5분 | frontmatter 존재 확인 |
| 12 | AGENTS.md, CLAUDE.md | AGENTS.md, CLAUDE.md | 10분 | 멤버·스킬 약어 포함 확인 |
| 13 | README.md | README.md | 10분 | 필수 6섹션 확인 |

### 3.2 병렬 가능 단계

- 4·5·6 (에이전트 3종): 역할이 독립적이므로 동시 작성 가능
- 8·9 (setup + help 스킬): 독립적으로 동시 작성 가능

### 3.3 공유 자원 활용 계획

| 자원 | 복사 위치 | 사용 목적 |
|------|----------|----------|
| combine-prompt.md | resources/guides/ | create-attendance 스킬의 에이전트 호출 규칙 > 프롬프트 조립 참조 |
| call-subagent.md | resources/guides/ | create-attendance 스킬의 에이전트 호출 규칙 > 서브 에이전트 호출 참조 |

### 3.4 기술 요구사항 확인

#### Python 라이브러리

없음 (GAS 스크립트 생성이 목적 — Python 불필요)

#### 환경 변수 (.env)

없음 (Google Charts API 및 api.qrserver.com은 API Key 불필요)

---

## 리스크 반영

| 리스크 | 설계 반영 |
|--------|----------|
| R-01: GAS 실행 권한 미확인 | setup 스킬 Phase 1에 GAS 권한 확인 체크리스트 포함 |
| R-02: Google Charts API 실패 | flow-designer가 qrserver.com 폴백 로직을 설계에 포함 |
| R-03: 이름 오기·공백 차이 | attendance-tracker가 trim 정규화 로직 포함 |
| R-04: QR 스캔 미숙 | tester가 생성하는 배포 가이드에 현장 운영 팁 포함 |
