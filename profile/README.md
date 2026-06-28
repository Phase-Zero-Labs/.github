# Phase Zero Labs

Tooling and research for organoid-based biology — imaging, histology, toxicity,
and the data pipelines and apps around them.

## Conventions

Repositories in this org follow a few simple, automated conventions so that both
people and coding agents can navigate them:

- **Naming** — every repo is prefixed: `td-` (Tissue Dynamics), `pzl-` (Phase
  Zero Labs), `shared-` (shared tooling/templates), `402-` (legacy/archived).
- **Topics** — each repo carries a `type` (research / tool / app /
  infrastructure / ...) and a `status` (active / maintenance / exploratory / ...).
- **AGENTS.md** — each repo has an `AGENTS.md`: the one-page map of what it is,
  how to run and test it, and where the danger zones are.
- **Pull requests** — we prefer landing changes via PR for a clean history.

These are checked weekly by
[shared-org-maintenance](https://github.com/Phase-Zero-Labs/shared-org-maintenance).

## Starting a new repo

Create from a template so it's compliant on day one:

- `shared-python-starter` / `td-python-template` — Python projects
- `pzl-dss-template` — DSS-catalogued data/analysis projects
- *(coming)* a Hono + SolidJS + Cloudflare Workers starter for internal tools
