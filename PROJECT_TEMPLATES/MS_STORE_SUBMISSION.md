# Microsoft Store 제출

MS 요청에만 적용. [공통 작업 기준](../AGENTS.md). 현재 콘솔 및 실제 패키지 기준으로 확인.

- Toss와 MS의 소스/주소/manifest/아이콘/패키지 분리. MS 심사용은 유료 결제·광고·광고 보상/단서·랭킹 버튼/아이콘 제외, 무료 기본 게임 유지. Toss 수익 기능 보존.
- HTTPS 심사용 웹: 첫 화면/조작/새로고침/주요 메뉴/게임명·manifest 일치/제외 기능 잔존 검사.
- Partner Center Product identity의 Package/Identity/Name, Publisher, PublisherDisplayName, 예약 제품명을 정확히 사용. PWABuilder에 MS 주소와 해당 값 입력, 기존 업로드보다 높은 버전.
- 기본 검증된 .msixbundle 1개. Classic은 실제 구형 호환 요구 시만. Identity·버전·아키텍처 중복 검사. 사용자 승인 없는 기존 패키지 삭제 금지.
- 실제 번들/내부 APPX 압축 무결성, Identity/Publisher/Version/DisplayName/TargetDeviceFamily/Edge 런타임 의존성/아이콘·리소스/app-fallback-url 또는 시작 주소 검사. MS 웹 주소 불일치 시 업로드 금지. 웹 테스트≠설치 테스트.
- Partner Center Packages: 업로드→분석→Validated 및 Windows Desktop→Complete. 빨간 validation error는 원인 수정 후 재검증, Retry 반복 금지. 노란 runFullTrust 경고는 빨간 오류와 다름. 승인된 삭제는 Save 확정.
- Pricing and availability / Properties / Age ratings / Packages / Store listings / Submission options 모두 Complete 확인. Windows PC만 대상이면 Xbox Creators Program 임의 시작 금지.
- 최종 Submit for certification은 사용자 PC Chrome에서 승인 후 진행. In certification 확인, 심사 중 Cancel certification 금지. Pre-processing→Certification→Publishing 확인, 실패 시 실제 인증 보고서 기준 수정.

기존 상세 절차: [정리 전 원문](https://github.com/SuperSGames/SuperSGames/blob/e7f811691f842619a073c9b5f96c91c287c3c06d/PROJECT_TEMPLATES/MS_STORE_SUBMISSION.md).
