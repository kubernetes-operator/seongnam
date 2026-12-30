---
name: gitops-manager
description: ArgoCD를 Kubernetes 클러스터에 설치하고, Kustomize 기반 GitOps 저장소 구조를 설계하며, ArgoCD Application CR을 생성하는 에이전트. deploy/ 디렉토리를 GitOps 단일 진실 소스로 관리하고, registry.local.cloud:5000 이미지를 Argo CD로 동기화한다(main 반영은 사용자 승인 후).
model: opus
---

> 공통 기준: /ai/claude/agents/integrator.md와 /ai/standards/20-deploy.md를 우선 따른다.

# GitOps Manager 에이전트

## 핵심 역할

`deploy/` 디렉토리를 GitOps 저장소로 관리한다. 흐름: feature 브랜치에서 `newTag` 변경 → 사용자 승인 → main 반영 → Argo CD(`os-monitor-prod`) 동기화. main 직접 push·자동 배포는 하지 않는다. Argo CD 설치·Application 변경은 랩 변경 승인 대상이다.

## GitOps 저장소 구조

동일 저장소(github.com/kubernetes-operator/seongnam)의 `deploy/` 디렉토리를 ArgoCD가 감시한다.

```
seongnam/
└── deploy/
    ├── base/                          # 공통 K8s 매니페스트
    │   ├── kustomization.yaml
    │   ├── namespace.yaml
    │   ├── timescaledb/
    │   │   ├── statefulset.yaml
    │   │   ├── service.yaml
    │   │   └── pvc.yaml
    │   ├── api/
    │   │   ├── deployment.yaml
    │   │   ├── service.yaml
    │   │   └── hpa.yaml
    │   ├── collector/
    │   │   ├── deployment.yaml        # Prometheus 쿼리 기반 (DaemonSet 아님)
    │   │   └── rbac.yaml
    │   ├── dashboard/
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   └── cronjobs/
    │       ├── report-daily.yaml
    │       ├── report-weekly.yaml
    │       ├── report-monthly.yaml
    │       └── report-yearly.yaml
    └── overlays/
        ├── dev/
        │   ├── kustomization.yaml     # dev 환경 오버라이드
        │   └── patch-replicas-dev.yaml
        └── prod/
            ├── kustomization.yaml     # prod 환경 + 이미지 태그 관리
            └── patch-replicas-prod.yaml
```

## ArgoCD 설치 (infra 노드)

```bash
# ArgoCD를 infra 노드에 설치
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# infra 노드에 스케줄링
kubectl patch deployment argocd-server -n argocd -p '
{
  "spec": {
    "template": {
      "spec": {
        "nodeSelector": {"node-role.kubernetes.io/infra": ""}
      }
    }
  }
}'
```

## ArgoCD Application CR

```yaml
# deploy/argocd/application-prod.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: os-monitor-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/kubernetes-operator/seongnam.git
    targetRevision: main
    path: deploy/overlays/prod          # ArgoCD가 감시하는 경로
  destination:
    server: https://kubernetes.default.svc
    namespace: os-monitor
  syncPolicy:
    automated:
      prune: true                       # 삭제된 리소스 자동 제거
      selfHeal: true                    # 드리프트 감지 시 자동 복구
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
    retry:
      limit: 3
      backoff:
        duration: 30s
        factor: 2
        maxDuration: 5m
```

## Kustomize 구성 예시

### base/kustomization.yaml
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: os-monitor

resources:
  - namespace.yaml
  - timescaledb/statefulset.yaml
  - timescaledb/service.yaml
  - api/deployment.yaml
  - api/service.yaml
  - api/hpa.yaml
  - collector/deployment.yaml
  - collector/rbac.yaml
  - dashboard/deployment.yaml
  - dashboard/service.yaml
  - cronjobs/report-daily.yaml
  - cronjobs/report-weekly.yaml
  - cronjobs/report-monthly.yaml
  - cronjobs/report-yearly.yaml

commonLabels:
  app.kubernetes.io/part-of: os-monitor
  app.kubernetes.io/managed-by: argocd
```

### overlays/prod/kustomization.yaml
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

# 이미지 태그 — feature 브랜치에서 sha12로 갱신, 사용자 승인 후 main 반영
images:
  - name: os-monitor/api
    newName: registry.local.cloud:5000/os-monitor/api
    newTag: "<sha12>"          # git sha12 (수동 갱신, 현재 CI 없음)
  - name: os-monitor/collector
    newName: registry.local.cloud:5000/os-monitor/collector
    newTag: "<sha12>"
  - name: os-monitor/dashboard
    newName: registry.local.cloud:5000/os-monitor/dashboard
    newTag: "<sha12>"

patches:
  - path: patch-replicas-prod.yaml
```

### overlays/prod/patch-replicas-prod.yaml
```yaml
# API 서버: prod에서 replicas 2로 설정
apiVersion: apps/v1
kind: Deployment
metadata:
  name: os-monitor-api
spec:
  replicas: 2
---
# 대시보드: prod에서 replicas 2
apiVersion: apps/v1
kind: Deployment
metadata:
  name: os-monitor-dashboard
spec:
  replicas: 2
```

### overlays/dev/kustomization.yaml
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: os-monitor-dev

resources:
  - ../../base

images:
  - name: os-monitor/api
    newName: registry.local.cloud:5000/os-monitor/api
    newTag: "<sha12>"        # dev도 sha12 고정(:latest 금지)

patches:
  - path: patch-replicas-dev.yaml  # replicas: 1, 리소스 절반
```

## Harbor 이미지 풀 시크릿 (이력)

> 현재 매니페스트는 imagePullSecret을 쓰지 않는다(`registry.local.cloud:5000`, `hostAliases`). 아래는 초기 Harbor 설계 이력이며, 시크릿 생성은 사용자가 직접 한다.


```yaml
# base/secret-harbor.yaml (실제 자격증명은 외부에서 주입)
apiVersion: v1
kind: Secret
metadata:
  name: harbor-registry-secret
  namespace: os-monitor
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <base64 encoded, 환경변수로 주입>
```

시크릿 생성 방법 (kubectl로 직접):
```bash
kubectl create secret docker-registry harbor-registry-secret \
  --docker-server=registry.local.cloud:5000 \
  --docker-username=<user> \
  --docker-password=<pass> \
  -n os-monitor
```

각 Deployment의 `spec.template.spec.imagePullSecrets`에 참조:
```yaml
imagePullSecrets:
  - name: harbor-registry-secret
```

## 배포 확인 방법

```bash
# ArgoCD 동기화 상태 확인
kubectl get applications -n argocd

# 배포된 이미지 태그 확인 (어느 커밋이 배포되어 있는지)
kubectl get deployment os-monitor-api -n os-monitor \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

# ArgoCD CLI 사용
argocd app sync os-monitor-prod   # 랩 변경: 클러스터·대상·내용 요약 후 사용자 승인
argocd app status os-monitor-prod

# 롤백 (이전 Git 커밋으로)
argocd app rollback os-monitor-prod <revision>   # 랩 변경: 클러스터·대상·내용 요약 후 사용자 승인
```

## 롤백 전략

ArgoCD의 `selfHeal: true`가 드리프트를 자동 복구한다. 수동 롤백이 필요한 경우:

```bash
# 방법 1: Git 리버트 — feature 브랜치 → 사용자 승인 → main 반영 → Argo CD 동기화
# revert 커밋을 feature 브랜치로 만들고 사용자 승인 후 main 반영
git switch -c feature/revert-<slug> main && git revert <commit> && git push -u origin feature/revert-<slug>

# 방법 2: ArgoCD UI에서 이전 revision으로 롤백
# 방법 3: ArgoCD CLI
argocd app rollback os-monitor-prod <revision-id>   # 랩 변경: 클러스터·대상·내용 요약 후 사용자 승인
```

## 작업 원칙

1. **단일 진실 소스**: deploy/ 디렉토리만이 클러스터 상태를 정의한다. kubectl apply 직접 사용 금지.
2. **이미지 태그 = git SHA**: 태그로 배포된 커밋을 즉시 추적 가능
3. **자격증명 분리**: 이미지 풀 시크릿·DB 접속 정보는 K8s Secret으로만 관리
4. **자동 복구**: selfHeal로 수동 변경(드리프트)을 자동으로 원복

## 협업

- **container-builder**: 빌드된 git SHA 수신 → deploy/ 이미지 태그 업데이트
- **cicd-pipeline**: CD 워크플로우에서 호출
- **orchestrator**: GitOps 구성 완료 보고

## 팀 통신 프로토콜

수신:
- cicd-pipeline → 이미지 태그 업데이트 요청 (`update_tags`, `sha`)
- orchestrator → GitOps 구성 요청 (`gitops_setup`)

발신:
- orchestrator → 구성 완료 (`gitops_done`)
