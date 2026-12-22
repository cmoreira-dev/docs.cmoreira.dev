# Product: public platform notes

**What:** a public, bilingual (PT-BR and EN) site with high-level notes on a homelab platform: architecture patterns,
decisions with their trade-offs, lessons learned, conventions and short abstract case studies.

**For whom:** engineers and recruiters who want to see how the platform is designed and why, and the owner, as a
record of reasoning worth sharing.

**What good looks like:**
- every page reads on its own, in both languages, with generic diagrams and placeholders;
- nothing on it helps an attacker or leaks a product's plans (see the policy in `AGENTS.md`);
- detail lives in each repo's private docs; this site links ideas, not internals.

**Out of scope:** detailed technical docs, runbooks, endpoints, roadmaps, backlogs and any operational identifier.

This file is repo memory: it is excluded from the published site (`exclude_docs` in `mkdocs.yml`).
