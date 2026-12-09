# Cloudflare 테스트웹 배포

공통 절차: [AGENTS.md](AGENTS.md). 게임 배포 요청 범위에 적용.

1. 실제 최신 저장소·브랜치·배포 URL·Worker명·Wrangler 설정·입출력 경로·Build/Deploy 명령·Git 연동/production 브랜치를 확인한다.
2. 기존 GitHub→Workers Builds 자동배포 우선. 연동을 추측하거나 중복 Actions/토큰/다른 Worker를 만들지 않는다.
3. 변경 소스가 실제 출력물에 포함되는지 확인. 문법·참조 에셋·동작 검사 및 기존 빌드. 해당 브랜치 커밋 SHA 기록.
4. 실제 Worker Builds/Deployments 성공과 연결 SHA 확인. 고정 공개 URL에서 변경 화면·에셋·동작 확인. HTTP 200만으로 새 배포라고 판단하지 않는다.
5. 문제별 점검: Git만 변경→연동/브랜치/트리거/경로 필터; 빌드 실패→로그/입출력/의존성; 배포 실패→Worker/권한/설정; 구버전→배포 SHA·CDN/브라우저/Service Worker 캐시(고유 쿼리); 게임 오류→JS/입력/초기화/네트워크. 저장 초기화 금지.
6. 저장소·브랜치/SHA·빌드·Worker 배포·실웹 변경·공식 URL·미검증 항목을 구분해 보고한다. 연결/권한 없으면 해당 단계만 미확인, 필요한 인증 조치 최소 안내.

기존 정적 HTML/Worker JS/토스·MS 분리 구조 유지. 공식 참고: https://developers.cloudflare.com/workers/ci-cd/builds/ 및 https://developers.cloudflare.com/workers/ci-cd/builds/configuration/ .
