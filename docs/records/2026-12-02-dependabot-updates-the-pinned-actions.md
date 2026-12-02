# Dependabot updates the pinned GitHub Actions

**Date:** 2026-12-02
**Actor:** Claude (Opus 5.5), at Emanuele Pugliese's request ("yes" to adding Dependabot updates for GitHub Actions wherever commit-pinned actions lack them)

## Merged
| PR | Title |
|---|---|
| https://github.com/puglieseweb/architecture-as-truth/pull/11 | Dependabot updates for GitHub Actions |

## What changed
This repository's workflows pin third-party actions to commit SHAs, and nothing moved those pins: a pin without an updater only ages. `.github/dependabot.yml` is new, with one `github-actions` entry: weekly, a single group for every action, at most three open pull requests. This follows docs-company ADR-267 Amendment 2, rule 9 (pin what the pipeline runs, and keep the pins moving).

## Documents reconciled
- `.github/dependabot.yml` — added
- `ARCHITECTURE-AS-TRUTH.md`, `agent/AGENTS.md`, `guides/`, `checks/`, `site/` — unchanged: no definition, rule, guide or check changed
