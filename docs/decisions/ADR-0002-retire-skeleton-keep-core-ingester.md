# ADR-0002: Retire skeleton, keep core ingester host

## Status

Accepted. Supersedes [ADR-0001](ADR-0001-skeleton-no-cutover-authority.md).
Refs `eshu-hq/eshu#13355` and `eshu-hq/eshu-ingester#35`.

## Context

Eshu's CGO tree-sitter parsing engine and Git repository collector were
extracted into `eshu-hq/eshu-parser` and `eshu-hq/eshu-collector-git` as
standalone satellites, while `eshu` core retains durable ingestion state
(selection, membership, webhooks, commit, and projection) in its pure-Go
`cmd/ingester`, `cmd/bootstrap-index`, and `cmd/collector-git` hosts.

This repository holds only a 3-file experimental intake scaffold with no
cutover authority under ADR-0001. Repurposing it would create a second
`eshu-ingester` alongside the deployed core ingester host, and its
`main`-branch image-publish trigger pushed a moving `:latest` skeleton
image on every documentation merge.

## Decision

- Do not repurpose `eshu-ingester` as a production service.
- Stop publishing `:main` / `:latest` / `:sha-*` GHCR images on `main`
  pushes in `.github/workflows/image-publish.yml` (keep `v*` tag publishing
  only).
- Track repository archival as an owner-only follow-up in
  `eshu-hq/eshu-ingester#35`.

## Consequences

- Merging documentation or maintenance updates on `main` no longer
  overwrites `ghcr.io/eshu-hq/eshu-ingester:latest`.
- Operators and contributors are directed unambiguously to `eshu-hq/eshu`
  (pure-Go core host) and `eshu-hq/eshu-collector-git` (Git satellite).
