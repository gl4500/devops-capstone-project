# AGENTS.md: devops-capstone-project

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
An "accounts" microservice built from the IBM DevOps capstone template (Flask, SQLAlchemy, Postgres). Course work.

## Scope
- Work only inside this repository.
- Course or lab material: keep changes within the exercise; don't restructure the template.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Python 3.9 (Dockerfile `python:3.9-slim`) | The dev container uses an older Ubuntu image |
| Dependencies | `requirements.txt`: mostly exact pins; Flask-Talisman and Flask-Cors are unpinned | No lock file; preserve/report the gap without installing or updating packages under documentation authority |
| Tests | `make tests` (nose with coverage, `--cover-package=service`) | Needs a verified isolated disposable Postgres database; tests use DATABASE_URI and delete Account rows. `make db` is not an isolation guarantee |
| Lint / SAST | `make lint` (flake8) |  |
| Hooks | none |  |
| CI | `.github/workflows/ci-build.yaml` on push/PR to `main`, with a Postgres service |  |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- `make push`, `make cluster`, `make tekton` and `make clustertasks` change a registry or cluster. Run them, or apply `deploy/` and `tekton/` manifests, only with operator authorization.
- `bin/setup.sh` changes the machine and must be sourced. Don't run it without operator authorization.
- Database passwords in config and CI are throwaway test values. Never replace them with real credentials in tracked files.
- Before tests, verify DATABASE_URI selects an authorized disposable test database, never a shared/live database. Check container/volume and port ownership. Makefile `db` creates `postgresql` but `dbrm` targets `postgres`; do not run cleanup blindly or remove existing containers/volumes. Record this mismatch as drift, without changing the machine or Makefile under this docs task.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`, `Makefile`, `deploy/`, `tekton/`.
