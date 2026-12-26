# Contributing

> **Experimental scaffold — not a production service.** `eshu-ingester`
> is a prototype for experimenting with Eshu's intake step. It is not
> yet accepting production traffic, and no production Eshu system sends
> work to it. Contributions should keep it that way: no servers,
> queues, storage, schedulers, or production wiring without a reviewed
> decision that explicitly approves it.

This repo holds a Go module (`github.com/eshu-hq/eshu-ingester`, Go
1.26.11 per the `go` line in [go.mod](go.mod)) with a small batching
library (`internal/intake`) and a one-shot command (`cmd/ingester`).
There are no third-party dependencies — standard library only.

## Local verification

Run `make ci` before every push. It runs the local equivalents of the
CI `lint`, `test`, and `race` lanes using the Go version in
[go.mod](go.mod):

- `make lint`: `go vet ./...`, `golangci-lint run ./...`,
  `golangci-lint fmt --diff ./...`, `go mod tidy -diff`, the 500-line
  `.go` file cap (`git ls-files '*.go'`), and `actionlint` for workflow
  files.
- `make test`: `go build ./...` and `go test ./... -count=1`.
- `make race`: `go test ./... -race -count=1 -covermode=atomic
  -coverprofile=coverage.out` followed by the coverage floor check.

For a quick focused run while iterating, use `go test ./... -count=1`.
Shell scripts must pass `shellcheck` (enforced by the `shell` lane).
Optional git hooks live in [.pre-commit-config.yaml](.pre-commit-config.yaml)
(`pre-commit install --install-hooks`).

## Linting and file-size rules

[.golangci.yml](.golangci.yml) enables the shared organization linter
set (`govet`, `staticcheck`, `ineffassign`, `unused`, `errcheck`) and
the `gofumpt` formatter. There are no lint baselines, no new-code-only
mode, and no per-line exclusion rules (only the shared
`std-error-handling` and `common-false-positives` presets). To run an
uncapped recount locally:

```sh
golangci-lint run --max-issues-per-linter 0 --max-same-issues 0 ./...
```

Every `.go` file is capped at 500 lines. Split a file before it crosses
500 lines instead of working around the check.

## CI lanes and branch protection

[.github/workflows/ci.yml](.github/workflows/ci.yml) is a thin caller
over the pinned shared workflow
`eshu-hq/.github/.github/workflows/go-collector-ci.yml` (`v2`). Check
runs nest as `go-ci / <lane>`, and branch protection requires
`go-ci / ci-complete`, so lane names are frozen:

| Lane | Pull-request trigger |
| --- | --- |
| `go-ci / lint` | Go sources, dependency files (`go.mod`, `go.sum`, `.golangci.yml`), workflow changes, or unclassified files |
| `go-ci / test` | Same as `lint`, plus fixtures (`testdata/**`, JSON, YAML, and example files) |
| `go-ci / race` | Same as `lint`, plus atomic coverage reporting and the coverage floor check |
| `go-ci / shell` | Shell script changes (`**/*.sh`) |
| `go-ci / image` | `Dockerfile`, `.dockerignore`, Go sources, or workflow changes (verifies digest pins and builds without pushing) |
| `go-ci / govulncheck` | Dependency file changes (`-scan package` mode) |
| `go-ci / gosec` | Go sources, dependency files, or workflow changes (advisory on PRs; fails scheduled runs) |
| `go-ci / actionlint` | Workflow changes (`.github/workflows/**`) |
| `go-ci / ci-complete` | Always; fails if any required lane fails, passes on legitimate skips |

`go-ci / boundary` stays disabled (`run-boundary: false`) while keeping
the upstream lane name reserved.

Pull requests select lanes by path class. Unclassified files fail closed
and run `lint`, `test`, and `race`. Docs-only PRs (`**/*.md`,
`LICENSE*`) run no lane and stay mergeable through
`go-ci / ci-complete`. Pushes to `main`, the weekly schedule, and manual
`workflow_dispatch` runs execute every enabled lane.

## Coverage floor

The `race` lane fails below the statement coverage floor (`100.0` in
both [Makefile](Makefile) `COVERAGE_FLOOR` and
[.github/workflows/ci.yml](.github/workflows/ci.yml) `coverage-floor`),
measured in `-covermode=atomic` with `go tool cover -func=coverage.out`.
The floor may only rise. Never lower it, exclude packages silently, or
delete assertions to move the number.

## Container image, supply chain, and fixtures

PR lanes never touch live systems: tests run against local fakes or
`testdata/` fixtures.

[Dockerfile](Dockerfile) builds a static pure-Go binary
(`CGO_ENABLED=0`, `-trimpath`) from digest-pinned bases
(`golang:1.26.11-alpine` and
`gcr.io/distroless/static-debian12:nonroot`). Keep every `FROM` line
pinned to a `@sha256:` digest, and re-resolve digests with
`docker buildx imagetools inspect <ref>` when bumping a base image.

On scheduled runs, `gosec` findings fail `go-ci` so the
`scheduled-findings` job opens or updates a weekly tracking issue. On
non-PR events (`push`, `schedule`, `workflow_dispatch`), `gosec-sarif`
uploads the `gosec-ingester` SARIF report to the Security tab; fork PRs
stay read-only and skip that upload.
[.github/dependabot.yml](.github/dependabot.yml) proposes grouped weekly
updates for `gomod` and `github-actions`.
