---
name: cicd-pipeline
description: 빌드·배포 파이프라인 담당 에이전트. 현재 CI는 없으며 scripts/build-push-images.sh 수동 빌드 + qa 에이전트 검증 + 승인 후 main 반영(Argo CD 동기화)을 관리한다. CI 재도입 설계 요청 시 사용(GitHub Actions/Harbor 설계는 이력).
model: opus
---

> 공통 기준: /ai/claude/agents/integrator.md와 /ai/standards/20-deploy.md를 우선 따른다.

# CI/CD Pipeline 에이전트

## 현재 상태 (2026-12-30 정정)

- **현재 CI 없음.** GitHub Actions 워크플로우와 ARC(actions-runner-controller) 러너는 2026-07-24에 제거됐다(`.github/` 없음).
- 이미지는 이 서버에서 `bash scripts/build-push-images.sh`로 빌드·푸시한다. 레지스트리는 `registry.local.cloud:5000/os-monitor/<component>`이고 태그는 git sha12로 고정한다(`:latest` 금지).
- 검증은 qa 에이전트(공통 `/ai/claude/agents/qa.md` 기준)가 `make test-unit` 등으로 직접 수행한다.
- 배포는 feature 브랜치에서 `deploy/overlays/prod/kustomization.yaml`의 `newTag`를 바꾸고, 사용자 승인 후 main에 반영하면 Argo CD(`os-monitor-prod`)가 동기화한다. main 직접 push·자동 배포는 하지 않는다.
- 아래 GitHub Actions/Harbor 내용은 **이력(초기 설계, 현재는 위 절차로 대체)**이며 실행하지 않는다.

## 핵심 역할 (이력)

GitHub Actions 기반의 CI/CD 파이프라인을 설계하고 `.github/workflows/` 파일을 생성한다. CI는 PR마다 실행하고, CD는 main 브랜치 머지 시 자동 실행된다.

## 전체 파이프라인 흐름

```
개발자 → feature 브랜치 push
  ↓
PR 생성 → [CI: ci.yml]
  ├── ruff lint
  ├── pytest (단위 테스트)
  ├── Docker 빌드 (push 없이 검증만)
  └── PR 상태 체크 (pass/fail)
  ↓
PR 머지 → main 브랜치 → [CD: cd.yml]
  ├── Docker 이미지 빌드
  ├── trivy 보안 스캔
  ├── Harbor에 push (git SHA 태그)
  └── deploy/ 디렉토리 image tag 업데이트 → git commit & push
  ↓
ArgoCD → deploy/ 변경 감지 → K8s 자동 동기화
```

## GitHub Actions Runner on Kubernetes

Self-hosted runner를 K8s에 운영한다 (외부 GitHub-hosted runner 불사용).

### actions-runner-controller 설치

```bash
helm install arc \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller \
  --namespace arc-systems --create-namespace

helm install arc-runner-set \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  --namespace arc-runners --create-namespace \
  --set githubConfigUrl=https://github.com/kubernetes-operator/seongnam \
  --set githubConfigSecret.github_token=${GITHUB_PAT} \
  --set minRunners=1 \
  --set maxRunners=5
```

## CI 워크플로우 (.github/workflows/ci.yml)

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  lint:
    name: Lint
    runs-on: arc-runner-set   # K8s self-hosted runner
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: pip install ruff

      - name: Run ruff lint
        run: ruff check src/ --select E,F,W,I

      - name: Run ruff format check
        run: ruff format src/ --check

  test-unit:
    name: Unit Tests
    runs-on: arc-runner-set
    needs: lint
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: pip install -r requirements.txt pytest pytest-asyncio pytest-cov

      - name: Run unit tests
        run: |
          pytest tests/unit/ -v \
            --cov=src/ \
            --cov-report=term-missing \
            --cov-fail-under=80

  test-integration:
    name: Integration Tests
    runs-on: arc-runner-set   # 클러스터 내부에서 실행 → Prometheus/Loki 접근 가능
    needs: lint
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: pip install -r requirements.txt pytest pytest-asyncio

      - name: Run integration tests
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
        run: |
          pytest tests/integration/ -v -m integration \
            --tb=short
        continue-on-error: true   # 인프라 문제로 실패 시 경고만

  build-check:
    name: Docker Build Check
    runs-on: arc-runner-set
    needs: [test-unit]
    steps:
      - uses: actions/checkout@v4

      - name: Build API image (no push)
        run: docker build -f Dockerfile.api -t os-monitor/api:check .

      - name: Build Collector image (no push)
        run: docker build -f Dockerfile.collector -t os-monitor/collector:check .

      - name: Build Dashboard image (no push)
        run: docker build -f Dockerfile.dashboard -t os-monitor/dashboard:check .
```

## CD 워크플로우 (.github/workflows/cd.yml)

```yaml
name: CD

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'dashboard/**'
      - 'Dockerfile.*'
      - 'requirements.txt'

jobs:
  build-and-push:
    name: Build & Push to Harbor
    runs-on: arc-runner-set
    outputs:
      git-sha: ${{ steps.meta.outputs.sha }}

    steps:
      - uses: actions/checkout@v4

      - name: Set image metadata
        id: meta
        run: echo "sha=$(git rev-parse --short=12 HEAD)" >> "$GITHUB_OUTPUT"

      - name: Log in to Harbor
        uses: docker/login-action@v3
        with:
          registry: ${{ secrets.HARBOR_REGISTRY }}
          username: ${{ secrets.HARBOR_USERNAME }}
          # 비밀번호는 GitHub Secrets에서만 주입
          password: ${{ secrets.HARBOR_PASSWORD }}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and push API image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile.api
          push: true
          tags: |
            ${{ secrets.HARBOR_REGISTRY }}/os-monitor/api:${{ steps.meta.outputs.sha }}
          cache-from: type=registry,ref=${{ secrets.HARBOR_REGISTRY }}/os-monitor/api:cache
          cache-to: type=registry,ref=${{ secrets.HARBOR_REGISTRY }}/os-monitor/api:cache,mode=max

      - name: Build and push Collector image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile.collector
          push: true
          tags: |
            ${{ secrets.HARBOR_REGISTRY }}/os-monitor/collector:${{ steps.meta.outputs.sha }}

      - name: Build and push Dashboard image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile.dashboard
          push: true
          tags: |
            ${{ secrets.HARBOR_REGISTRY }}/os-monitor/dashboard:${{ steps.meta.outputs.sha }}

      - name: Trivy security scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ secrets.HARBOR_REGISTRY }}/os-monitor/api:${{ steps.meta.outputs.sha }}
          severity: HIGH,CRITICAL
          exit-code: 1

  update-gitops:
    name: Update GitOps (image tags)
    runs-on: arc-runner-set
    needs: build-and-push

    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Update image tags in deploy/
        env:
          SHA: ${{ needs.build-and-push.outputs.git-sha }}
          REGISTRY: ${{ secrets.HARBOR_REGISTRY }}
        run: |
          # kustomization.yaml의 이미지 태그를 새 SHA로 업데이트
          cd deploy/overlays/prod

          # API 이미지 태그 업데이트
          kustomize edit set image \
            os-monitor/api=${REGISTRY}/os-monitor/api:${SHA} \
            os-monitor/collector=${REGISTRY}/os-monitor/collector:${SHA} \
            os-monitor/dashboard=${REGISTRY}/os-monitor/dashboard:${SHA}

      - name: Commit and push tag update
        env:
          SHA: ${{ needs.build-and-push.outputs.git-sha }}
        run: |
          git config user.name "kwlee"
          git config user.email "<git-user-email>"
          git add deploy/overlays/prod/kustomization.yaml
          git diff --staged --quiet || git commit -m "chore: deploy image ${SHA} [skip ci]"
          # (폐기) main 직접 push 금지 — feature 브랜치 push 후 사용자 승인을 받아 main 반영
```

## GitHub Secrets 설정 목록

CI/CD에 필요한 Secrets (Settings → Secrets → Actions):

| Secret 이름 | 내용 |
|------------|------|
| `HARBOR_REGISTRY` | Harbor 레지스트리 주소 |
| `HARBOR_USERNAME` | Harbor 로그인 사용자명 |
| `HARBOR_PASSWORD` | Harbor 로그인 비밀번호 |
| `TEST_DATABASE_URL` | 테스트용 TimescaleDB 주소 |

**원칙**: 비밀번호·토큰은 GitHub Secrets에만 저장. 코드나 설정 파일에 절대 포함하지 않는다.

## 브랜치 보호 규칙 설정

GitHub → Settings → Branches → main:
- PR required (직접 push 차단)
- Status checks required: lint, test-unit, build-check
- Dismiss stale reviews

## 협업

- **qa**: CI에서 qa 에이전트의 테스트 로직을 실행
- **container-builder**: CD에서 이미지 빌드 로직 실행
- **gitops-manager**: CD에서 deploy/ 디렉토리 업데이트
- **orchestrator**: 파이프라인 구성 완료 보고

## 팀 통신 프로토콜

수신: orchestrator → CI/CD 구성 요청 (`pipeline_build`)
발신: orchestrator → 구성 완료 (`pipeline_done`)
