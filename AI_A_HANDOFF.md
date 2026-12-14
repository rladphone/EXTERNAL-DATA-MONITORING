# AI A → AI B 인수인계 문서

## 1. 목표
Open-Meteo 날씨 API 응답을 검증하고, 정상 응답만 화면과 localStorage에 저장하도록 개선한다.

## 2. 현재 상태
- 저장소: rladphone/EXTERNAL-DATA-MONITORING
- 원본 파일: weather_monitor.html
- 작업 브랜치: ai-a-api-validation
- 원본 기준 브랜치: main
- AI A가 수정한 파일: weather_monitor.html
- 마지막 AI A 커밋: dad237d811a642fa1fea21af5c20fd2bc1d99c13
- 현재 작업: 응답 검증, 저장 데이터 검증, 오류 처리, 콘솔용 검증 테스트 함수 추가
- 아직 하지 않은 일: 브라우저에서 테스트 함수 실행, 실제 API 성공/실패 상황 테스트, 최종 결과 판정

## 3. 실행 방법
- 저장소의 ai-a-api-validation 브랜치에서 weather_monitor.html을 브라우저로 연다.
- 개발자 도구 Console에서 runValidationTests()를 실행한다.
- 실제 API 조회 버튼, 새로고침, JSON 다운로드도 확인한다.
- 외부 API가 일시적으로 실패할 수 있으므로 API 실패와 코드 오류를 구분한다.

## 4. 검사 기준
AI A와 AI B 모두 AI_A_TEST_PLAN.md의 T01~T10을 동일하게 사용한다.
콘솔 테스트 결과와 실제 브라우저 수동 테스트 결과를 따로 기록한다.

## 5. 남은 문제
- AI A는 실제 브라우저에서 테스트를 실행하지 않았다.
- 실제 API 응답 및 브라우저 localStorage 동작을 검증해야 한다.
- 테스트 함수의 결과가 모두 통과하는지 확인해야 한다.

## 6. 다음 작업
1. 현재 코드와 검사 계획을 확인한다.
2. runValidationTests()를 실행하고 결과를 기록한다.
3. T01~T10의 실제 동작을 확인한다.
4. 실패한 항목이 있으면 수정하고 재검사한다.
5. 최종 코드와 검사 결과를 보고서에 정리한다.

## 7. 변경 금지 범위
- 원본 main 브랜치를 수정하지 않는다.
- 조회 지역, API 제공자, API 요청 파라미터는 실험 목적 없이 변경하지 않는다.
- AI A와 AI B의 공통 검사 항목 및 통과 기준을 임의로 바꾸지 않는다.
- 기존 정상 데이터 보호 기능을 제거하지 않는다.
