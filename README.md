# Scion (C#)

A server-centric version control system for agent fleets, implemented in C#. It reimplements the
model behind [Anthropic's Scion](https://www.anthropic.com/research/redesigning-source-control):
changesets in an append-only write-ahead log, all source-control operations (diff, blame, merge,
history) answered server-side, and a thin `scn` client that never clones the repository.

The goal: source control should never be the slowest step of an agent's loop, and adding parallel
agents should add no source-control contention.

## Status

Real and working: the core object model (changesets, SHA-256 content addressing, tree snapshots,
diff, three-way merge, merge-base, skip-graph), the ASP.NET Core server with 13 HTTP endpoints
(12 `/rpc/*` plus `/healthz`, mirrored in the OpenAPI document), and the `scn` thin client with
init, commit, status, log, diff and checkout. 28 feature PRs have landed; the suite
holds 574 passing tests across four test projects.

Honest gaps, still to build:

- **Bench** — `Scion.Bench` is a scaffold stub; no startup/commit-cost/parallel-contention
  scenarios yet.
- **WAL garbage collection** — the changeset log has a manual `Checkpoint()` API, but nothing
  invokes it: no automatic checkpointing or WAL truncation in the server loop.
- **CLI merge/rebase** — merge and rebase exist server-side (`/rpc/merge`, `/rpc/rebase`); the
  `scn` client has no commands over them yet.

The approved design lives in the project blueprint ("Scion in C#: a server-centric VCS for agent
fleets").

## Layout

| Area | Purpose |
|---|---|
| `src/Scion.Core` | Changeset/blob object model, SHA-256 content addressing, diff, merge, merge-base, skip-graph, derived-data engine |
| `src/Scion.Server` | ASP.NET Core minimal APIs: changeset creation, history/diff/blame queries, ref CAS, blob store |
| `src/Scion.Cli` | The `scn` thin client: init, commit, log, diff, checkout; bounded LRU cache |
| `src/Scion.Import.Git` | One-way git -> changeset import (LibGit2Sharp) |
| `src/Scion.Bench` | Performance harness: startup, commit cost, parallel-agent contention |
| `tests/Scion.Core.Tests` | Unit tests for the object model and its algorithms |
| `tests/Scion.Server.Tests` | End-to-end API tests via `WebApplicationFactory` |
| `tests/Scion.Cli.Tests` | End-to-end CLI flows against a test server |

## Build and test

Requires the .NET SDK pinned in [`global.json`](global.json) (.NET 10 LTS, `rollForward:
latestFeature`).

```bash
dotnet build
dotnet test
```

Run the server locally (once it does more than the scaffold). The server fails closed: it
refuses to start without a bearer token configured.

```bash
Scion__AuthToken=change-me dotnet run --project src/Scion.Server
```

## Conventions

- Nullable reference types enabled; warnings are errors (`Directory.Build.props`).
- File-scoped namespaces, enforced at build time via `.editorconfig` +
  `EnforceCodeStyleInBuild`.
- xunit for tests; conventional commits (`chore(scaffold)`, `ci`, `docs`, later `feat:`, `fix:`).
