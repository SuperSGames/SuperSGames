# 공통 UI·원화 정본

사용자 승인 게임별 예외·규격 우선. 작업 범위와 저장 절차는 [AGENTS.md](../AGENTS.md).

- 기본 논리 화면 414×896, 최상위 컨테이너만 균일 축소 s=min(1, viewportWidth/414, viewportHeight/896). 내부 요소별 확대·찌그러짐 금지. 기존 좌표, 펀치홀/하단바, 터치 원점 및 상태 보존. 회전·resize·pageshow·웹뷰 복귀·터치 캔슬 점검.
- **SVG 신규 그림 제작 전면 금지**(inline/path·라이브러리·PNG 변환 우회 포함). CSS/Canvas 기하 도형·그라디언트·이모지 조립으로 원화 대체 금지. 실제 그려진 PNG/WebP 사용. HTML/CSS/Canvas는 레이아웃·문자·입력·기존 기능 용도. 문서 정리를 이유로 정상 코드 삭제 금지.
- 신규 클릭 버튼 normal/pressed 별도 래스터 기본. 탭 normal/pressed/selected(필요시 selected_pressed), 스위치 ON/OFF 각각 normal/pressed. 필요시 disabled/locked. 기존 승인 표현 및 사용자 지정 공용판 예외 유지. 같은 앵커/크기/터치 영역, 눌림 깊이·광원 구분. 기능별 이벤트·취소·복귀 독립, 중복 지급 방지. 비클릭 장식 1원화.
- 가변 숫자·문구·가격·HP/게이지·상태·알림/NEW/체크는 코드 레이어. 고정 로고·명시 승인 글자 예외. 배경→창/판→슬롯→버튼판→고정 아이콘→텍스트→상태/FX 분리. 공용 빈 버튼판 재사용 가능. 없는 버튼 임의 추가 금지, 비율 억지 변형 금지.
- **격자 실픽셀:** R행×C열, 기본 256×256px(요청 우선), 전체 (C×셀너비)×(R×셀높이), PNG RGBA. 한 셀 한 원화/상태, 완전 투명 배경, 모든 셀 외곽 2px alpha=0. 그림자/효과 포함 침범·겹침·잘림·격자선·잔여 픽셀 금지. 생성 결과를 그대로 믿지 말고 검사·재배치·정규화. 실패 시 완료 처리 금지. 별도 요청 없으면 최종 시트 한 장.
- 원화·이벤트·표시 조건·입력·잘림·픽셀·선명도와 실제 연결 검수. 전체 UI 제작은 필요한 버튼/상태 목록 확인, 부분 수정은 해당 요소만.

과거 UI v4 전문(역사 자료): [아카이브 원본](https://github.com/SuperSGames/SuperSGames/blob/e7f811691f842619a073c9b5f96c91c287c3c06d/PROJECT_TEMPLATES/archive/UI_v4_full_before_context_cleanup_2026-11-15.md). 정리 전 현행 규칙: [정리 전 원문](https://github.com/SuperSGames/SuperSGames/blob/e7f811691f842619a073c9b5f96c91c287c3c06d/PROJECT_TEMPLATES/UI.md).
