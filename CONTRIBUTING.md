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

## Local gates

`make ci` runs the same `lint`, `test`, and `race` lane commands CI
runs. Run it before every push. `go.mod` is the version of record and
CI installs exactly that. `make lint` also runs `actionlint` for
workflow changes.

Shell scripts pass `shellcheck` (see the `shell` lane).

## CI lanes

Job names are frozen because branch protection requires `ci-complete`:

| Lane | Runs when |
| --- | --- |
| `lint` | Go sources or module changes, workflow changes, or anything unclassified |
| `test` | Above, plus fixtures and config the tests read |
| `race` | Same inputs as `test`, plus a coverage artifact and floor check |
| `shell` | Shell script changes |
| `image` | `Dockerfile` / `.dockerignore`, Go sources, or workflow changes (build only, no push) |
| `govulncheck` | Dependency changes, pushes to `main`, weekly schedule, manual dispatch |
| `gosec` | Go, dependency, or workflow changes; pushes to `main`; weekly schedule. Advisory; SARIF to the Security tab |
| `ci-complete` | Always; fails on any needed lane failure, passes on legitimate skips |

Docs-only PRs run no lane and stay mergeable through `ci-complete`.
A manual `workflow_dispatch` run records every lane; the weekly schedule
runs `govulncheck` and `gosec` only.

## Coverage floor

The `race` job fails below `COVERAGE_FLOOR` in `ci.yml` (currently
`100.0` in the `Makefile`, measured from the `internal/intake`
baseline). The floor may only rise. Never lower it, exclude packages
silently, or delete assertions to move the number.

## Fixture-only CI

PR lanes never touch live systems: tests run against `testdata/`
fixtures. Keep base images digest-pinned when a `Dockerfile` lands.
