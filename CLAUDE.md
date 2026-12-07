# clustertop — Agent Instructions

## Build / test (copy-pasteable)

```bash
go build ./...
go vet ./...
go test ./...
```

CI's gate is the same two commands (`go vet ./...`, `go test -race ./...`).
CI belongs on the **ardenone-cluster Argo Workflows `ci` lane**; iad-ci is
retired (hard stop 2026-12-08) and nothing should depend on it. clustertop's
pipeline is **NEEDS-PORT on ardenone-cluster, tracked by declarat-33d4f455**
(`declarative-config/docs/spot-exit/ci-move-list.md` row 29), so until it is
ported no CI runs on push. Run the gate locally before committing — a failing
gate on `main` is a broken build for anyone who pulls.

## Commit conventions

Conventional-commit style subject (`feat(ui): ...`, `fix(fetch): ...`,
`chore(ci): ...`). Every commit that closes a tracked bead MUST carry a
trailer:

```
feat(ui): render per-cluster node table

Task: clustert-xxxx
```

Git identity for all commits in this repo:
```
user.email = github@jedarden.com
user.name  = jedarden
```

## Never-rules

- **Never add authentication, TLS, or credentials to the cluster HTTP client.**
  The read-only `kubectl-proxy` endpoints this tool polls are deliberately
  unauthenticated over Tailscale — adding auth fields to `k8sclient` implies a
  different, higher-privilege access path exists. It doesn't. If a cluster
  needs write access or secret data, that's a different tool, not this one.
- **Never import `k8s.io/client-go`.** This tool does exactly one thing —
  `GET /api/v1/nodes` — and client-go's discovery/RESTMapper/credential-plugin
  machinery has no use here. See `docs/research/` for the reasoning. Adding it
  back is a regression, not an improvement.
- **Never let one cluster's fetch block or crash the rest.** Every cluster
  fetch is wrapped in its own `context.WithTimeout`; a hung or unreachable
  cluster must degrade to a visible `UNREACHABLE` state for that cluster only.
  This is the whole point of the fault-isolation design — violating it in a
  "quick fix" reintroduces the exact failure mode the tool exists to avoid.
- **Never use `kind: Job` or `CronJob`** if this tool ever grows a
  cluster-deployed component (it currently has none — it's a CLI binary run
  directly). Standing org-wide rule; see `declarative-config/k8s/CLAUDE.md`.

## When blocked

Stop. Do not guess past a genuine blocker (missing credential, ambiguous
requirement, a cluster endpoint that doesn't match what `clusters.yaml`
claims). Leave a comment on the relevant bead describing exactly what's
missing, release the bead, and let a human or a later task resolve it. Do not
close a bead that doesn't meet its acceptance criteria.

## Tracker

Beads (`bead` CLI — bead-rs, per `.needle.yaml` `bead_cli.backend: bead-rs`)
live in this repo; bead IDs are `clustert-*` prefixed. Every task bead's
acceptance criteria are commands (`go build`, `go test ./path/...`, etc.) — a
task isn't done until the command it names actually passes.

If the store is broken or a fresh clone is missing `.beads/beads.db`, recover
from the durable checkpoint: `bead doctor` first (read-only without
`--repair`), then
`bead sync import-only --input .beads/checkpoint/forensic.jsonl --restore-into-empty --actor <you>`.
Never run a recovery command from the deprecated bead CLI against this
workspace — it fails as a generic SQLite schema error, and applying the other
tool's recovery recipe reinitializes the store with the wrong schema and
destroys live data. See the org CLAUDE.md "Beads (bead-rs CLI)" section for
the full gotcha list and the incident behind it.
