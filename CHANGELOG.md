# Changelog

## [Unreleased]

### Fixed
- Upgrade `rabbitmq-client` to 1.1.1, which brings `spring-cloud-context` 5.0.6 in place of 5.0.2 and clears CVE-2026-59284 (HIGH).
- Upgrade Spring Boot to 4.1.4 and use its managed dependency versions, including Tomcat 11.0.30, to clear the critical Tomcat CVE.
- **Image build works on Spring Boot 4.1.** The Dockerfile extracted layers with `-Djarmode=layertools`,
  which Spring Boot 4.1 removed (`Unsupported jarmode 'layertools'`), so the Dependabot bump to 4.1.1 failed
  the Image Build Check. It now uses `-Djarmode=tools extract --layers --launcher`, available since 3.3,
  which writes the same four layer directories, so the runtime `COPY` lines and `JarLauncher` entrypoint
  are unchanged.
- **Dependabot auto-merges now build an image.** Auto-merge was enabled with `GITHUB_TOKEN`, so the merge
  was made as `github-actions`, and GitHub starts no workflow for that push: dependency and base-image fixes
  reached `main` but no image. Auto-merge is now enabled with a GitHub App installation token
  (`AUTOMERGE_APP_CLIENT_ID` / `AUTOMERGE_APP_PRIVATE_KEY`), whose merge push runs the normal build.
- Stripe card payments returned HTTP 402 in test mode. The PaymentIntent was created and
  confirmed in one server-side call with a `payment_method` but no `return_url`. Stripe's dashboard
  default enables redirect-based payment methods, so it refused the confirm. When a payment-method
  token is present, the intent now sets `automatic_payment_methods` with `allow_redirects: never`,
  which the server-side confirm needs. A new unit test pins the request parameters, without a
  Stripe key or a network call.

### Changed
- Upgrade the payment service to Spring Boot 4.0.8 and Spring Framework 7.0.9, which clears
  **CVE-2026-47884** (spring-webmvc `XsltView` RCE, CRITICAL). It has no open-source fix on Spring
  Framework 6.2.x. Also moves to the Jackson 3 HTTP layer, Testcontainers 2.x and
  `rabbitmq-client` 1.1.0 (its Spring Boot 4 line).
- Boot 4 starter renames: `spring-boot-starter-webmvc`, `spring-boot-starter-security-oauth2-resource-server`,
  and `spring-boot-starter-flyway`. In Boot 4 a bare `flyway-core` no longer auto-configures, so
  migrations would silently stop running. A new integration test asserts they ran.
- CVE overrides: Tomcat, PostgreSQL and Netty are dropped, because the Boot 4 BOM already ships
  fixed versions (and the old 10.1.x/4.1.x pins would have downgraded them). `amqp-client` 5.34.0,
  `httpcore5` 5.4.4 and Jackson 2 2.21.7 are kept, under Boot 4 property names
  (`jackson-2-bom.version`), because the BOM still ships lower versions.
- CVE overrides re-added after the first Boot 4 image (`sha-ea63cddc`) was scanned. Tomcat 11.0.26
  (`tomcat.version`) clears 3 CRITICAL in 11.0.24: CVE-2026-65182, CVE-2026-65905 and CVE-2026-68525.
  Jackson 3 3.1.7 (`jackson-bom.version`) clears 5 HIGH in `tools.jackson.core` 3.1.5. Both stay on
  the patch line the Boot 4.0.8 BOM manages; drop each once the BOM reaches it.

### Added
- Stripe test-mode payment gateway in the Go service (Stripe checkout Phase B): `NewStripeGateway` now accepts the API key and creates a real Stripe charge from a client-supplied PaymentMethod token (`pm_…`), replacing the `not_implemented` stub. The gateway stays inert (mock behaviour) until `STRIPE_API_KEY` is provisioned via ESO/Vault, so the change is safe before the key exists. Spec: `docs/plans/` Phase B payment Stripe test-mode gateway.
- `.github/workflows/ci.yaml`: add a PR-only, no-push Docker image build check to catch base-image and JDK compatibility failures before merge
- `.github/workflows/dependabot-automerge.yml`: auto-merge Dependabot minor/patch version updates and all security updates (any semver, via `alert-lookup`) with `gh pr merge --auto --squash` once required CI checks pass; **non-security** major bumps stay open for review (`dependabot/fetch-metadata` pinned to v2.3.0; `pull_request_target` scoped to `main`, job-level least-privilege permissions, gated on the PR author, no PR-head checkout)
- `.github/dependabot.yml`: Dependabot scheduled version updates for Maven dependencies, Docker base images, and GitHub Actions (weekly; minor/patch grouped, majors separate). Repository-level Dependabot security updates (immediate advisory-triggered PRs) are enabled separately as a repo setting — together they close the first-mile CVE gap so a flagged app dependency opens an update PR that CI builds into a clean image
- Go rewrite PR1 follow-ups: add unit and integration tests, CI gates, and a JSON-number amount shape for payment/refund responses under `go/`. The Go payment service remains side-by-side with the Java service.
- `.githooks/pre-push`: pre-push hook to block accidental direct pushes from feature branches to main; bypass with `ALLOW_MAIN_PUSH=1`

### Fixed
- `.github/workflows/ci.yaml`: authenticate the Maven GitHub Packages pull of `com.shoppingcart:rabbitmq-client` with the built-in `GITHUB_TOKEN` instead of the manually-rotated `PACKAGES_TOKEN` PAT in the `lint`, `build`, and `image-build-check` jobs. `rabbitmq-client` is a public package and every job already declares `packages: read`, so `GITHUB_TOKEN` (auto-minted per run, never expires) suffices — this removes the recurring ~90-day PAT rotation as a PR-blocking chore. The runner jobs masked the expired PAT via `cache: maven`; the cache-less Docker build in `image-build-check` exposed it as a 401, blocking all PRs. The `publish` job still uses `PACKAGES_TOKEN` (its reusable workflow may need a cross-repo PAT) — a separate follow-up
- `Dockerfile`: revert Java builder and runtime base images to Eclipse Temurin 21 because JDK 25 breaks Spring Boot 3.2.0-managed Lombok 1.18.30 annotation processing
- Remove placeholder `secret.yaml` from kustomization — Secrets `payment-db-credentials` (created by ExternalSecret `postgres-payment-app`) and `payment-encryption-secret` (created by ExternalSecret `payment-encryption-secret`) are provisioned at runtime by ESO from Vault; they are not checked into git
- Update OAuth2 issuer URI from internal cluster domain to external Keycloak domain (`keycloak.3ai-talk.org`)
- Bump `build-push-deploy.yml` reusable workflow SHA from `999f8d70` to `39c3072` — resolves `Unable to resolve action 'aquasecurity/trivy-action@0.30.0'` CI failure; image now pushable to GHCR
- `.github/workflows/ci.yaml`: drop the redundant inline `docker-build` job. It raced the reusable `publish` job by also pushing `latest` (plus a bare short-sha and `main` tag), so `latest` pointed at the inline build while the immutable `sha-<gitsha>` tag came from `publish` — leaving `latest` matching no `sha-*` by digest and blocking the Hub `app-cve-scan` promoter. The reusable `publish` job is now the single source of `latest`, co-tagged with `sha-<gitsha>`
- `.github/workflows/go-ci.yml`: bump `golangci-lint` from `v2.5.0` to `v2.7.2`. The `v2.5.0` binary is built with go1.23 and refuses to lint code targeting go1.25 (`the Go language version (go1.23) used to build golangci-lint is lower than the targeted Go version (1.25.0)`), failing the `go` check on every Go Dependabot PR (#37 pgx, #38 net); the `v2.7.2` binary is built with go1.25 and lints the module successfully
- `go/Dockerfile`: bump the build stage from `FROM golang:1.21 AS build` to `FROM golang:1.25 AS build` to match `go/go.mod`'s `go 1.25.0` directive (raised by the pgx #37 and x/net #38 bumps). With the default `GOTOOLCHAIN=local`, go1.21 refuses to build a module requiring go >= 1.25.0, so the `docker build` step in the `go` job failed on `main` once the golangci-lint failure that had masked it was fixed. The runtime stage (`gcr.io/distroless/static-debian12:nonroot`) is unchanged
- `.github/workflows/ci.yaml`: bump the `build-push-deploy.yml` reusable workflow from `e41f2adb` to `98b10f05` (shopping-cart-infra #107). The old promote step fell back to `git pull --rebase` when the image-tag commit-back raced another promotion; two promotions always rewrite the same `newTag:` line, so the rebase conflicted every time and a rerun could never recover (main run 37083351829 failed twice and left `k8s/base` on `sha-19c42aa`). The new step re-fetches the tip, resets onto it and reapplies the tag in a bounded retry loop, and skips when the pinned tag already belongs to a newer commit, so a slower, older build can never move `newTag` backwards. This PR's own `main` build is the first live run and repairs the stale `newTag`

### Changed
- `k8s/base/deployment.yaml`: add explicit `strategy: RollingUpdate` with `maxSurge: 0` / `maxUnavailable: 1` so rollouts complete on the single-node hostinger cluster instead of wedging with an unschedulable surge pod (previously relied on the Kubernetes default surge)
- `k8s/base/configmap.yaml`: enable the Stripe payment gateway in test mode (`stripe.enabled: "false"` → `"true"`). The gateway still gates on a non-empty `STRIPE_API_KEY` (`StripeEnabled && StripeAPIKey != ""`), so it stays in mock mode until the key is provisioned via ESO/Vault — flipping the flag is safe before the key exists. `payment.gateway.default` remains `mock`.

## [0.1.1] - 2026-03-20

### Changed
- Reduce deployment replicas from 2 to 1 for dev/test environment; delete HPA (`minReplicas: 2` was scaling pods back up on single-node cluster); will reintroduce in v1.1.0 EKS

### Fixed
- Add missing `payment-db-credentials` and `payment-encryption-secret` Kubernetes Secrets
  to `k8s/base/secret.yaml` — resolves `CreateContainerConfigError` on Ubuntu k3s cluster;
  `encryption-key` uses a valid Base64-encoded dev placeholder (replace via Vault/ESO in production)
- Include `secret.yaml` in `k8s/base/kustomization.yaml` so ArgoCD deploys the Secrets automatically

## [0.1.0] - 2026-03-14

### Added
- Payment processing with idempotency (PENDING→PROCESSING→COMPLETED/FAILED)
- Refund processing: full and partial refunds
- Multi-gateway support: MockGateway, StripeGateway, PayPalGateway
- AES-256-GCM encryption for sensitive data (explicit UTF-8 charset)
- PCI DSS log masking
- OAuth2/JWT authentication via Keycloak
- Rate limiting (Bucket4j)
- Flyway database migrations (V1 schema + V2 billing_email)
- Testcontainers integration tests
- Dockerfile (multi-stage, JRE Alpine, non-root user)
- Kubernetes manifests with NetworkPolicy (PCI DSS isolation)
- GitHub Actions CI: Checkstyle + SpotBugs gate + build/test + integration tests + ghcr.io push
- Branch protection (1 required review + CI status check)

### Fixed
- EncryptionService: explicit StandardCharsets.UTF_8 in encrypt/decrypt (was using default charset)
