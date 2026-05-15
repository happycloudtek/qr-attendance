# 팀 기획서

## 기본 정보
- 플러그인명: qr-attendance
- 목표: QR 코드 기반 출석 체크 자동화로 교육·워크샵 현장 출석 집계 오류 제거 및 집계 시간 1~2h 절감
- 대상 도메인: 교육·워크샵 운영 (비즈니스 프로세스)
- 대상 사용자: 교육·워크샵 담당 인턴 및 운영 담당자

## 핵심기능
- QR 코드 생성: Sheets 마스터 템플릿에 행사명·날짜·예상 인원 입력 → GAS가 고유 QR 코드 자동 생성·삽입 (Google Charts API, 실패 시 api.qrserver.com 자동 전환)
- 출석 체크 연동: 참가자 QR 스캔 → Google Forms 이름·소속 입력 → 응답 데이터 출석 집계 Sheet 실시간 자동 갱신, 중복 응답 감지·표시
- 실시간 대시보드: 출석 현황 Sheet에서 참석 인원·미참석 인원·참석률 자동 집계 및 1클릭 초기화
- 출석 요약 자동 생성: 행사 종료 후 총 참석자·참석률·소요 시간 요약 행 자동 추가, 복수 행사 누적 참석률 추이 대시보드 제공

## 사용자 플로우

### 행사 준비
- Step 1. 행사 설정: Sheets 마스터 템플릿에 행사명·날짜·예상 인원 입력
- Step 2. QR 생성: GAS 버튼 1클릭으로 고유 QR 코드 자동 생성·셀 삽입

### 행사 진행
- Step 1. QR 배포: 생성된 QR 코드를 A4 이상 크기로 출력하여 현장 배포
- Step 2. 출석 스캔: 참가자가 QR 스캔 후 Google Forms에 이름·소속 입력
- Step 3. 실시간 확인: 출석 현황 대시보드 Sheet에서 참석 인원 실시간 모니터링

### 결과 정리
- Step 1. 요약 생성: 행사 종료 후 1클릭으로 총 참석자·참석률·소요 시간 요약 자동 생성
- Step 2. 누적 조회: 복수 행사 참석률 추이 누적 대시보드에서 성과 확인

## 에이전트 구성

- architect (HIGH): GAS 코드 아키텍처 및 Sheets·Forms 연동 흐름 설계 전문가
  - sheets-designer: 행사 마스터 템플릿·출석 집계 Sheet 스키마 설계 (필드 구조, 수식 레이아웃)
  - flow-designer: QR 생성→Forms 응답→Sheet 집계 E2E 흐름 설계, 오류 처리·API 대체 전략 수립
- executor (MEDIUM): GAS 스크립트 구현 전문가
  - qr-builder: QR 코드 생성 스크립트 (Google Charts API / qrserver.com 연동, Sheets 셀 자동 삽입)
  - attendance-tracker: Forms 응답→Sheet 자동 집계, 중복 응답 감지·표시 로직
  - report-generator: 행사 종료 후 요약 행 자동 추가 + 누적 대시보드 집계 스크립트
- tester (MEDIUM): QR 스캔→Forms→Sheet E2E 테스트 및 파일럿 검증 전문가

## 공유자원

| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|-----------|
| 가이드 | combine-prompt | C:\Users\hiond\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | call-subagent | C:\Users\hiond\plugins\dmap\resources\guides\call-subagent.md |
| 템플릿 | develop | C:\Users\hiond\plugins\dmap\resources\templates\general\develop.md |
| 샘플 | README | C:\Users\hiond\plugins\dmap\resources\samples\plugin\README.md |
