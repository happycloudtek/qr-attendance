# qr-attendance

QR 코드 기반 출석 체크 자동화 DMAP 플러그인.
Google Apps Script + Google Sheets + Google Forms를 활용하여 교육·워크샵 행사의 출석 관리를 자동화합니다.

## 주요 기능

- **QR 코드 1클릭 생성**: Google Charts API (폴백: qrserver.com)
- **출석 자동 집계**: Google Forms 응답 → Sheets 자동 갱신 (onFormSubmit 트리거)
- **중복 응답 처리**: 동일 이름 감지 → 덮어쓰기 + 색상 강조 표시
- **이름 정규화**: 공백 trim 처리로 오탐 방지
- **대시보드**: 참석자 수·참석률 실시간 집계
- **행사 요약 보고서**: 누적 현황 탭 자동 갱신
- **비전공자용 배포 가이드**: 현장에서 바로 쓸 수 있는 단계별 가이드 포함

## 빠른 시작

### 1. 초기 설정 (최초 1회)

```
/qr-attendance:setup
```

PLUGIN_DIR, DMAP_PLUGIN_DIR 환경변수를 등록하고 플러그인 구조를 확인합니다.

### 2. QR 출석 시스템 생성

```
/qr-attendance:create-attendance
```

행사명·날짜·인원을 입력하면 다음 단계가 자동으로 진행됩니다:

| 단계 | 에이전트 | 산출물 |
|------|----------|--------|
| 1. Sheets 설계 | architect (sheets-designer) | `design/sheets-schema.md` |
| 2. 흐름 설계 | architect (flow-designer) | `design/flow-diagram.md` |
| 3. GAS 구현 | executor | `scripts/*.gs` (3종) |
| 4. 검증 + 가이드 | tester | `reports/verification-report.md`, `reports/deployment-guide.md` |

### 3. 도움말

```
/qr-attendance:help
```

## 산출물 구조

```
output/{행사명}/
├── design/
│   ├── sheets-schema.md       # Sheets 탭 구조 및 컬럼 정의
│   └── flow-diagram.md        # QR→Forms→Sheet E2E 흐름 설계
├── scripts/
│   ├── qr-builder.gs          # QR 코드 생성
│   ├── attendance-tracker.gs  # 출석 집계·중복 처리
│   └── report-generator.gs    # 요약·대시보드
└── reports/
    ├── verification-report.md # E2E 검증 결과 (7개 체크리스트)
    └── deployment-guide.md    # 비전공자용 현장 배포 가이드
```

## 에이전트 구성

| 에이전트 | 역할 | Tier |
|----------|------|------|
| **architect** (김도윤) | Sheets 스키마 + E2E 흐름 설계 | HIGH |
| **executor** (박지원) | GAS 스크립트 3종 구현 | MEDIUM |
| **tester** (이서연) | 검증 보고서 + 배포 가이드 작성 | MEDIUM |

## 전제 조건

- Google 계정 (Sheets, Forms 접근 권한)
- DMAP 플러그인 설치 (`DMAP_PLUGIN_DIR` 경로 필요)
- 외부 라이브러리 불필요 (GAS 빌트인 기능만 사용)

## 라이선스

MIT
