# Agent Readiness Score — razorpay/bhadra

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0% | Not Ready |
| Testing | 2 | /30 | 7% | Not Ready |
| CI/CD | 1 | /14 | 7% | Not Ready |
| **Aggregate** | **3** | **/58** | **5%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 21 failures — no AGENTS.md, no .agents/, no .claude/, no CLAUDE.md, no repo-skill; both AGENTS.md and .agents/ missing → score 0 |
| C2 | Codebase navigability | 0 | 4 | 0% adjusted coverage — 1 genuine gap: `dojo/management/commands/` (26 files, meaningful domain logic: dedupe, endpoint_migration, etc.); test dirs excluded as non-domain |
| C3 | Context freshness | 0 | 4 | Freshness Score 0/4 — no repo-skill docs with sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found; no .github/workflows CI configured |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC; no Coralogix MCC logs (forward+reverse patterns, 30d); no GH Actions MCC workflow; wiki history shows consistent 0% |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC; no Coralogix MCC logs; wiki history shows consistent 0% |
| T2 | API & gRPC contract docs | 1 | 5 | `drf_yasg==1.20.0` in requirements.txt — auto-generated runtime Swagger via DRF; no committed static openapi.yaml/swagger.yaml file |
| T3 | Devstack v2 readiness | 1 | 5 | v1 only — k8s/ Helm chart embedded in service repo; no dev/bhadra/ in kube-manifests; no helmfile.yaml |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — no kube deployment readiness data in nonprod for namespace=bhadra (7d); devstack not deployed |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: 0% — no argo_workflows_e2e_status_total data for service=bhadra (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no .github/workflows directory |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — no v3/bhadra/ folder, no app.json name match, no grep match across spinacode repo |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no .github/workflows; only platform semgrep scans run on PRs |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml found (Python/Django service) |
| D5 | Baseline-monitoring | 1 | 2 | metrics: yes (django-prometheus middleware conditionally enabled via DD_DJANGO_METRICS_ENABLED in dojo/settings/settings.dist.py + dojo/urls.py + requirements.txt), dashboard: no (not in vajra-iac/dashboards/prod/baseline/), alert: no (not in alert-rules/baseline-monitoring-inputs/) |

BASELINE_METRICS_PRESENT: YES
BASELINE_DASHBOARD_PRESENT: NO
BASELINE_ALERT_PRESENT: NO
D5_SCORE: 1
D5_REASON: django-prometheus middleware is genuinely wired into production settings (conditional on DD_DJANGO_METRICS_ENABLED), but no baseline dashboard in vajra-iac and no alert onboarding in alert-rules.

## Summary

Bhadra (Razorpay's DefectDojo-based vulnerability management platform, Python/Django) scores **Not Ready** (3/58, 5%) across all three pillars. The service has no CI/CD pipeline (.github/workflows absent entirely), no agent-ready context setup, no devstack v2 integration, no SonarQube or MCC coverage tracking, and is absent from Spinacode. The Testing pillar earns only 2 points from a runtime DRF Swagger spec (T2=1) and an embedded v1 Helm chart in the repo (T3=1). The single highest-leverage fix is establishing a `.github/workflows` CI pipeline — this immediately enables SonarQube UT coverage (T1-UT), unlocks D3 improvements, and provides the foundation to onboard to devstack v2 via kube-manifests; after that, adding AGENTS.md via the `agent-ready` plugin would close the entire Context pillar gap.

*Cloned to `/tmp/agent-readiness-score-bhadra` — re-run after changes are pushed.*
