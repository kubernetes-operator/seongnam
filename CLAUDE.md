# seongnam

@AGENTS.md

공통 규칙: `/ai/CLAUDE.md`(자동 적용) · 현재 상태: [docs/STATUS.md](docs/STATUS.md)

## 빠른 명령
- 검증: `make test-unit`
- 표준 검사: `/ai/scripts/hub check seongnam`

## 하네스: OS Monitor

**목표:** Kubernetes 클러스터의 Base OS 상태를 수집·저장·분석·예측·시각화하는 통합 모니터링 플랫폼

**트리거:** Linux 모니터링, OS 수집, 리포트 생성, 위기 감지, 예측 분석, 대시보드 구축, CLI 구현, QA 검증, 컨테이너 빌드, CI/CD 파이프라인, GitOps 배포 등 모니터링 시스템 관련 작업 요청 시 `os-monitor` 스킬을 사용하라. 단순 개념 질문은 직접 응답 가능.

- 오케스트레이터 Phase 11(GitHub Actions)은 이력이다. 현재 CI는 없으며 빌드는 `scripts/build-push-images.sh`, 검증은 qa 에이전트, 배포는 사용자 승인 후 main 반영(Argo CD 동기화)이다. 플러그인 활성화는 `.claude/settings.json`(harness).

**변경 이력:**
| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-06-20 | 초기 하네스 구성 | 전체 | K8s OS 모니터링 시스템 하네스 신규 구축 |
| 2026-06-20 | CI/CD 에이전트 4개 추가 | qa, container-builder, cicd-pipeline, gitops-manager | GitHub Actions + Harbor + ArgoCD GitOps 파이프라인 구성 (GitHub Actions·Harbor는 이력 — 현재 CI 없음, 레지스트리 registry.local.cloud:5000) |
| 2026-06-20 | 스킬 4개 추가 | qa-testing, dockerfile-builder, github-actions, argocd-gitops | CI/CD 파이프라인 스킬 완성 |
| 2026-06-20 | 오케스트레이터 Phase 9-12 추가 | k8s-os-monitor/SKILL.md | QA·컨테이너·CI/CD·GitOps Phase 추가 |
| 2026-07-17 | 트리거를 'K8s 모니터링'에서 'Linux 모니터링'으로 변경, 목표에서 'K8s' 문구 제거 | 하네스 트리거 범위 | OS/Linux 모니터링으로 스코프 축소 |
| 2026-07-17 | K8s 상태 모니터링 기능 완전 제거, OS Monitor로 개명 | 전체 | Base OS 모니터링 전용으로 스코프 확정 |
| 2026-07-17 | 오케스트레이터 스킬 디렉토리 `k8s-os-monitor` → `os-monitor` 리네임, 배포 리소스명(k8s-monitor-*) → os-monitor-* 통일 | 스킬 디렉토리, deploy/, CI/CD | 제품명 개명을 코드·배포 리소스 전반까지 일관 적용 |
| 2026-12-30 | /ai 공통 표준 정규화 + 낡은 내용 정정(Harbor→registry.local.cloud:5000, GitHub Actions→현재 CI 없음, 롤백·main push·:latest 지시를 승인 게이트·sha12로) | AGENTS/CLAUDE/STATUS, 겹치는 에이전트·스킬 8개, os-monitor 스킬 | 공통 표준 이행, 사실과 다른 서술 제거 |
