---
name: help
description: qr-attendance 플러그인 사용 안내 (명령 목록·자동 라우팅·Quick 가이드)
type: help
user-invocable: true
---

# Help

[HELP 활성화]

## 목표

qr-attendance 플러그인 사용 방법을 안내함.

## 활성화 조건

사용자가 `/qr-attendance:help` 호출 시 또는 "qr-attendance 도움말", "qr-attendance 뭘 할 수 있어" 키워드 감지 시.

## 사용 안내

**중요: 추가적인 파일 탐색이나 에이전트 위임 없이, 아래 내용을 즉시 사용자에게 출력하세요.**

### 명령어

| 명령 | 설명 |
|------|------|
| `/qr-attendance:setup` | 플러그인 초기 설정 (환경변수 등록, 구조 확인) |
| `/qr-attendance:help` | 사용 안내 (이 화면) |
| `/qr-attendance:create-attendance` | QR 출석 시스템 생성 — 설계→구현→검증→배포 가이드 |

`@{skill-name}`으로 Skill 직접 호출 가능

### 자동 라우팅 (키워드 감지)

- "qr 출석", "출석 시스템 만들어", "행사 출석 자동화" → `/qr-attendance:create-attendance`
- "qr-attendance 설치", "초기 설정" → `/qr-attendance:setup`

### Quick Guide

1. **최초 1회**: `/qr-attendance:setup` — 환경변수 설정 및 구조 확인
2. **시스템 생성**: `/qr-attendance:create-attendance` — 행사명·날짜·정원 입력 → 설계→GAS 구현→검증→배포 가이드 자동 생성

### 산출물 디렉토리 구조

```
output/{행사명}/
├── design/
│   ├── sheets-schema.md       # Sheets 탭 구조 및 컬럼 정의
│   └── flow-diagram.md        # QR→Forms→Sheet E2E 흐름 설계
├── scripts/
│   ├── qr-builder.gs          # QR 코드 생성 GAS 스크립트
│   ├── attendance-tracker.gs  # 출석 집계·중복 처리 GAS 스크립트
│   └── report-generator.gs    # 요약·대시보드 GAS 스크립트
└── reports/
    ├── verification-report.md # E2E 검증 결과 (7개 체크리스트)
    └── deployment-guide.md    # 비전공자용 현장 배포 가이드
```
