# 토스 AIT 제작

토스 요청에만 적용. 기본 요청은 AIT 제작이며 콘솔 제출·승인·출시와 별개. [공통 작업 기준](../AGENTS.md).

## 실제 설정 확인

- 최신 Git/토스 전용 웹(/toss)/마지막 AIT, 실제 빌드 경로·SDK·appName·앱스킴, 테스트/운영 설정, 사업자·등급·정산·검토 상태.
- 광고 그룹 ID/보상 이벤트, SKU·가격·지급량·HTTPS 주문 검증 서버, Game 리더보드 등록/점수, 프로모션 미션·금액·기간·일일 한도·TEST_/운영 코드·승인 상태. 미사용 항목 제외, 누락 필수값만 질문.
- 다른 게임의 앱 ID·광고·SKU·가격·재화·랭킹·프로모션 코드·승인·저장 키·UI 복제 금지. MS용 소스/패키지 보존. 운영 비밀은 안전한 Secrets/콘솔만.

## 연결 및 검증

- 기존 WebView 직접 실행 구조 보존, iframe으로 SDK/입력/저장 깨짐 방지. 공식 API·SDK 지원 버전은 작업 때 최신 공식 문서 확인.
- 광고 로드/표시/실제 보상 이벤트 구분. 실제 획득 시만 한 번 지급, 취소·오류·미시청 제외. 테스트/운영 광고 ID 분리.
- IAP: 실제 SKU·가격·재화 일치, 서버 주문 검증 및 중복 지급 방지 후 지급. 미완료 주문 복구·환불·재설치·재시도 확인. 운영 검증 서버 없으면 가짜 성공 금지.
- 랭킹: Game.setLeaderboardScore / Game.openLeaderboard 등 공식 지원 API, 실제 등록·제출 성공·실패/재시도 확인.
- 프로모션: SDK 3.x Promotion.grantReward({promotionCode, amount}) 및 isSupported는 과거 확인 기준(현재 지원 재확인). TEST_는 테스트, 승인된 앱별 운영 코드만 실제 지급. 성공 응답 키/실패/보류 구분. 일일 한도·Asia/Seoul 자정·1인 1회·중복 진입/재시도 보호. 클라이언트 저장만으로 고가치 중복 지급 방지 보장 금지.
- 프로모션 정책: 게임 결과(점수/승패/등수) 및 확률형/랜덤 포인트 지급 금지라는 기존 확인 기준을 유지하고 최신 정책 재확인. 참여 미션도 실제 등록 조건·사전 검토/승인 확인 후 활성화. TEST 호출 성공≠운영 승인≠출시.
- JS/빌드 로그/AIT ZIP 무결성, 화면·터치·팝업·복귀·새로고침·기존 세이브, 광고 지급·IAP 중복·랭킹·프로모션 제한과 TEST 호출 검증. 실제 기기 QR/테스트 스킴은 별도 확인.
- 테스트/운영 AIT 파일명 분리 및 실제 생성 파일 다운로드 제공. 필수 운영 설정 미확인 시 운영 빌드 차단, 가능한 테스트본 제공 및 부족한 값 안내. 사용자 요청 없는 심사 제출/운영 전환/결제/비즈월렛 조작 금지.

## 공식 참고

- https://developers-apps-in-toss.toss.im/
- https://developers-apps-in-toss.toss.im/guide/marketing/promotion
- https://developers-apps-in-toss.toss.im/documentation/sdk/domains-api/promotion/promotion.grantreward
- https://developers-apps-in-toss.toss.im/documentation/sdk/domains-api/game
- https://developers-apps-in-toss.toss.im/documentation/sdk/domains-api/ads
- https://developers-apps-in-toss.toss.im/documentation/sdk/domains-api/iap
- https://developers-apps-in-toss.toss.im/guide/operation/toss
- https://developers-apps-in-toss.toss.im/checklist/app-game

기존 상세 절차: [정리 전 원문](https://github.com/SuperSGames/SuperSGames/blob/e7f811691f842619a073c9b5f96c91c287c3c06d/PROJECT_TEMPLATES/TOSS_AUTOMATION.md).
