# AGENTS.md — qr-attendance 플러그인

## 플러그인 정보

| 항목 | 값 |
|------|----|
| 플러그인명 | qr-attendance |
| 버전 | 1.0.0 |
| 설명 | QR 코드 기반 출석 체크 자동화 플러그인 (Google Apps Script + Sheets + Forms) |

## 환경변수

- AI_RUNTIME: Claude Code
- DMAP_PLUGIN_DIR: C:\Users\hiond\plugins\dmap
- PLUGIN_DIR: C:\Users\hiond\workspace\qr
- PLUGIN_NAME: qr-attendance

## 에이전트 목록

| 에이전트 | FQN | Tier | 역할 |
|----------|-----|------|------|
| architect | `qr-attendance:architect:architect` | HIGH | Sheets 스키마 및 E2E 흐름 설계 |
| executor | `qr-attendance:executor:executor` | MEDIUM | GAS 스크립트 3종 구현 |
| tester | `qr-attendance:tester:tester` | MEDIUM | E2E 검증 및 배포 가이드 작성 |

## 스킬 목록

| 스킬 | 명령 | 유형 | 설명 |
|------|------|------|------|
| setup | `/qr-attendance:setup` | Setup | 초기 환경변수 등록 및 구조 확인 |
| help | `/qr-attendance:help` | Help | 사용 안내 출력 |
| create-attendance | `/qr-attendance:create-attendance` | Orchestrator | QR 출석 시스템 end-to-end 생성 |

## 워크플로우 진행상황

<!-- 런타임이 스킬 실행 시 아래에 진행상황을 기록합니다 -->
