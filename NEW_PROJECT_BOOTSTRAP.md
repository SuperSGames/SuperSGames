# 새 게임 프로젝트 시작 규칙

## 공통 작업 기준

[AGENTS.md](AGENTS.md)의 최신 원본 확인·최소 변경·작업 범위 규칙을 따른다. 새 프로젝트에 기존 원본이 없으면 새로 제작하는 것은 정상이며, 웹·스토어가 아직 존재하지 않아도 구현을 중단하지 않는다.

**게임 프로젝트 생성·수정만 요청받았을 때는 MD·README·AGENTS 등의 문서를 자동 복사·생성·갱신하지 않는다.** 아래 목록은 사용자가 **문서 초기화 자체를 명시적으로 요청한 경우에만** 참고한다.

## 문서 초기화를 명시적으로 요청했을 때만 복사할 파일

- `PROJECT_TEMPLATES/MS_STORE_SUBMISSION.md` → 새 저장소 루트 `MS_STORE_SUBMISSION.md`
- `PROJECT_TEMPLATES/AGENTS_MS_STORE_SECTION.md` → 새 저장소 `AGENTS.md` 끝에 추가
- 아트 규칙은 중앙 UI 관련 절 링크를 추가하고 전체 템플릿 복제는 피한다.
- **새 게임 루트 `UI.md`는 이 저장소의 경량 [UI.md](UI.md)를 복사**하고, 상세 규칙은 중앙 `PROJECT_TEMPLATES/UI.md` 링크에서 읽는다. 47KB 전문을 프로젝트마다 복제하지 않는다.

## 기존 저장소 참고 (전체 목록과 활성 여부는 PROJECT_HANDOFF.md 및 실제 저장소에서 확인)

- `SuperSGames/bubble`
- `SuperSGames/sword`
- `SuperSGames/dig`
- `SuperSGames/defense` (보관/비활성: 사용자 명시 재개 시만 수정)
- `SuperSGames/sokoban`
- `SuperSGames/husband`

## 새 프로젝트 순서

1. 요청 범위의 게임 구현과 관련 UI·입력·저장을 제작·검증한다. 공통 화면·원화 기준은 [UI.md](PROJECT_TEMPLATES/UI.md)를 참고한다.
2. 웹 배포가 요청 범위에 있으면 [Cloudflare 절차](CLOUDFLARE_DEPLOYMENT.md)를 적용한다. 실제 연결·권한이 없으면 안전한 구현과 검사까지 진행한다.
3. Toss/MS 출시 작업을 요청받은 경우에만 해당 플랫폼 절차를 적용하고, 두 플랫폼의 소스·설정·패키지를 분리한다. 일반 게임 제작을 MSIX·AIT 제작, 콘솔 등록 및 심사 제출 완료 조건으로 묶지 않는다.
4. Microsoft 심사용은 [MS 제출 절차](PROJECT_TEMPLATES/MS_STORE_SUBMISSION.md)의 관련 절, 토스용은 [AIT 절차](PROJECT_TEMPLATES/TOSS_AUTOMATION.md)의 관련 절을 따른다.

## 토스 AIT 제작 규칙 — 문서 자동 설치 금지 (2026-11-08)

새 게임을 만드는 것만으로 토스 제작 MD를 설치하지 않는다. 토스 기능은 실제 빌드에 필요한 내용을 확인하고, **문서 추가는 사용자의 명시적 문서 요청 시에만** 한다.

1. 중앙 `PROJECT_TEMPLATES/TOSS_AUTOMATION.md`를 확인한다: https://github.com/SuperSGames/SuperSGames/blob/main/PROJECT_TEMPLATES/TOSS_AUTOMATION.md
2. 사용자가 문서 생성 자체를 요청한 경우에만 `TOSS_AUTOMATION.md`를 만들고 필요한 링크·경로를 적는다.
3. “토스용 만들어줘”라고 하면 최신 버전·기존 설정을 확인해 실제 AIT 작업에 필요한 절차만 수행한다. **이 요청은 `AGENTS.md`를 수정하라는 뜻이 아니다.**
4. 앱별 `appName`, 광고 ID, 인앱결제 SKU/가격/검증 서버, 게임센터 랭킹, 프로모션 TEST/운영 코드 및 검토 상태는 절대 다른 게임에서 복사하지 않는다. 실제 키는 안전한 Secrets에만 보관한다.
5. 테스트/운영 AIT를 명시적으로 나누고, 미확인 필수 값이 있는 운영 빌드는 차단한다. 콘솔 승인, 업로드, QR 실기기 테스트 및 출시를 검증 없이 완료했다고 주장하지 않는다.
6. 게임 UI·저장 데이터·Microsoft 빌드를 보호하고 결과물 `.ait`를 사용자에게 실제 다운로드 링크로 준다. 


## 신규 게임 UI 규칙 적용 — UI.md 자동 생성 금지 (2026-11-13)

- **새 게임에도 공통 UI 규칙은 적용하되**, `UI.md`를 자동 복사하거나 새로 만들지 않는다. 상세 규칙은 중앙 [PROJECT_TEMPLATES/UI.md](PROJECT_TEMPLATES/UI.md)를 필요할 때 참조한다.
- `AGENTS.md`에 규칙을 추가하는 것은 **사용자가 지침 파일 편집을 요청한 경우에만** 한다.
- 새 게임 생성 완료 조건은 요청한 게임의 실제 동작 및 검증이다. MD 존재 여부를 필수 완료 조건으로 삼지 않는다.
- 기존 저장소 하위 게임 폴더라도 **사용자 요청 없이는** `UI.md`나 상위 `AGENTS.md`를 복사·수정하지 않는다.
- 사용자가 GitHub에서 빈 저장소를 만들었더라도 첫 작업 시 문서를 자동 설치하지 않는다. 게임 구현에 필요한 코드만 만든다.


## 신규 프로젝트 버튼 상태 원화 검수 (문서 자동 설치 금지)

- 새 게임 생성 시 필요한 범위에서 중앙 `PROJECT_TEMPLATES/UI.md`의 원화 기준을 참조한다. **`UI.md` 설치는 사용자가 문서 작업을 명시적으로 요청한 경우에만** 수행한다.
- 신규 클릭 버튼의 normal/pressed 원화 및 필요한 상태를 구현하고 승인된 기존 상태 표현과 명시 요청 예외를 보존한다. AGENTS.md 자동 갱신은 하지 않는다.
- 신규 전체 UI 제작에서는 실제 버튼 목록과 필요한 상태를 확인한다. 부분 수정에는 대상 요소만 확인한다. 요청 범위의 필요한 버튼과 상태를 검사하고 미완료 단계는 구분해 보고한다.
- 그림은 한 셀에 한 UI 원화의 한 상태만, RGBA 완전 투명, 정확한 크기, 셀 경계 2px alpha=0, 겹침 없이 검사한다. 수치·문구·알림은 코드 레이어로 분리한다.
- 새 프로젝트에 MD 자동 설치·커밋을 요구하지 않는다. 문서 생성을 명시적으로 요청받았을 때만 해당 문서 복사·검증을 수행한다.


## 신규 게임 Cloudflare 배포 규칙 — MD 자동 설치 금지

- 기존 Worker 배포 경로는 실제 설정으로 확인한다. `CLOUDFLARE_DEPLOYMENT.md` 복사와 `AGENTS.md` 편집은 **사용자가 문서 생성을 명시적으로 요청했을 때만** 한다.
- 공식 Worker 이름/URL, GitHub main 연동, 실제 빌드/배포 명령, 입력·출력 폴더는 프로젝트별 확인한다. 연결되지 않았다면 설정 필요를 명확히 표시한다.
- 게임 수정은 Git 저장만이 아닌 Cloudflare 배포 성공 + 공개 웹의 실제 새 내용 확인까지 기본 완료 조건으로 삼는다. 인증이 정말 필요한 경우에만 최소 1회 조치를 요청한다.
