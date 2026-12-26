# ADR-0001: Skeleton first, not yet accepting production traffic

## Status

Superseded by [ADR-0002](ADR-0002-retire-skeleton-keep-core-ingester.md).
Previously accepted and recorded in [CONTRIBUTING.md](../../CONTRIBUTING.md):
this experimental scaffold is not yet accepting production traffic, and no
production Eshu system sends work to it.

## Context

Intake needs its own home outside Eshu core, but the real component —
reading input over time, handing batches downstream — is a bigger
build than one step. Landing CI gates, a validated batcher, and a
one-shot command first proves the repo's plumbing without pretending
to be a service.

## Decision

Ship the smallest honest seed: `internal/intake` validation + batching
and a `cmd/ingester` one-shot CLI whose whole contract is its exit
code. No server, queue, or storage. Call it an experimental scaffold
everywhere: it is not yet accepting production traffic, and it must
stay that way until a reviewed decision explicitly approves production
wiring.

## Consequences

- Docs must never describe deployable behaviour. If a page sounds like
  a service manual, it's wrong.
- The batcher rules get exercised by library tests, since the binary's
  limit is 1 item (see [Concepts](../concepts/README.md)).
- A future ADR must supersede this one before any production wiring.
