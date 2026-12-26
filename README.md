# eshu-ingester: experimental scaffold, not a production service

> **Retired experimental scaffold — pending archival (see [ADR-0002](docs/decisions/ADR-0002-retire-skeleton-keep-core-ingester.md) and [#35](https://github.com/eshu-hq/eshu-ingester/issues/35)).** Production
> deployments run the `eshu` core ingester in
> [eshu-hq/eshu](https://github.com/eshu-hq/eshu) alongside the extracted
> [eshu-hq/eshu-collector-git](https://github.com/eshu-hq/eshu-collector-git)
> satellite. This repo is a
> prototype for experimenting with Eshu's intake step (accepting
> incoming items and grouping them into batches). Do not deploy it, do
> not send it production traffic, and do not depend on it: today it
> holds only a small in-memory batching library and a one-shot command
> that accepts a single item ID and exits. Nothing here listens on a
> port, reads a queue, or stores anything, and no production Eshu
> system sends work to it. Please read this README as "what the seed
> code proves", not as a service you can point traffic at.

In one line: `internal/intake` validates items and groups them by count
or age, and `cmd/ingester` admits exactly one item per run and reports
the result as its exit code.

```mermaid
flowchart LR
    S["Future caller<br/>(not wired up in this repo)"] -->|"one item ID<br/>as a command argument"| B["ingester binary<br/>(this repo, skeleton)"]
    B -->|"exit code only:<br/>0 accepted · 1 failed · 2 bad usage"| S
    B -.->|"planned direction,<br/>not implemented"| D["Downstream Eshu<br/>fact processing"]
```

Today the only interface is "run the binary with one item ID, read the
exit code". The dashed arrow is why the repo exists. It isn't behaviour
you can use yet, and nothing in this tree runs the binary on a schedule
or from another service.

## How the five platform services fit together

`eshu-ingester` is the experimental scaffold in this picture: a planned
intake step that is not wired into production. The other four services
(and Eshu core) do the live work.

```mermaid
flowchart LR
    PROV["External Providers<br/>(GitHub, GitLab, AWS, GCP,<br/>Jira, PagerDuty, Bitbucket)"] -->|"signed webhooks"| WH["eshu-webhook<br/>(HTTP service)<br/>verifies & normalizes triggers"]
    WH -->|"POST /api/v1/webhook/intake/*"| CORE["Eshu core<br/>(intake API, reducer,<br/>graph & built-in host)"]
    WF["eshu-workflow<br/>(coordinator + claim-plane)<br/>plans runs & leases work claims"] -->|"leased claims"| EH["eshu-extension-host<br/>(standalone host)<br/>runs single-call collector-sdk/v1alpha1"]
    EH -->|"commit results & complete claim"| WF
    WF -.->|"claim & run coordination"| CORE
    CORE -->|"paginated collector-sdk/v1alpha3<br/>(via core extension host)"| SW["eshu-scanner-worker<br/>(CLI binaries)<br/>4 short-lived scanner programs"]
    SW -->|"stdout result pages"| CORE
    ING["eshu-ingester<br/>(experimental scaffold)<br/>in-memory batcher prototype"] -.->|"planned intake step,<br/>not wired in production"| CORE
```

Text version: External providers (GitHub, GitLab, AWS, GCP, Jira,
PagerDuty, Bitbucket) send signed webhooks to eshu-webhook, which
verifies and normalizes them and posts triggers to Eshu core's intake
API. eshu-workflow plans runs and leases work claims to
eshu-extension-host, which runs single-call collector-sdk/v1alpha1
collectors, commits results, and completes the claim back to
eshu-workflow; eshu-workflow coordinates claims and runs with Eshu core
(dashed). Eshu core drives eshu-scanner-worker, four short-lived scanner
programs, over paginated collector-sdk/v1alpha3 through its extension
host, and receives their stdout result pages. eshu-ingester, the
experimental in-memory batcher prototype, has a dashed arrow to Eshu
core as a planned intake step that is not wired in production.

## When it fits, and when it doesn't

Use it now only if you're developing or testing the intake seed itself,
say to work on the batcher rules or the repo's CI gates.

Don't deploy it expecting a service. There's no server, no health
endpoint, no input stream, and no persistence. A container run does
exactly what a local run does: accept or reject one ID, then exit.

## Shortest path in

You'll need Go 1.26.11 (the `go` line in [go.mod](go.mod)). The module
has no third-party dependencies. Build the binary first, because
`go run` would mask the exit codes and those are the whole point:

```sh
go build -o /tmp/ingester ./cmd/ingester
/tmp/ingester my-item-1   # accepted: exit code 0
echo $?
/tmp/ingester             # bad usage: exit code 2
```

[Concepts](docs/concepts/README.md) explains the batching rules and
the exact one-shot contract. [Run it](docs/guides/run-it.md) covers
the container run and what CI checks.

## Documentation

| Doc | What's in it |
| --- | --- |
| [Docs index](docs/README.md) | Every docs section, grouped — experimental-scaffold status up front |
| [Getting started](docs/getting-started/README.md) | Build the binary and run it once |
| [Guides](docs/guides/README.md) | Run it locally or in a container; work on the batcher |
| [Concepts](docs/concepts/README.md) | The batching rules, the one-shot exit-code contract, and where the code stops today |
| [Reference](docs/reference/README.md) | Exit codes, library errors, and the (short) config surface |
| [Diagrams](docs/diagrams/README.md) | Every diagram, each with a plain-text version |
| [Contributing](CONTRIBUTING.md) | Local gates, CI lanes, and the coverage-floor rule |

## Related repos

[Eshu core](https://github.com/eshu-hq/eshu) is where fact processing
lives today, and where this component's tracking issues live. Nothing
calls this repo yet and it calls nothing back: [go.mod](go.mod) declares
no requirements at all, and the code uses only the Go standard library.
See [Start Here](https://github.com/eshu-hq/eshu/blob/main/docs/public/start-here.md) and the
[Repository Map](https://github.com/eshu-hq/eshu/blob/main/REPOSITORIES.md) for the full org layout.

## Development

Run `make ci` before you push. It covers vet, lint, format, a tidy diff,
the 500-line file cap, the tests, and the race suite with its coverage
floor. For a quick focused run, `go test ./... -count=1` is enough.

## Contributing, security, and licence

See [CONTRIBUTING.md](CONTRIBUTING.md). The license is MIT; see [LICENSE](LICENSE). Report security problems
privately through [GitHub Private Vulnerability Reporting](https://github.com/eshu-hq/eshu/security/advisories/new); see the [organization security policy](https://github.com/eshu-hq/.github/blob/main/SECURITY.md). Do not open a public issue for a vulnerability.
