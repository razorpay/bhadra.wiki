# Agent Readiness Score — razorpay/bhadra

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

---

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /24 | 0.0% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /15 | 0.0% | Not Ready |
| **Aggregate** | **0** | **/67** | **0.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days; excluded from denominator)`

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 21 failures, 5 warnings — AGENTS.md missing, .agents/ missing, no .claude/ dir |
| C2 | Codebase navigability | 0 | 4 | 0% adjusted coverage — `dojo/management/commands/` (26 files) is a genuine gap; unittests dirs excluded as test code |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; Freshness Score: 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | No Sonar project found for bhadra; no GitHub Actions CI |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No Sonar SLIT project found |
| T1 (E2E) | E2E coverage | 0 | 5 | No Sonar E2E project found |
| T2 | API & gRPC contract docs | 0 | 5 | No go.mod (not gRPC), no swagger/openapi files found |
| T3 | Devstack v2 readiness | 0 | 6 | No `dev/bhadra/` in kube-manifests; no helmfile.yaml in service repo; k8s/ has plain Helm chart only |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (service not deployed on devstack dev-serve) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs in last 7 days |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; no GitHub Actions workflows |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (all 3 lookup passes exhausted) |
| D3 | CI speed & build hygiene | 0 | 3 | No repo-owned CI jobs; only platform check (semgrep) found across last 5 merged PRs |
| D4 | Take-it-live config | 0 | 1 | No `take-it-live.yaml` found |

---

## Summary

Bhadra (a Django-based vulnerability management tool) scores 0/67 (0.0%) — **Not Ready** across all three pillars. The repo has no agent infrastructure whatsoever: no AGENTS.md, no CLAUDE.md, no `.agents/` or `.claude/` directories, and no GitHub Actions CI workflows. Testing is entirely unmeasured with no Sonar integration, and the service has no devstack presence or spinacode deployment pipeline. The single highest-leverage fix is to run the `agent-ready` plugin to generate AGENTS.md, `.agents/skills/repo-skill/` context modules, and `.claude/settings.json` — this alone would unlock C1, C2, C3, D1, and set the stage for CI integration. After that, wiring up GitHub Actions with Sonar coverage reporting would address the entire Testing pillar.

---

*Cloned to `/tmp/agent-readiness-score-bhadra` — re-run after changes are pushed.*
