# SIU Parallel Engineering Delivery Plan
Parallel work uses isolated branches/worktrees, clear file ownership and reviewed integration—not uncontrolled simultaneous edits.

| Workstream | Modules | Deliverables | Dependencies |
|---|---|---|---|
| A Platform foundation | MOD-003, MOD-021, MOD-024 | IAM, repository conventions, CI/environment plan | Stack/hosting ADRs |
| B Public experience | MOD-001, MOD-002 | Sitemap, page templates, content model | Brand/content governance |
| C Academic core | MOD-004, MOD-005, MOD-006 | Admissions, registry and academic models | Institutional policies |
| D Learning/assessment | MOD-007, MOD-008, MOD-009 | LMS, assessment, credential specs | Academic governance |
| E Commerce/finance | MOD-010, MOD-011 | Order, payment, refund and reconciliation contracts | Merchant/provider decisions |
| F Community/operations | MOD-012 to MOD-019 | Staff, membership, partners, events, library, support | IAM/commerce contracts |
| G Data/assurance | MOD-020, MOD-022, MOD-023 | Analytics, integrations, security/privacy controls | Data contracts |

Rules: agree ownership; publish contracts first; avoid conflicting migrations/shared-model edits; require PR review and CI; never commit secrets or production data; record blockers; merge small increments; keep main releasable. Suggested branches: `feat/MOD-###-short-description`, `docs/topic`, `fix/issue-description`.
