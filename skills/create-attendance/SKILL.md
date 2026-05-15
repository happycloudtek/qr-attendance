---
name: create-attendance
description: QR 출석 시스템 생성 — Sheets 설계·GAS 구현·E2E 검증·배포 가이드를 순차 생성
type: orchestrator
user-invocable: true
---

# Create-Attendance

[CREATE-ATTENDANCE 활성화]

## 목표

행사 정보를 입력받아 QR 코드 기반 출석 체크 시스템을 end-to-end로 생성함.
architect → executor → tester 순서로 에이전트를 순차 위임하여
Sheets 설계, GAS 스크립트 3종, 검증 보고서, 배포 가이드를 산출함.

## 활성화 조건

- `/qr-attendance:create-attendance` 직접 호출 시
- "qr 출석 시스템 만들어", "행사 출석 자동화", "출석 QR 생성" 키워드 감지 시

## 작업 환경 변수 로드

AGENTS.md 파일에서 `## 환경변수` 섹션의 환경변수 로딩. 로딩 실패 시 사용자에게 Setup 스킬을 먼저 수행하라고 안내하고 종료.

## 에이전트 호출 규칙

### 에이전트 FQN

| 에이전트 | FQN |
|----------|-----|
| architect | `qr-attendance:architect:architect` |
| executor | `qr-attendance:executor:executor` |
| tester | `qr-attendance:tester:tester` |

### 프롬프트 조립

- `{PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라 AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조

### 서브 에이전트 호출

워크플로우 단계에 `→ Agent: {agent-name}`이 명시된 경우,
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출

## 진행상황 업데이트 및 재개

`{PLUGIN_DIR}/AGENTS.md`에 각 Phase 완료 시 `create-attendance: {완료된 Phase}` 형식으로 저장. 최종 완료 시 'Done'으로 표기.
```
## 워크플로우 진행상황
- create-attendance: Phase2
```
진행상황 정보가 있는 경우 마지막 완료 단계 이후부터 자동 재개

## 워크플로우

### Phase 0: 행사 정보 수집

AskUserQuestion으로 다음 항목 수집:

| 항목 | 필수 | 기본값 | 설명 |
|------|:----:|--------|------|
| 행사명 | ✅ | - | 디렉토리명 및 시스템 식별자로 사용 |
| 행사 날짜 | ✅ | - | YYYY-MM-DD 형식 |
| 예상 참석 인원 | 선택 | 50명 | Sheets 행 여유 범위 결정에 사용 |
| Google Forms URL | 선택 | - | 기존 Forms가 있으면 입력, 없으면 신규 생성 안내 |

수집 후 `output/{행사명}/` 디렉토리를 생성하고 행사 정보를 변수 `{event_info}`에 저장.

### Phase 1: Sheets 스키마 설계 → Agent: architect (sub_role=sheets-designer)

- **TASK**: QR 출석 시스템용 Google Sheets 탭 구조와 각 탭의 컬럼 정의 설계
- **EXPECTED OUTCOME**: `output/{행사명}/design/sheets-schema.md` — 탭 목록(행사설정·출석현황·누적현황·대시보드), 각 탭의 컬럼명·데이터 타입·설명 포함
- **MUST DO**: 행사설정 탭(Forms URL, 행사명, 날짜), 출석현황 탭(이름·타임스탬프·중복여부·색상), 누적현황 탭(행사별 요약 행), 대시보드 탭(참석자 수·참석률 집계) 4개 탭 포함
- **MUST NOT DO**: GAS 코드 작성 금지, 실제 Sheets 생성 금지
- **CONTEXT**: 행사 정보 `{event_info}`, 산출물 경로 `output/{행사명}/design/sheets-schema.md`

### Phase 2: E2E 흐름 설계 → Agent: architect (sub_role=flow-designer)

- **TASK**: QR 생성→Forms 응답→Sheet 갱신의 E2E 흐름 및 GAS 트리거 설계
- **EXPECTED OUTCOME**: `output/{행사명}/design/flow-diagram.md` — QR 폴백 흐름(Google Charts API → qrserver.com), onFormSubmit 트리거 처리 흐름, 중복 응답 처리 로직, 이름 trim 정규화 흐름 포함
- **MUST DO**: FR-01(QR 1클릭 생성), FR-02(출석 자동 갱신·중복 처리), FR-03(대시보드), FR-04(요약 생성) 4개 요구사항 모두 커버. API 폴백(R-02)·이름 정규화(R-03) 로직 포함
- **MUST NOT DO**: GAS 코드 작성 금지
- **CONTEXT**: Phase 1 산출물 `output/{행사명}/design/sheets-schema.md`, 행사 정보 `{event_info}`

### Phase 3a: QR 생성 스크립트 구현 → Agent: executor (sub_role=qr-builder)

- **TASK**: QR 코드 생성 GAS 스크립트 구현
- **EXPECTED OUTCOME**: `output/{행사명}/scripts/qr-builder.gs` — generateQR() 함수, Google Charts API 1차 시도 + qrserver.com 폴백 로직 포함. 비전공자도 이해할 수 있는 주석 포함
- **MUST DO**: Google Charts API(`chart.googleapis.com`) 호출 후 실패 시 qrserver.com으로 폴백. 생성된 QR URL을 행사설정 탭에 기록. 함수 시그니처 generateQR(eventName, formsUrl) 준수
- **MUST NOT DO**: attendance-tracker.gs·report-generator.gs 코드 작성 금지. 설계 변경 금지. 직접 사용자에게 질문 금지
- **CONTEXT**: 설계 문서 `output/{행사명}/design/sheets-schema.md`·`output/{행사명}/design/flow-diagram.md`, 산출물 경로 `output/{행사명}/scripts/qr-builder.gs`

### Phase 3b: 출석 집계 스크립트 구현 → Agent: executor (sub_role=attendance-tracker)

- **TASK**: 출석 집계·중복 처리 GAS 스크립트 구현
- **EXPECTED OUTCOME**: `output/{행사명}/scripts/attendance-tracker.gs` — onAttendanceSubmit() 트리거 함수, 이름 trim 정규화, 중복 감지 + 덮어쓰기 + 색상 강조 포함. 비전공자도 이해할 수 있는 주석 포함
- **MUST DO**: onAttendanceSubmit()을 onFormSubmit 트리거로 등록 가능하도록 구현. 이름 양쪽 공백 trim. 동일 이름 감지 시 기존 행 덮어쓰기 + 노란색 배경색 표시. 타임스탬프 기록
- **MUST NOT DO**: qr-builder.gs·report-generator.gs 코드 작성 금지. 설계 변경 금지. 직접 사용자에게 질문 금지
- **CONTEXT**: Phase 3a 산출물 `output/{행사명}/scripts/qr-builder.gs`, 설계 문서 `output/{행사명}/design/sheets-schema.md`·`output/{행사명}/design/flow-diagram.md`, 산출물 경로 `output/{행사명}/scripts/attendance-tracker.gs`

### Phase 3c: 요약·대시보드 스크립트 구현 → Agent: executor (sub_role=report-generator)

- **TASK**: 요약 보고서 및 대시보드 갱신 GAS 스크립트 구현
- **EXPECTED OUTCOME**: `output/{행사명}/scripts/report-generator.gs` — generateSummary() + resetDashboard() 함수, 누적현황 탭 자동 갱신, 대시보드 참석자 수·참석률 집계 포함. 비전공자도 이해할 수 있는 주석 포함
- **MUST DO**: generateSummary()로 출석현황 탭 집계 → 누적현황 탭에 행 추가. resetDashboard()로 대시보드 탭 참석자 수·참석률 실시간 갱신. attendance-tracker.gs의 onAttendanceSubmit() 완료 후 자동 호출 가능한 구조
- **MUST NOT DO**: qr-builder.gs·attendance-tracker.gs 코드 작성 금지. 설계 변경 금지. 직접 사용자에게 질문 금지
- **CONTEXT**: Phase 3a·3b 산출물 `output/{행사명}/scripts/`, 설계 문서 `output/{행사명}/design/sheets-schema.md`·`output/{행사명}/design/flow-diagram.md`, 산출물 경로 `output/{행사명}/scripts/report-generator.gs`

### Phase 4: E2E 검증 + 배포 가이드 → Agent: tester

- **TASK**: GAS 스크립트 3종의 코드 리뷰 및 7개 체크리스트 기반 검증, 비전공자용 배포 가이드 작성
- **EXPECTED OUTCOME**: `output/{행사명}/reports/verification-report.md`(7항목 PASS/FAIL + 이슈 목록 + 수정 권고) + `output/{행사명}/reports/deployment-guide.md`(단계별 현장 배포 가이드)
- **MUST DO**: FR-01~FR-04, R-02, R-03 7개 항목 모두 판정. FAIL 항목에 구체적 수정 권고 포함. 배포 가이드는 비전공자 기준으로 작성
- **MUST NOT DO**: GAS 코드 직접 수정 금지 (수정 필요 시 권고만)
- **CONTEXT**: GAS 스크립트 경로 `output/{행사명}/scripts/`, 설계 문서 경로 `output/{행사명}/design/`

### Phase 5: 결과 패키징 및 사용자 안내

모든 Phase 완료 후 사용자에게 최종 산출물을 요약하여 안내:

**생성 완료 파일 목록**
```
output/{행사명}/
├── design/
│   ├── sheets-schema.md       ← Sheets 탭 구조 및 컬럼 정의
│   └── flow-diagram.md        ← QR→Forms→Sheet E2E 흐름 설계
├── scripts/
│   ├── qr-builder.gs          ← QR 코드 생성 GAS 스크립트
│   ├── attendance-tracker.gs  ← 출석 집계·중복 처리 GAS 스크립트
│   └── report-generator.gs   ← 요약·대시보드 GAS 스크립트
└── reports/
    ├── verification-report.md ← E2E 검증 결과 (7개 체크리스트)
    └── deployment-guide.md   ← 비전공자용 현장 배포 가이드
```

**다음 단계 안내**
1. `output/{행사명}/reports/deployment-guide.md`를 열어 현장 배포 절차 확인
2. GAS 스크립트(`scripts/*.gs`)를 Google Sheets Apps Script 편집기에 붙여넣기
3. verification-report.md의 FAIL 항목이 있는 경우 수정 권고 사항 반영

## 완료 조건

- [ ] `output/{행사명}/design/sheets-schema.md` 생성 완료
- [ ] `output/{행사명}/design/flow-diagram.md` 생성 완료
- [ ] `output/{행사명}/scripts/qr-builder.gs` 생성 완료
- [ ] `output/{행사명}/scripts/attendance-tracker.gs` 생성 완료
- [ ] `output/{행사명}/scripts/report-generator.gs` 생성 완료
- [ ] `output/{행사명}/reports/verification-report.md` 생성 완료 (7항목 모두 판정)
- [ ] `output/{행사명}/reports/deployment-guide.md` 생성 완료

## 상태 정리

완료 후 AGENTS.md의 `create-attendance: Done` 기록 확인.
임시 생성 파일이 있으면 삭제.
