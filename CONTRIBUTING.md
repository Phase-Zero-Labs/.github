# Contributing

These conventions apply org-wide and are checked weekly by
[shared-org-maintenance](https://github.com/Phase-Zero-Labs/shared-org-maintenance).

## Pull requests

- **Prefer landing changes via PR** for a clean, reviewable history. PRs don't
  require an approval to merge, so you or your agent can self-merge — the value
  is the record, not a gate.
- Keep PRs small and focused. Fill in the PR template.
- Where a `ci` status check exists, let it pass before merge.

## Branch naming

- `feat/<short-desc>` — new functionality
- `fix/<short-desc>` — bug fixes
- `chore/<short-desc>` — maintenance, deps, config
- `agent/<short-desc>` — agent-generated work (so it's easy to spot)

## Repository hygiene

Every repo should have:

- a prefix: `td-` / `pzl-` / `shared-` / `402-`
- a `type` topic and a `status` topic
- a meaningful description
- a `README.md` and an `AGENTS.md` (the agent/onboarding map)
- at least one assigned owner

The fastest way to start compliant is to create from a template repo.

## Agents

Treat coding agents as contributors: they branch, open PRs, and keep `AGENTS.md`
current. Keep `AGENTS.md` short and accurate — it's the first thing an agent
reads in a repo.
