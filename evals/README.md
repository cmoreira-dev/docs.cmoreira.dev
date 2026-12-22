# Evals

This repo ships no prompt or model instruction other than `AGENTS.md`, so it has no prompt evals.

What checks the content instead:

| Check | Where | Runs |
|---|---|---|
| Site builds, links and nav are valid | `mkdocs build --strict` | `ci.yml`, every PR |
| No secrets, no private identifiers | `public-guard.yml` (gitleaks + identifier patterns) | every PR and `main` |
| Agent layout (pointers, skills, memory files) | `agent-guard.yml` layout job | every PR |
