# Agent Readiness Score — razorpay/bhadra

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

# Agent Readiness Score — razorpay/bhadra

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0.0% | Not Ready |
| Testing | 1 | /30 | 3.3% | Not Ready |
| CI/CD | 0 | /14 | 0.0% | Not Ready |
| **Aggregate** | **1** | **/58** | **1.7%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 21 failures; AGENTS.md and .agents/ both absent |
| C2 | Codebase navigability | 0 | 4 | 1 genuine gap: `dojo/management/commands/` (26 src files — meaningful domain commands); 0 dirs covered → 0% adjusted coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs; no sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project; no .github/workflows |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC; no wiki history |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC; no wiki history |
| T2 | API & gRPC contract docs | 1 | 5 | `drf_yasg==1.20.0` in requirements.txt — runtime Swagger via DRF; no committed static spec |
| T3 | Devstack v2 readiness | 0 | 5 | No helmfile.yaml; no `dev/bhadra/` in kube-manifests; k8s/ Helm chart is production-only |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — no devstack data (7d) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — no argo_workflows_e2e_status_total data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/`; no .github/workflows directory |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — no v3/bhadra/ or top-level bhadra/ in spinacode |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no .github/workflows; no CI pipeline |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (surface evidence only from test fixtures/docs, not production code); dashboard: no; alert: no |

## Summary

`bhadra` (Razorpay's vulnerability management tool, Django/Python) scores **Not Ready** (1/58, 1.7%) across all three pillars. The service has no CI/CD pipeline, no agent-ready context setup, no devstack integration, no SonarQube or MCC coverage tracking, and is absent from Spinacode. The only signal above zero is `drf_yasg` providing runtime Swagger generation (T2 = 1). The single highest-leverage fix is establishing a CI foundation with `.github/workflows` — this unlocks D3 improvements, SonarQube coverage, and paves the way for devstack onboarding.

---
BASELINE_METRICS_PRESENT: NO
BASELINE_DASHBOARD_PRESENT: NO
BASELINE_ALERT_PRESENT: NO
D5_SCORE: 0
D5_REASON: All detected surface evidence originates from test fixtures and documentation, not production instrumentation code.
