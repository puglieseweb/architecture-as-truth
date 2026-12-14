# The two workflow jobs are labelled as hosted by need

**Date:** 2026-12-14
**Actor:** Claude (Opus 5.5), at Emanuele Pugliese's request ("Allow them, labelled (Recommended)", 2026-12-14 19:34Z, for jobs that cannot run on the organisation's own runners)

## Merged
| PR | Title |
|---|---|
| https://github.com/puglieseweb/architecture-as-truth/pull/13 | ci: label the jobs that cannot run on our runners (ADR-151 Am.9 WAKE-3) |

## What changed
This repository is public, and a public repository cannot use the organisation's self-hosted runners, so its two jobs stay on GitHub-hosted runners. Each now carries the comment `# hosted by need: ADR-151 Am.9 — public repository` above its `runs-on:` line, the label the organisation's runner check (docs-company ADR-151 Amendment 9, brief amendment of 2026-12-14) accepts for such a job. The jobs are `checks.yml` › `test` and `pages.yml` › `deploy`. Nothing they run changed.

## Documents reconciled
- `.github/workflows/checks.yml`, `.github/workflows/pages.yml` — one comment line each
- `ARCHITECTURE-AS-TRUTH.md`, `agent/AGENTS.md`, `guides/`, `checks/`, `site/` — unchanged: no definition, rule, guide or check changed
