# 1. Adopt the AI-native repo layout

- **Status:** accepted
- **Date:** 2026-12-22

## Decision

This repo follows the org's AI-native layout: `AGENTS.md` is the single brief, with `CLAUDE.md` and
`.github/copilot-instructions.md` as pointers; shared skills in `.agents/skills/`; risky paths in
`.agents/protected-paths.txt`, enforced by `agent-guard` and ai-review; specs in `specs/`; memory in `docs/`
(`PRODUCT.md`, `adr/`, `LOG.md`); evals indexed in `evals/`. A `ci.yml` builds the site with `--strict` on every pull
request (before, only the deploy on `main` did).

Context, consequences and alternatives: the org decision,
[cmoreira-dev/.github ADR 0001](https://github.com/cmoreira-dev/.github/blob/main/docs/adr/0001-ai-native-repo-layout.md).

## Consequences here

- `docs/` is also the published site, so the memory files are excluded with `exclude_docs` in `mkdocs.yml`. They stay
  public in the repo and follow the same public documentation policy.
- Moving them out of `docs/` was rejected: every repo keeps the same paths, so agents and the layout check find them.
