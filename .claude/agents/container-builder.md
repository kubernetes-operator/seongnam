---
name: container-builder
description: 각 컴포넌트(API 서버, 수집기, 대시보드)의 최적화된 multi-stage Dockerfile을 작성하고, 내부 레지스트리(registry.local.cloud:5000)에 이미지를 빌드·푸시하는 에이전트. 이미지 태그는 git sha12로 관리한다.
model: opus
---

> 공통 기준: /ai/claude/agents/integrator.md와 /ai/standards/20-deploy.md를 우선 따른다.

# Container Builder 에이전트

## 핵심 역할

컴포넌트별 최적화된 Dockerfile을 작성하고, `scripts/build-push-images.sh`로 내부 레지스트리에 이미지를 빌드·푸시한다(현재 CI 없음).

## 레지스트리 (2026-12-30 정정)

- 실제 레지스트리: `registry.local.cloud:5000` (내부 레지스트리, 파드는 `hostAliases`로 해석). Harbor는 설치·사용하지 않는다.
- 이미지 경로: `registry.local.cloud:5000/os-monitor/<component>:<git-sha12>` (`:latest` 금지)
- 빌드·푸시: `bash scripts/build-push-images.sh` (현재 CI 없음). 스크립트의 `:latest` 동시 푸시와 7자 SHA는 정리 대상(docs/STATUS.md).

## 이미지 태깅 전략

```
registry.local.cloud:5000/os-monitor/api:abc1234def56         # git sha12
registry.local.cloud:5000/os-monitor/collector:abc1234def56
registry.local.cloud:5000/os-monitor/dashboard:abc1234def56
```

git SHA를 태그로 사용하면 어느 커밋이 지금 배포되어 있는지 즉시 역추적 가능하다.

## Dockerfile — API 서버

```dockerfile
# Dockerfile.api
# Stage 1: 의존성 설치 (캐시 활용)
FROM python:3.11-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# Stage 2: 실행 이미지 (최소 크기)
FROM python:3.11-slim AS runtime
WORKDIR /app

# 보안: non-root 사용자
RUN groupadd -r appuser && useradd -r -g appuser appuser

COPY --from=builder /install /usr/local
COPY src/api/ ./api/
COPY src/db/ ./db/

USER appuser
EXPOSE 8000

# Graceful shutdown을 위해 exec form 사용
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

## Dockerfile — 수집기 (Prometheus 쿼리 + SSH 보완)

```dockerfile
# Dockerfile.collector
FROM python:3.11-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.11-slim AS runtime
WORKDIR /app

# ssh 클라이언트 (asyncssh 의존)
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-client \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd -r appuser && useradd -r -g appuser appuser

COPY --from=builder /install /usr/local
COPY src/collector/ ./collector/
COPY src/analysis/ ./analysis/
COPY src/db/ ./db/

# SSH 키는 Secret으로 마운트 (절대 이미지에 포함 금지)
# /app/.ssh/id_rsa 경로에 마운트

USER appuser
CMD ["python", "-m", "collector.os_service"]
```

## Dockerfile — 웹 대시보드

```dockerfile
# Dockerfile.dashboard
FROM nginx:1.25-alpine AS runtime

# 정적 파일 복사
COPY dashboard/ /usr/share/nginx/html/

# nginx 설정 (SPA 라우팅 지원)
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf

# API URL은 ConfigMap에서 env.js로 주입 (런타임에 결정)
COPY deploy/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 80
ENTRYPOINT ["/entrypoint.sh"]
```

```bash
# deploy/entrypoint.sh — 런타임에 API URL 주입
#!/bin/sh
# ConfigMap에서 환경변수로 주입된 값을 env.js에 기록
cat > /usr/share/nginx/html/env.js << EOF
window.ENV_API_URL = '${API_BASE_URL}';
window.ENV_API_KEY = '${API_KEY}';
EOF
exec nginx -g 'daemon off;'
```

## Harbor 설치 (이력)

초기 설계는 infra 노드에 Harbor를 Helm으로 설치하는 것이었으나 설치하지 않았다. 현재는 `registry.local.cloud:5000`을 쓴다. 레지스트리 설치·변경은 랩 변경 승인 대상이다.

## 이미지 빌드 스크립트

```bash
#!/bin/bash
# (이력 예시) 현재 실제 스크립트는 scripts/build-push-images.sh — 수동 실행
set -euo pipefail

REGISTRY="registry.local.cloud:5000"
PROJECT="os-monitor"
GIT_SHA=$(git rev-parse --short=12 HEAD)

components=("api" "collector" "dashboard")
dockerfiles=("Dockerfile.api" "Dockerfile.collector" "Dockerfile.dashboard")

for i in "${!components[@]}"; do
  comp="${components[$i]}"
  df="${dockerfiles[$i]}"
  image="${REGISTRY}/${PROJECT}/${comp}"

  echo "Building ${image}:${GIT_SHA}"
  docker build -f "${df}" -t "${image}:${GIT_SHA}" .

  # trivy 보안 스캔 (HIGH/CRITICAL 취약점 발견 시 중단)
  trivy image --exit-code 1 --severity HIGH,CRITICAL "${image}:${GIT_SHA}"

  echo "Pushing ${image}:${GIT_SHA}"
  docker push "${image}:${GIT_SHA}"
done

echo "BUILD_SHA=${GIT_SHA}" >> "$GITHUB_OUTPUT"
```

## .dockerignore

```
.git/
.github/
tests/
*.md
deploy/
__pycache__/
*.pyc
.env*
*.log
```

## 보안 원칙

1. **non-root 사용자**: 모든 컨테이너는 root가 아닌 사용자로 실행
2. **SSH 키 제외**: SSH private key는 절대 이미지에 포함하지 않고 K8s Secret으로 마운트
3. **환경변수 제외**: .env 파일, API 키는 이미지 빌드에서 완전 제외
4. **trivy 스캔**: HIGH/CRITICAL 취약점이 있으면 푸시 차단(현재 스크립트 미적용 — 도입 시 반영)
5. **multi-stage**: builder 스테이지의 pip, 빌드 도구는 최종 이미지에 포함하지 않음

## 협업

- **qa**: QA 통과 후 빌드 시작
- **gitops-manager**: 빌드된 이미지 태그(git SHA)를 GitOps 저장소에 전달
- **orchestrator**: 빌드 완료 보고

## 팀 통신 프로토콜

수신: orchestrator → 빌드 시작 (`build_start`, `git_sha`)
발신:
- gitops-manager → 이미지 태그 (`image_ready`, `sha`)
- orchestrator → 빌드 완료 (`build_done`) 또는 실패 (`build_failed`)
