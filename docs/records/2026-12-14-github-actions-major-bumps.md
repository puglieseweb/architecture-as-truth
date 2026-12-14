# The pinned GitHub Actions move to their current majors

**Date:** 2026-12-14
**Actor:** Claude (Opus 5.5), at Emanuele Pugliese's request ("yes", 2026-12-14, to rebasing Dependabot's pull request, adding its record and merging it when green)

## Merged
| PR | Title |
|---|---|
| https://github.com/puglieseweb/architecture-as-truth/pull/12 | deps(actions): bump the actions group with 5 updates |

## What changed
Dependabot's weekly group moves the five commit-pinned actions in the two workflows to their current releases: `actions/checkout` 5.1.0 → 7.0.1, `actions/setup-python` 6.3.0 → 7.1.0, `actions/configure-pages` 5.0.0 → 6.0.0, `actions/upload-pages-artifact` 4.0.0 → 5.0.0 and `actions/deploy-pages` 4.0.5 → 5.0.1. Each stays pinned to a commit SHA with its version in the comment. The jobs, their steps and the site they publish are unchanged.

## Documents reconciled
- `.github/workflows/checks.yml`, `.github/workflows/pages.yml` — action pins updated
- `ARCHITECTURE-AS-TRUTH.md`, `agent/AGENTS.md`, `guides/`, `checks/`, `site/` — unchanged: no definition, rule, guide or check changed
