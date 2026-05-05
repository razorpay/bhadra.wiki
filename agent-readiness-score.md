# Agent Readiness Score — razorpay/bhadra

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 0 | /12 | 0% | Not Ready |
| **Aggregate** | **0** | **/53** | **0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E argo workflow runs in last 7d; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 21 failures, 5 warnings — no AGENTS.md, no .agents/, no .claude/ dir, no repo-skill |
| C2 | Codebase navigability | 0 | 4 | 3 dirs flagged; `dojo/management/commands/` (26 files) is 1 genuine gap; `dojo/unittests/` dirs excluded as test code; adjusted coverage 0% |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; freshness score 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% (no SonarQube project; no GitHub Actions CI) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% (not onboarded to MCC) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% (not onboarded to MCC) |
| T2 | API & gRPC contract docs | 0 | 5 | Python/Django app; no committed swagger/openapi files; no CI spec generation |
| T3 | Devstack v2 readiness | 0 | 5 | No dev/bhadra/ in kube-manifests; no helmfile.yaml; k8s/Chart.yaml present but not devstack-integrated |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (not on devstack) |
| T4 (E2E SR) | E2E test success rate | N/A | — | E2E SR: no runs in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no GitHub Actions workflows |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (v3 exact, app.json match, and generic grep all empty) |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A (no repo-owned CI; only nightly platform scheduled job, not PR-triggered) |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (surface hits only in scan/test data, not production code), dashboard: no, alert: no |

## Summary

Bhadra is a Python/Django security tooling repo (DefectDojo-based) that scores 0% aggregate — Not Ready across all three pillars. The repo has no agent infrastructure: no AGENTS.md, no `.agents/` or `.claude/` directories, and no GitHub Actions CI on pull requests, leaving testing coverage entirely unmeasured. All devstack and deployment pipeline signals are absent, meaning there is no automated path from code to running environment. The single highest-leverage fix is bootstrapping GitHub Actions CI with SonarQube coverage reporting, which would unlock T1 (UT) and D3 and create the foundation for progressive improvements in deployment automation and devstack onboarding.

---

*Cloned to `/tmp/agent-readiness-score-bhadra` — re-run after changes are pushed.*
