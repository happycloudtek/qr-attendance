---
name: setup
description: qr-attendance 플러그인 초기 설정 (PLUGIN_DIR·DMAP_PLUGIN_DIR 등록, 환경변수 저장)
type: setup
user-invocable: true
---

# Setup

[SETUP 활성화]

## 목표

qr-attendance 플러그인의 운영 환경변수를 설정하고 AGENTS.md에 저장함.
외부 의존성이 없으므로(gateway/install.yaml 참조) 환경변수 셋팅과 경로 확인만 수행함.

## 활성화 조건

사용자가 `/qr-attendance:setup` 호출 시 또는 "qr-attendance 설치/설정" 키워드 감지 시.

## 작업 환경 변수 로드

AGENTS.md 파일에서 `## 환경변수` 섹션의 환경변수 로딩. 로딩 실패 시에도 계속 진행

## 진행상황 업데이트 및 재개

`{PLUGIN_DIR}/AGENTS.md`에 각 Phase 완료 시 `setup: {완료된 Phase}` 형식으로 저장. 최종 완료 시 'Done'으로 표기.
```
## 워크플로우 진행상황
- setup: Phase1
```
진행상황 정보가 있는 경우 마지막 완료 단계 이후부터 자동 재개

## 워크플로우

### Phase 0: 환경변수 셋팅

- 현재 디렉토리 확인
  사용자에게 AskUserQuestion으로 현재 디렉토리가 qr-attendance 플러그인 루트(qr/)인지 물어봄.
  아닌 경우 플러그인 루트로 이동 후 다시 수행하라고 안내하고 종료.
  사용자가 'YES'로 답한 경우 현재 디렉토리 경로를 변수 `{PLUGIN_DIR}`에 셋팅.

- DMAP 플러그인 디렉토리 경로 설정
  `{PLUGIN_DIR}/AGENTS.md` 파일에 `{DMAP_PLUGIN_DIR}` 변수가 설정되어 있는지 확인.
  미설정 시 사용자에게 DMAP 플러그인 디렉토리 경로를 입력받음(경로명은 `~/path1/path2` 형식으로 안내).

- AGENTS.md에 환경변수 저장
  ```
  ## 환경변수
  - AI_RUNTIME: 현재 구동 중인 런타임(Claude Code, Cursor, Antigravity, Codex 등)
  - PLUGIN_NAME: qr-attendance
  - PLUGIN_DIR: `{PLUGIN_DIR}`
  - DMAP_PLUGIN_DIR: `{DMAP_PLUGIN_DIR}`
  ```

- AI Runtime이 Claude Code인 경우 `{PLUGIN_DIR}/CLAUDE.md` 생성 후 아래 내용 저장:
  ```
  @AGENTS.md
  ```

- 플러그인 구조 확인
  아래 필수 디렉토리·파일이 존재하는지 확인하고 결과를 사용자에게 보고:
  - `agents/architect/`, `agents/executor/`, `agents/tester/`
  - `gateway/runtime-mapping.yaml`, `gateway/install.yaml`
  - `resources/guides/combine-prompt.md`, `resources/guides/call-subagent.md`
  누락 항목이 있으면 develop-plugin을 재실행하라고 안내.
  `gateway/install.yaml`을 읽어 외부 의존성이 없음을 확인 후 사용자에게 안내.

### Phase 1: GAS 실행 권한 확인 안내

사용자에게 Google Apps Script 실행 권한을 확인하기 위한 IT 부서 체크리스트를 안내함:

| # | 확인 항목 | 확인 방법 |
|---|-----------|-----------|
| 1 | Google Workspace에서 GAS 스크립트 실행 허용 여부 | IT 관리자에게 조직 정책 확인 |
| 2 | 외부 URL fetch 허용 여부 (chart.googleapis.com, api.qrserver.com) | IT 방화벽 정책 확인 |
| 3 | Google Sheets/Forms 생성·편집 권한 | 사용자 계정 권한 확인 |
| 4 | Apps Script 트리거 생성 권한 (onFormSubmit) | GAS 편집기에서 직접 테스트 |
| 5 | 프로젝트 간 스크립트 공유 필요 여부 | 행사 관계자 공동 편집 필요 시 확인 |

AskUserQuestion으로 "위 체크리스트를 IT 부서와 확인하셨나요?" 물어봄.
'아니오' 응답 시 IT 부서 확인 후 재실행 권고. 계속 진행 희망 시에도 진행 가능.

### Phase 2: Google Workspace 연결 테스트 가이드

사용자에게 Google Workspace 연결 상태를 직접 테스트하는 방법을 단계별로 안내함:

**Step 1 — Google Sheets 접근 테스트**
1. [Google Sheets](https://sheets.google.com)에 접속
2. 새 스프레드시트 생성 후 아무 데이터 입력
3. 정상 저장되면 PASS

**Step 2 — Google Apps Script 편집기 접근 테스트**
1. 생성한 스프레드시트에서 `확장 프로그램 > Apps Script` 클릭
2. 편집기가 열리면 PASS (열리지 않으면 IT 부서에 GAS 권한 요청)

**Step 3 — 외부 URL Fetch 테스트**
1. GAS 편집기에서 아래 코드 실행:
   ```javascript
   function testFetch() {
     var response = UrlFetchApp.fetch('https://api.qrserver.com/v1/create-qr-code/?size=100x100&data=test');
     Logger.log(response.getResponseCode()); // 200이면 PASS
   }
   ```
2. 실행 로그에 `200` 출력되면 PASS

**Step 4 — Google Forms 연결 테스트**
1. [Google Forms](https://forms.google.com)에서 새 양식 생성
2. 응답 탭에서 Sheets 연동 버튼 클릭 → 앞서 만든 스프레드시트 선택
3. 연동 성공 메시지 확인되면 PASS

모든 Step이 PASS이면 `/qr-attendance:create-attendance`를 실행할 준비 완료임을 사용자에게 안내.

## 완료 조건

- [ ] AGENTS.md에 `## 환경변수` 섹션 존재
- [ ] PLUGIN_DIR, DMAP_PLUGIN_DIR 값 저장 완료
- [ ] Claude Code 환경인 경우 CLAUDE.md에 `@AGENTS.md` 기록 완료
- [ ] 플러그인 필수 구조 확인 완료 (누락 없음)
- [ ] GAS 실행 권한 체크리스트 안내 완료
- [ ] Google Workspace 연결 테스트 가이드 안내 완료

## 문제 해결

| 증상 | 해결 |
|------|------|
| AGENTS.md 파일 없음 | `{PLUGIN_DIR}/AGENTS.md` 수동 생성 후 재실행 |
| combine-prompt.md 없음 | `{DMAP_PLUGIN_DIR}/resources/guides/combine-prompt.md` 복사 |
| call-subagent.md 없음 | `{DMAP_PLUGIN_DIR}/resources/guides/call-subagent.md` 복사 |
