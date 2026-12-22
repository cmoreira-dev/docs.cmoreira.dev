# docs.cmoreira.dev: public platform notes

Public site (MkDocs Material, PT-BR default + EN twin via `.en.md`), published at docs.cmoreira.dev: high-level notes
on a homelab platform (patterns, decisions with trade-offs, lessons learned, abstract case studies). This repo is
**PUBLIC**: source, history and every branch are visible. Treat every commit as published.

## Map

| Path | What |
|---|---|
| `docs/` | the published pages (`x.md` PT-BR + `x.en.md` EN twin) and `assets/` (CSS, fonts, images) |
| `docs/PRODUCT.md`, `docs/LOG.md`, `docs/adr/` | this repo's own memory; excluded from the site (`exclude_docs` in `mkdocs.yml`) |
| `mkdocs.yml` | site config, `nav:`, i18n `nav_translations`, `exclude_docs` |
| `overrides/` | MkDocs Material template overrides |
| `CNAME` | custom domain of the GitHub Pages site |
| `.github/workflows/public-guard.yml` | secret scan (gitleaks) and private-identifier patterns, on every PR |
| `.github/workflows/ci.yml` | `mkdocs build --strict` on every PR |
| `.github/workflows/deploy-docs.yml` | build and deploy to GitHub Pages on push to `main` |

## Gates

```bash
python3 -m venv venv && ./venv/bin/pip install -r requirements.txt
./venv/bin/mkdocs build --strict      # CI runs the same (ci.yml); public-guard runs on every PR
```

## Public documentation policy

Target model:
1. **Each repo owns its detailed technical documentation** (architecture, diagrams, runbooks, configs, endpoints,
   decisions, backlog, roadmap) in its own private `docs/`, next to the code.
2. **This site is high-level only**: platform overview, patterns, decisions with trade-offs, lessons learned,
   simplified generic diagrams, conventions. Products appear only as short abstract case studies. Do not duplicate
   repo-level detail here.

PUBLIC (keep and improve): overview, architecture patterns, decisions with trade-offs, lessons learned, generic
diagrams, conventions, how-tos written with placeholders.

NOT PUBLIC (belongs in each repo's own docs):
- Detailed technical docs and detailed diagrams of any component or app.
- Product content: roadmap, backlog, brand, pricing, customers, provider setup (e.g. email), API endpoints and
  internals of any app.
- Operational identifiers: IPs/CIDRs, internal hostnames and subdomains, secret paths (SSM/ESO), cloud account /
  tenant / subscription IDs, observability stack/instance names, tokens or where credentials are stored, private
  repo names.
- Open security issues or known vulnerabilities (publish only after fixed, framed as a lesson).

Placeholders: `<app>.example.dev`, `<node-ip>`, `/<scope>/<secret>`, "App A".

**Before committing, list every concrete identifier added in the diff and confirm none is in the NOT PUBLIC list.**
The `public-guard` workflow enforces part of this; it is a backstop, not a substitute. The same policy applies to
`AGENTS.md`, `docs/PRODUCT.md`, `docs/LOG.md` and `docs/adr/`: excluded from the site, but still public in the repo.

## Conventions

- Every page has a PT-BR file (`x.md`) and an EN twin (`x.en.md`) with the same structure. New page: add it to
  `nav:` and its title to `plugins.i18n.languages[en].nav_translations` in `mkdocs.yml`.
- Design: light theme only, no color-scheme toggle (owner decision). The RapportHub design system lives in
  `docs/assets/css/rh-tokens.css` + `rh-components.css` (copied verbatim from the system; replace both when it
  changes) and `rh-material.css` (maps them onto MkDocs Material). Rules: header stays light (never `encontro`), no
  shadows, `acao` for links, coral only as brand marker. Change tokens there, not per page.
- Fonts: Plus Jakarta Sans + Source Serif 4, self-hosted (OFL licences in `docs/assets/fonts/`).

## Guardrails

- Branch + PR; never push to `main` without saying so. Pushes need the owner's explicit OK.
- `.agents/protected-paths.txt` lists what needs a human: CI and the public guard, site config and templates, the
  custom domain, the agent files.

## Docs and memory

- [docs/PRODUCT.md](docs/PRODUCT.md), [docs/adr/](docs/adr/), [docs/LOG.md](docs/LOG.md) (repo memory, not published).
- Feature specs in [specs/](specs/); evals in [evals/](evals/README.md).
- Skills: `.agents/skills/` (`write-spec`, `start-task`, `finish-task`).
