# CLAUDE.md

## 하네스: OS Monitor

**목표:** Kubernetes 클러스터의 Base OS 상태를 수집·저장·분석·예측·시각화하는 통합 모니터링 플랫폼

**트리거:** Linux 모니터링, OS 수집, 리포트 생성, 위기 감지, 예측 분석, 대시보드 구축, CLI 구현, QA 검증, 컨테이너 빌드, CI/CD 파이프라인, GitOps 배포 등 모니터링 시스템 관련 작업 요청 시 `os-monitor` 스킬을 사용하라. 단순 개념 질문은 직접 응답 가능.

**변경 이력:**
| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-06-20 | 초기 하네스 구성 | 전체 | K8s OS 모니터링 시스템 하네스 신규 구축 |
| 2026-06-20 | CI/CD 에이전트 4개 추가 | qa, container-builder, cicd-pipeline, gitops-manager | GitHub Actions + Harbor + ArgoCD GitOps 파이프라인 구성 |
| 2026-06-20 | 스킬 4개 추가 | qa-testing, dockerfile-builder, github-actions, argocd-gitops | CI/CD 파이프라인 스킬 완성 |
| 2026-06-20 | 오케스트레이터 Phase 9-12 추가 | k8s-os-monitor/SKILL.md | QA·컨테이너·CI/CD·GitOps Phase 추가 |
| 2026-07-17 | 트리거를 'K8s 모니터링'에서 'Linux 모니터링'으로 변경, 목표에서 'K8s' 문구 제거 | 하네스 트리거 범위 | OS/Linux 모니터링으로 스코프 축소 |
| 2026-07-17 | K8s 상태 모니터링 기능 완전 제거, OS Monitor로 개명 | 전체 | Base OS 모니터링 전용으로 스코프 확정 |
| 2026-07-17 | 오케스트레이터 스킬 디렉토리 `k8s-os-monitor` → `os-monitor` 리네임, 배포 리소스명(k8s-monitor-*) → os-monitor-* 통일 | 스킬 디렉토리, deploy/, CI/CD | 제품명 개명을 코드·배포 리소스 전반까지 일관 적용 |


<!-- ai-standard:2026-12-22 -->
## 공통 개발 표준 및 후속 작업 (2026-12-22)

경로는 /ai/seongnam이다. 과거 문서의 초기화·배포 절차와 차이가 있으면 아래 내용을 신규 개발 목표로 삼되 기존 운영 설정은 유지한다. 상세 기준은 /ai/DEVELOPMENT-STANDARD.md, 조사 근거는 /ai/PROJECT-GAP-ANALYSIS.md를 참조한다.

- 개발 파일은 /ai 아래 해당 프로젝트의 기존 경로에서 관리한다. 별칭·remote를 대조해 중복 체크아웃을 만들지 않는다.
- Kubernetes 배포 단위에 Helm Chart와 환경별 values를 제공한다. 추가 구성과 일반 앱은 Argo CD로 관리하고 Chart·values·Application·ApplicationSet 등 배포 원본은 Gitea에서 버전 관리한다.
- 접근이 제한된 초기 설정 환경에서만 신규 로컬 관리자를 공통 초기 정책에 따라 생성한다. 기존 계정·비밀번호를 재설정하지 않는다. 최초 로그인 시 변경을 강제하고 완료 전 일반 화면 및 업무 API를 서버에서 차단한다. 외부 IdP 전용 서비스에 별도 로컬 계정을 만들지 않는다.
- 웹은 /ai/web-standard의 메뉴·로그인·로그아웃·계정 관리·비밀번호 변경·테마를 재사용한다. 공통 기능을 개별 구현하거나 생성물을 직접 수정하지 않는다.
- 실제 인증정보는 문서·소스·로그·values에 남기지 않는다. 기존 이력과 보안 제약을 유지한다. 이 표준은 배포나 계정 변경의 실행 승인이 아니다.

### 현재 구현과 미완료 작업

클러스터 노드의 기반 OS 관측 — OS 지표 수집·분석·예측, 대시보드 및 이벤트 조회. 초기 OS 수집 이후 SSH 의존 제거·Prometheus 지표 보완·좀비 프로세스 0 처리 수정.

Helm 미적용 · Argo CD 자동 동기화 · Gitea 미적용 · 최초 로그인 변경 강제 구현 · Web Standard 적용 완료

- [ ] 수집기·API·대시보드 설정을 분리하고 변경 전 로그·지표 조회 차단과 0·결측값 구분을 회귀 검사한다.
- [x] 신규 로컬 계정의 변경 의무, 변경 전 접근 차단, 변경 후 재로그인을 격리 환경에서 검증했다.
- [ ] deploy/helm에서 앱 차트를 완성하고 환경별 렌더 결과와 기존 배포의 동등성을 검사한다.
- [ ] 승인된 Gitea에 배포 원본을 버전 관리하고 deploy/argocd의 소스·revision·values를 연결해 렌더 및 동기화 차이를 검증한다.
- [ ] 공통 UI 갱신 후 계정·페이지 권한 및 테마 회귀를 확인한다.
<!-- /ai-standard -->
