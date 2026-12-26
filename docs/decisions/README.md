# Decisions

Architecture decision records (ADRs) for eshu-ingester. An ADR captures
one decision, why we made it, and what it costs us.

## Format

One file per decision: `ADR-NNNN-short-title.md`, numbered in order.
Each ADR uses these sections:

- **Status** — proposed, accepted, superseded (link the replacement).
- **Context** — the forces at play, in plain language.
- **Decision** — what we chose.
- **Consequences** — what gets easier, what gets harder.

Keep it short. Link to code and docs instead of restating them.

## Index

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-0001](ADR-0001-skeleton-no-cutover-authority.md) | Ship an experimental scaffold first; it is not yet accepting production traffic | superseded by ADR-0002 |
| [ADR-0002](ADR-0002-retire-skeleton-keep-core-ingester.md) | Retire skeleton without repurposing; stop `main`-push `:latest` image publishing | accepted |
