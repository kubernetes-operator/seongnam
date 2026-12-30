# seongnam — 에이전트 규칙

공통 규칙은 `/ai/AGENTS.md`(= `/ai/CLAUDE.md`)를 따른다. 이 파일에는 이 프로젝트에만 해당하는 내용만 적는다.

- 소유/프로필: company / k8s-app
- 목적: OS Monitor — 클러스터 노드 Base OS 지표 수집·저장(TimescaleDB)·분석·예측·시각화(FastAPI, CLI, 대시보드, 리포트)

## 불변조건
- **범위는 Base OS 지표뿐이다.** Kubernetes 리소스(파드·디플로이먼트·서비스 등) 상태 모니터링은 하지 않는다(2026-07-17 스코프 확정).
- 수집은 Node Exporter(Prometheus) PromQL과 Loki(LogQL)로만 한다. **노드 SSH 접속·SSH 키 의존을 다시 만들지 않는다**(2026-11-23 제거).
- 지표의 0과 결측(null)을 구분한다(예: 좀비 프로세스 0개는 0으로 저장).
- 최초 로그인 사용자는 비밀번호 변경 전 대시보드가 변경 양식만 보이고, API는 로그·지표 조회 등 보호 API를 403으로 막는다. 기존 사용자의 비밀번호는 재설정하지 않는다. `API_KEY`는 레거시 설정이며 사용자 로그인에 쓰지 않는다.
- API와 대시보드는 함께 갱신하고, 수집기와 기존 PostgreSQL(TimescaleDB) 데이터는 유지한다.
- 공통 UI는 `/ai/web-standard`를 재사용하고 생성물을 직접 고치지 않는다.

## 작업 범위와 금지
- **배포 경로: Argo CD `os-monitor-prod`가 `main`의 `deploy/overlays/prod`를 자동 동기화(prune + selfHeal)한다.** main push는 곧 랩 배포다. `newTag` 변경은 feature 브랜치에서 하고, main 반영은 대상(클러스터·네임스페이스·이미지 태그)을 요약해 사용자 승인 후에만 한다. `kubectl apply` 직접 사용은 최초 부트스트랩 외에는 하지 않으며 그것도 랩 변경 승인 대상이다.
- **롤백**: `git revert HEAD && git push origin main`을 쓰지 않는다. revert 커밋을 feature 브랜치로 만들고 사용자 승인 후 main에 반영한다. `argocd app sync/rollback`도 랩 변경 승인 대상이다.
- **현재 CI 없음.** 이미지는 `scripts/build-push-images.sh`로 이 서버에서 빌드·푸시하고, 검증은 qa 에이전트(`make test-unit` 등)가 한다. 레지스트리는 `registry.local.cloud:5000/os-monitor/<component>`, 태그는 git sha12로 고정한다(`:latest` 금지).
- 이력(초기 범위, 현재는 대체): "GitHub Actions(ARC self-hosted runner) + Harbor(`harbor.<domain>`) CI/CD, main 머지 시 자동 빌드·태그 커밋·push" — 2026-07-24 제거, 현재는 위의 수동 빌드 + 승인 게이트로 대체. "K8s 상태 모니터링" — 2026-07-17 제거.
- 시크릿: `os-monitor-db-secret`, `os-monitor-api-secret`은 git에 없다. Sealed Secrets 봉인(`scripts/seal-secrets.sh`), kubeseal 설치, 개인키 백업, GitHub 토큰 교체는 운영자(사용자)가 직접 한다(`docs/security.md`). 봉인 결과 커밋·푸시와 컨트롤러 변경은 승인 후.
- 공용 prometheus-stack(node-exporter `--collector.processes`) 등 공용 리소스 변경은 랩 변경 승인 대상이다(`deploy/monitoring/`).
- 하네스 에이전트·스킬은 도메인 전문 에이전트로 유지한다. qa·cicd-pipeline·gitops-manager·container-builder와 스킬 qa-testing·github-actions·argocd-gitops·dockerfile-builder는 공통 `qa`·`integrator` 기준과 `/ai/standards/20-deploy.md`를 우선한다.

## 구조와 명령
- 검증: `make test-unit` (린트 `make lint`, 통합 `make test-integration`은 `INTEGRATION_TEST=1`과 클러스터 접근 필요)
- 배포: Kustomize `deploy/base` + `deploy/overlays/{dev,prod}` ← Argo CD `os-monitor-prod`(네임스페이스 `os-monitor`). Helm 차트 `deploy/helm/os-monitor`는 미작성(STATUS 참조).
- 이미지 빌드: `bash scripts/build-push-images.sh`
