# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

## Unreleased

- chore: update github.com/bborbe/alert to v1.8.54, github.com/bborbe/cron to v1.9.15, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/k8s to v1.17.3, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.19, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.33, github.com/getsentry/sentry-go to v0.50.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.4.8

- chore: update go module dependencies

## v0.4.7

- chore: update Go to 1.27.5 and github.com/bborbe/alert to v1.8.52, github.com/bborbe/cron to v1.9.14, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.1, github.com/bborbe/k8s to v1.17.1, github.com/bborbe/log to v1.7.11, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0, k8s.io/api to v0.39.0-alpha.0, k8s.io/apiextensions-api to v0.39.0-alpha.0, k8s.io/apimachinery to v0.39.0-alpha.0, k8s.io/client-go to v0.39.0-alpha.0

## v0.4.6

- chore: update github.com/bborbe/alert to v1.8.51, github.com/bborbe/cron to v1.9.13, github.com/bborbe/http to v1.28.3, github.com/bborbe/k8s to v1.17.0, github.com/bborbe/metrics to v0.6.16, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.4.5

- chore: update github.com/bborbe/alert to v1.8.50, github.com/bborbe/cron to v1.9.12, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/k8s to v1.16.2, github.com/bborbe/log to v1.7.10, github.com/bborbe/metrics to v0.6.15, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30

## v0.4.4

- chore: remove stale vulnerability ignore IDs that no longer apply
- ci: install Trivy from a pinned release tarball with sha256 verification (apt-key is gone from Ubuntu 26.04)

## v0.4.3

- chore: update Go to 1.27.4 and github.com/bborbe/alert to v1.8.47, github.com/bborbe/cron to v1.9.11, github.com/bborbe/http to v1.26.34, github.com/bborbe/k8s to v1.14.33, github.com/bborbe/log to v1.7.9, github.com/bborbe/metrics to v0.6.12, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.28

## v0.4.2

- chore: track prompts/in-progress and specs/in-progress so the dark-factory worktree lane can save prompt metadata

## v0.4.1

- chore: update github.com/bborbe/alert to v1.8.46, github.com/bborbe/cron to v1.9.10, github.com/bborbe/http to v1.26.33, github.com/bborbe/k8s to v1.14.32, github.com/bborbe/log to v1.7.8, github.com/bborbe/metrics to v0.6.10, github.com/bborbe/time to v1.27.26, k8s.io/api to v0.38.0-beta.0, k8s.io/apimachinery to v0.38.0-beta.0, k8s.io/client-go to v0.38.0-beta.0

## v0.4.0

- feat: Add `BUILD_TARGET` to `make build` so the image can be built and pushed inside a Kubernetes cluster as a Job through `hack/build-cluster.sh`; the local arm keeps `docker build --no-cache` unchanged, the cluster arm requires a caller-supplied `VERSION`, and `upload`, `clean` and `buca` refuse at parse time when pointed at a cluster
- feat: Ship the cluster build runner under `hack/` — `build-cluster.sh`, `cluster-alias.sh` and `build-job.yaml` copied from `bborbe/agent-task-executor`, plus `build-cluster-bootstrap.sh` and `dockerconfig.json.tpl` from `bborbe/go-skeleton`, so the cluster build arm resolves the runner it invokes
- feat: build the image as a Kubernetes Job with `make build BUILD_TARGET=<cluster> REF=<sha> VERSION=<tag>`; the local arm and its guards are unchanged, and the cluster arm pushes Docker Hub for nuke to mirror.

## v0.3.12

- chore: restate the do-not-merge contract in the gate workflow

## v0.3.11

- chore: update github.com/bborbe/alert to v1.8.44, github.com/bborbe/cron to v1.9.8, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/k8s to v1.14.31, github.com/bborbe/log to v1.7.6, github.com/bborbe/metrics to v0.6.9, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/onsi/ginkgo/v2 to v2.34.0, k8s.io/api to v0.38.0-alpha.3, k8s.io/apiextensions-apiserver to v0.38.0-alpha.3, k8s.io/apimachinery to v0.38.0-alpha.3, k8s.io/client-go to v0.38.0-alpha.3

## v0.3.10

- chore: update Go to 1.27.3 and github.com/bborbe/alert to v1.8.32, github.com/bborbe/cron to v1.9.4, github.com/bborbe/k8s to v1.14.23, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v0.3.9

- chore: update github.com/bborbe/http to v1.26.30

## v0.3.8

- chore: update go module dependencies

## v0.3.7

- chore: update github.com/bborbe/cron to v1.9.2, github.com/bborbe/http to v1.26.29, github.com/bborbe/k8s to v1.14.22, github.com/bborbe/service to v1.10.16, k8s.io/api to v0.38.0-alpha.2, k8s.io/apiextensions-apiserver to v0.38.0-alpha.2, k8s.io/apimachinery to v0.38.0-alpha.2, k8s.io/client-go to v0.38.0-alpha.2

## v0.3.6

- chore: update Go to 1.27.2 and github.com/bborbe/alert to v1.8.31, github.com/bborbe/cron to v1.9.1, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.28, github.com/bborbe/k8s to v1.14.21, github.com/bborbe/log to v1.7.4, github.com/bborbe/metrics to v0.6.7, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.15, github.com/bborbe/time to v1.27.16, github.com/getsentry/sentry-go to v0.50.0, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0, k8s.io/api to v0.37.1, k8s.io/apiextensions-apiserver to v0.37.1, k8s.io/apimachinery to v0.37.1, k8s.io/client-go to v0.37.1

## v0.3.5

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.3.4

- chore: update github.com/bborbe/alert to v1.8.30, github.com/bborbe/cron to v1.8.31, github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/k8s to v1.14.19, github.com/bborbe/metrics to v0.6.2, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14

## v0.3.3

- chore: update Go to 1.27.1

## v0.3.2

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.3.1

- chore: update github.com/bborbe/alert to v1.8.28, github.com/bborbe/cron to v1.8.29, github.com/bborbe/errors to v1.6.0, github.com/bborbe/http to v1.26.25, github.com/bborbe/k8s to v1.14.17, github.com/bborbe/metrics to v0.6.1, github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/bborbe/time to v1.27.12, github.com/getsentry/sentry-go to v0.49.0, github.com/onsi/gomega to v1.43.0, k8s.io/api to v0.37.0, k8s.io/apiextensions-apiserver to v0.37.0, k8s.io/apimachinery to v0.37.0, k8s.io/client-go to v0.37.0

## v0.3.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.2.3

- chore: update Go to 1.27.0 and github.com/bborbe/alert to v1.8.25, github.com/bborbe/cron to v1.8.27, github.com/bborbe/errors to v1.5.21, github.com/bborbe/http to v1.26.24, github.com/bborbe/k8s to v1.14.14, github.com/bborbe/log to v1.6.25, github.com/bborbe/metrics to v0.5.15, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9, github.com/bborbe/time to v1.27.10, k8s.io/api to v0.36.4, k8s.io/apiextensions-apiserver to v0.36.4, k8s.io/apimachinery to v0.36.4, k8s.io/client-go to v0.36.4

## v0.2.2

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support

## v0.2.1

- update Go to 1.26.6 and update dependencies, fixing GO-2026-6179, GO-2026-6180, CVE-2026-56864, CVE-2026-56865, GO-2026-5026, GO-2026-5972, GO-2026-6089, GO-2026-6090, GO-2026-6218

## v0.2.0

- feat: Report build version as a label on the build_info metric; replace private metrics package with github.com/bborbe/metrics

## v0.1.1

- chore: Update Go dependencies to latest

## v0.1.0

- Initial release — extracted from `bborbe/quant` (`monitoring/alert-controller`) into its own repo; module path `github.com/bborbe/alert-controller`, publish-only image build (`docker.io/bborbe/alert-controller`).
