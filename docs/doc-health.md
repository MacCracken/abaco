---
name: Abaco Documentation Health
description: Living ledger of doc currency in the abaco repo — what each document is for, when it was last brought up to date, and what is stale
type: state
---

# Documentation Health — abaco

> **Last refresh**: 2026-12-24 (2.11.0). Every document was last read in full in the
> 2.9.1 audit.
>
> **Scope**: this repository: the `docs/` tree and the root documents. The vendored
> stdlib (`lib/`) is documented in cyrius.

A ledger, not a one-time audit: rewrite a row when its document is touched. What
shipped is in [`CHANGELOG.md`](../CHANGELOG.md), live figures are in
[`development/state.md`](development/state.md), and open work is in
[`development/roadmap.md`](development/roadmap.md).

**50 markdown documents.** 29 current, 21 evergreen or dated (12 audits, 5 closed
issues, the ADR template, two ADRs that only record a decision, the code of
conduct), 0 stale.

## Current documents

| Document | Brought up to date | Notes |
|---|---|---|
| `README.md` | 2.11.0 | Dependency snippet: `scripts/version-bump.sh` |
| `CHANGELOG.md` | 2.11.0 | Source of truth for changes |
| `CLAUDE.md` | 2.9.0 | Durable rules only |
| `CONTRIBUTING.md` | 2.9.1 | |
| `SECURITY.md` | 2.11.0 | Supported versions change with each minor |
| `ROADMAP.md` | 2.11.0 | Completed work; the forward plan is `development/roadmap.md` |
| `bench-latest.md` | 2.11.0 | Written by `scripts/bench-history.sh` |
| `docs/README.md` | 2.8.0 | Index |
| `docs/architecture.md` | 2.11.0 | Modules, data flow, error codes |
| `docs/benchmarks.md` | 2.11.0 | |
| `docs/development.md` | 2.11.0 | |
| `docs/mcp-tools.md` | 2.4.12 | The functions it names were checked at 2.9.1 |
| `docs/sources.md` | 2.11.0 | One entry per algorithm and constant |
| `docs/doc-health.md` | 2.11.0 | This ledger |
| `docs/guides/consuming-abaco.md` | 2.11.0 | An upgrade section per release that needs one |
| `docs/development/roadmap.md` | 2.11.0 | Open work only |
| `docs/development/state.md` | 2.11.0 | Every release |
| `docs/architecture/README.md` | 2.11.0 | Index |
| `docs/architecture/001-token-storage-layout.md` | 2.11.0 | |
| `docs/architecture/002-expression-depth-bound.md` | 2.11.0 | |
| `docs/architecture/003-unit-registry-hashing.md` | 2.9.1 | |
| `docs/architecture/004-miller-rabin-witness-bound.md` | 2.9.1 | |
| `docs/architecture/005-operator-precedence.md` | 2.11.0 | A new operator goes into its table |
| `docs/adr/README.md` | 2.11.0 | Index |
| `docs/adr/0002-eval-pow-precision-fast-path.md` | 2.9.1 | Accepted, with updates |
| `docs/adr/0003-deterministic-miller-rabin.md` | 2.9.1 | Accepted, with updates |
| `docs/adr/0005-exact-evaluation.md` | 2.11.0 | Accepted, with updates |
| `docs/adr/0006-special-functions.md` | 2.10.0 | Accepted |
| `docs/adr/0007-comparison-logic-and-bits.md` | 2.11.0 | Accepted |

## Evergreen and dated documents

- `CODE_OF_CONDUCT.md`, `docs/adr/template.md`,
  `docs/adr/0001-dist-bundle-distribution.md`,
  `docs/adr/0004-error-handling-defer-sakshi.md`.
- `docs/audit/*.md`: one report per audit. A new audit writes a new file; none is
  edited afterwards.
- `docs/development/issues/*.md`: five filed issues, closed by 2.9.0.

## When to refresh

- A release touches `state.md`, `CHANGELOG.md`, this ledger's rows for the documents it
  changed, and `README.md` through the bump script.
- An audit checks that every function named in a current document exists, and that
  every relative link resolves.
