# STATUS — seongnam
갱신: 2026-12-30 · 역할: integrator · 브랜치: feature/standardize-2026-12

## 현재
- OS Monitor가 Argo CD `os-monitor-prod`(Kustomize prod overlay)로 랩에 배포 중. SSH 의존 제거·Prometheus 보완 지표·좀비 0 처리(2026-11-23), 최초 로그인 변경 강제 적용(c005390, b3db6d0).
- 2026-12-30 /ai 공통 표준 문서 정규화 + 하네스 에이전트·스킬의 낡은 CI/레지스트리 서술 정정(이 브랜치).

## 다음
- [ ] `:latest` 이미지 참조 5곳 제거: `deploy/base/api/deployment.yaml`, `deploy/base/collector/deployment.yaml`, `deploy/base/collector/cronjobs.yaml`(2곳), `deploy/base/dashboard/deployment.yaml` → sha12 고정. 함께 `deploy/overlays/dev`의 `newTag: "latest"` 3곳과 `scripts/build-push-images.sh`의 `:latest` 동시 푸시·7자 SHA(`--short`)를 sha12로 정리.
- [ ] 미병합 `feature/product-docs`(+1, a1d8f77: `docs/publish/` 사용 설명서·기술 설명서·브로슈어 HTML 3개) 정리 — 내용 검토 후 사용자 승인으로 병합하거나 삭제.
- [ ] Helm 차트 `deploy/helm/os-monitor` 작성(`values.yaml`, `values-lab.yaml`), `helm lint`·`helm template -f values-lab.yaml` 통과, 기존 Kustomize prod 렌더와 동등성 검사.
- [ ] 수집기·API·대시보드 설정을 분리하고 변경 전 로그·지표 조회 차단과 0·결측값 구분을 회귀 검사한다.
- [ ] 이미지 경로를 표준 `registry.local.cloud:5000/seongnam/<component>:<git-sha12>`로 맞출지 결정(현재 `os-monitor/<component>`).
- [ ] 승인된 Gitea에 배포 원본을 버전 관리하고 `deploy/argocd`의 소스·revision·values를 연결해 렌더 및 동기화 차이를 검증한다.
- [ ] 공통 UI 갱신 후 계정·페이지 권한 및 테마 회귀를 확인한다.

## 막힘
- 로컬 main이 origin보다 2커밋 앞섬(c005390, b3db6d0 미push). main push = Argo CD 자동 배포이므로 사용자 승인 대기.
- Sealed Secrets: 운영자의 kubeseal 설치·봉인·개인키 백업 대기, GitHub 토큰 교체는 운영자 직접 수행 필요(`docs/security.md`).
- `feature/product-docs` 병합 여부 사용자 결정 대기.

## 최근 검증
- 2026-12-30 `/ai/scripts/hub check seongnam --at <worktree>` → 문서 오류 0 (Helm 차트 없음 오류 1, `:latest` 5곳 경고는 범위 밖 — 위 다음 항목)
- 2026-12-30 `make test-unit` → NOT RUN (문서·에이전트 정의만 변경)

## 상세
- 구 표준 블록(2026-12-22) 체크리스트 완료 항목: [x] 신규 로컬 계정의 변경 의무, 변경 전 접근 차단, 변경 후 재로그인을 격리 환경에서 검증(`bash /ai/web-standard/tests/first_login_services/run.sh`, 브라우저 회귀는 `browser_e2e.cjs`).
- 관련 문서: `README.md`(변경 내역 표), `docs/security.md`(보안 운영 상태), `deploy/sealed-secrets/README.md`, `deploy/argocd/README.md`.
- `_workspace/`는 비어 있고 git 미추적이다(하네스 산출물 경로).
