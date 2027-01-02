# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Standing practice: on each release, move `[Unreleased]` to a dated `[X.Y.Z]`
section rather than letting it accumulate indefinitely.

## [Unreleased]

## [0.4.7] - 2027-01-02

### Changed

- Build with Go 1.27.5 and refresh Go modules.

### Fixed

- README: the metric count, and the image tag the `docker run` example expects.

## [0.4.6] - 2026-12-25

### Security

- Move the Go toolchain to 1.27.2 (`go.mod`, `Dockerfile`) to fix the standard library
  vulnerabilities GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610,
  GO-2026-6611, GO-2026-6613 and GO-2026-6617 (`net/http`, `crypto/tls`, `mime/multipart`).
- Update dependencies to their latest releases, including `golang.org/x/net` 0.59.0 -> 0.60.0
  (fixes the vulnerabilities flagged by govulncheck).
- Bump `golangci-lint` pin v2.13.2 -> v2.14.0 (v2.13.2 cannot type-check against the Go 1.27.2 stdlib).

## [0.4.3] - 2026-10-03

### Changed

- Go toolchain moved to 1.27.1 (`go.mod`, `Dockerfile`, `Makefile` comment).
- `golangci-lint` pin bumped v2.12.2 -> v2.13.2 and `goreleaser` v2.16.0 -> v2.18.0.

## [0.4.2] - 2026-10-02

### Security

- `google.golang.org/grpc` bumped to 1.83.2, fixing **GHSA-vp52-pcj8-j9qc** (via 1.83.1)
  and **GHSA-2v4p-qf9q-27wj**.

### Changed

- Dependency refresh: `go.opentelemetry.io/otel` (with `metric`, `sdk`, `sdk/metric`,
  `otlpmetricgrpc`) 1.45.0 -> 1.47.0, `github.com/sirupsen/logrus` 1.10.0 -> 1.10.2,
  `golang.org/x/sync` 0.22.0 -> 0.23.0.
- Docker base image `golang` 1.26.6 -> 1.27.1.
- Dependabot auto-merge enabled for this repo, then hardened: the bot-actor guard now
  reads `github.event.pull_request.user.login` instead of the spoofable `github.actor`.

## [0.4.0] - 2026-08-15

### Added

- `${VAR:-default}` fallbacks in config env references, ported from `pscale_exporter`.
  Shell / docker-compose semantics: the variable falls back when unset *or* empty, and
  such a reference never aborts startup. A bare `${VAR}` still fails loudly when the
  variable is *unset*; an exported-but-empty one expands to the empty string, as it
  always has.
  Credential fields are stricter: a field written as an env reference that resolves to
  nothing is now rejected, so a stray `KEMP1_PASSWORD=` line fails at startup instead
  of authenticating with an empty credential. The error names only the config field:
  config-load failures are logged, and every part of a credential field — the variable
  name included — is potentially sensitive. The shipped `config.yaml` now uses
  `insecureSkipVerify: "${KEMP1_SKIP_CERTIFICATE:-false}"`, so the setting is env-driven out of the box
  yet still resolves to `false` — this repo's original shipped default — on a host that
  never exported the variable.

## [0.2.0] - 2026-08-01

### Breaking

- The default metrics port moves from `9447` to `9448`. `kemp_exporter` and
  `nsr_exporter` both defaulted to `9447` and could not run on the same host;
  `nsr_exporter` is the older repo and keeps it. Update your Prometheus scrape
  configuration and any published container port mapping, or pin
  `server.port: "9447"` in your own `config.yaml` to keep the old behaviour. See
  [ADR 0009](docs/adr/0009-always-200-probes-and-port-9448.md).

### Changed

- `/health` now always answers `200`. It previously returned `503` before the
  first collection cycle and whenever the snapshot went stale, which made it
  unsafe as an orchestrator probe target — a liveness probe would restart an
  exporter that was merely starting up. The starting/stale verdict is unchanged;
  it is now reported in the response body (`starting: …`, `stale: last collection
  Ns ago`, or `ok`) instead of the status code.
- The container base image drops its `alpine:3.22` pin for `alpine:latest`,
  matching the rest of the exporter family.

### Added

- `/livez` and `/readyz` endpoints, both always `200`, both reading no exporter
  state at all. These are the endpoints orchestrator probes should target;
  `/health` remains the diagnostic endpoint. Neither probes `/metrics`, which
  would render the full exposition on every tick and can block behind a slow
  collection cycle.
- `HEALTHCHECK` in both `Dockerfile` and `Dockerfile.goreleaser`, and a matching
  `healthcheck:` in `docker-compose.yml` and `docker-compose.ghcr.yml`, all
  probing `http://127.0.0.1:9448/livez` on a 30s interval with a 5s timeout.

## [0.1.0] - 2026-07-31

### Added

- Initial implementation: dual-transport (XML/JSON) collection with runtime
  detection and a single derivation layer over both.
- Snapshot-based collection loop decoupling backend API load from scrape/export
  frequency; Prometheus `/metrics` and OTLP export paths render from the same
  immutable snapshot.
- 33-metric catalog covering target reachability, appliance-wide CPU/memory/TPS/
  traffic totals, per-interface counters, and per-virtual-service/per-real-server
  status, connection, and traffic metrics.
- `kemp_exporter_build_info` constant-1 metric for build/version identification.
- Config hot reload via `SIGHUP` and a directory-level file watch, fail-safe on a
  malformed config file.
- GoReleaser-driven release pipeline: cross-compiled binaries, checksums, a
  CycloneDX SBOM per release, a multi-arch GHCR image, and an optional Homebrew
  cask.
- Docker Compose demo stack (build-from-source and GHCR variants) with a
  provisioned Grafana overview dashboard and Prometheus alert rules.
- systemd unit with a hardened sandbox profile and `SIGHUP`-mapped
  `systemctl reload`.
- Full documentation site (MkDocs Material): metric catalog, dashboards guide,
  Docker/systemd deployment guides, and eight architecture decision records.

### Known limitations

- No LoadMaster appliance was available during development; every wire-level
  field path not directly documented by Kemp's own API reference is marked
  **unconfirmed** in `docs/metrics.md` pending live validation (see that
  document's live-validation checklist).
- No disk-utilization metric: the LoadMaster REST surface collected here has no
  identified equivalent to Grafana dashboard 12160's `dskAvail` panel.
- Extended surface (SubVS statistics, HA/cluster state, WAF counters, TLS
  certificate expiry) is deferred; certificate expiry is the highest-value
  addition for a load balancer and the leading candidate for the next release.
