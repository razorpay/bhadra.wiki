# Agent Readiness Score — razorpay/bhadra

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-04_

---

## Score Summary

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0.0% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /12 | 0.0% | Not Ready |
| **Aggregate** | **0** | **/54** | **0.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E argo workflow runs in last 7d; excluded from denominator)`

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 21 failures, 5 warnings — no AGENTS.md, no .agents/, no .claude/ dir, no repo-skill |
| C2 | Codebase navigability | 0 | 4 | 3 dirs flagged; `dojo/management/commands/` (26 files, meaningful domain logic) is 1 genuine gap; `dojo/unittests/` dirs excluded as test code; adjusted coverage 0% |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; freshness score 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | No SonarQube project found for bhadra; no GitHub Actions CI configured |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No MCC log found in Coralogix (either pattern); SLIT coverage = 0% |
| T1 (E2E) | E2E coverage | 0 | 5 | No MCC log found in Coralogix (either pattern); E2E coverage = 0% |
| T2 | API & gRPC contract docs | 0 | 5 | Not a gRPC service (no go.mod); uses drf_yasg dynamically (no committed swagger/openapi files); no CI swagger generation |
| T3 | Devstack v2 readiness | 0 | 6 | No `dev/bhadra/` in kube-manifests; no helmfile.yaml; k8s/ has a plain Helm chart — not devstack-v2 integrated |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No kube deployment readiness data for bhadra namespace; not on devstack |
| T4 (E2E SR) | E2E test success rate | N/A | — | No `argo_workflows_e2e_status_total` data (no runs in 7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; no GitHub Actions workflows in repo |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3 exact, app.json name match, and generic grep all returned nothing) |
| D3 | CI speed & build hygiene | 0 | 3 | No GitHub Actions workflows; only a nightly scheduled `Analysis / validation-job` (not PR-triggered); no repo-owned CI jobs on PRs |
| D4 | Take-it-live config | 0 | 1 | No `take-it-live.yaml` found |

---

## Summary

Bhadra (a Django-based vulnerability management tool) scores **0.0%** aggregate — **Not Ready** across all three pillars. The repo has no agent infrastructure whatsoever: no AGENTS.md, no CLAUDE.md, no `.agents/` or `.claude/` directories, and no GitHub Actions CI workflows on pull requests. Testing coverage is entirely unmeasured — no Sonar integration and no MCC onboarding. The service has no devstack presence, no spinacode deployment pipeline, and no take-it-live config. The single highest-leverage fix is to bootstrap the agent plugin (`agentfill` / `.agents/skills/repo-skill/`) to generate AGENTS.md and context modules — this would immediately unlock C1, C2, and C3. After that, adding GitHub Actions with Sonar coverage reporting would address the entire Testing pillar.

---

*Cloned to `/tmp/agent-readiness-score-bhadra` — re-run after changes are pushed.*
