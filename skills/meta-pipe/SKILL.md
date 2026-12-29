---
name: meta-pipe
description: "End-to-end automated systematic review and meta-analysis pipeline (11 stages: PICO protocol, literature search, dual AI screening, data extraction, RoB 2, pairwise/network meta-analysis in R, Quarto manuscript, PRISMA 2020, GRADE/CINeMA). Trigger when the user asks to run a meta-analysis, systematic review, evidence synthesis, forest plot, or network meta-analysis. Repo root: D:\\Software\\Apps\\meta-pipe."
---

# meta-pipe

Local installation (all on D:): `D:\Software\Apps\meta-pipe` (upstream `htlin222/meta-pipe`).
Wrapper with full PATH/env: `D:\Software\Apps\meta-pipe\bin\metapipe.cmd`.

## Environment
- Python 3.13 + uv 0.12.1; venv `D:\Software\Apps\meta-pipe\tooling\python\.venv` (31 packages synced)
- R 4.6.1 (`D:\Program Files\R\R-4.6.1\bin`), library `D:\AppData\Local\R\win-library\4.6` (core 15/15 + manuscript 6/6 installed)
- Quarto 1.11.10 (`D:\Software\Apps\quarto\bin`)
- JAGS: NOT installed (only needed for Bayesian network meta-analysis / `gemtc` / `rjags`)
- API keys: `D:\Software\Apps\meta-pipe\.env` (at least `PUBMED_API_KEY`; copy from `.env.example`, never commit)

## How to run
1. `cd /d D:\Software\Apps\meta-pipe`
2. `metapipe.cmd init --name <project-name>` → creates `projects/<name>/`; edit `projects/<name>/TOPIC.txt`
3. Read `AGENTS.md` and `ma-end-to-end/SKILL.md` in the repo; follow stage modules `ma-*/SKILL.md` in order (00→10)
4. Say "Start project <name>" to the coding agent; it runs feasibility then stage by stage, asking only for user decisions (databases, outcomes, effect measure, pairwise vs network)
5. Every stage writes auditable CSV/BibTeX/R/Quarto files under `projects/<name>/`

## Constraints
- Never install or write dependencies, caches, or outputs to C:.
- Statistics are deterministic in R (`meta`, `metafor`, `netmeta`); the LLM never computes numbers.
- Keep DOI/provenance for every extracted value; do not fabricate effect sizes or `rec_number`.
- Pairwise meta-analysis works out of the box; Bayesian NMA needs JAGS + `rjags`/`gemtc` (install only on user request).
