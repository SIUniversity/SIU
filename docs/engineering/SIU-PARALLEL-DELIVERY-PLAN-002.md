# SIU Parallel Engineering Delivery Programme — Increment 02

## Workstreams
| Stream | Scope | Depends on | Exit gate |
|---|---|---|---|
| TEC-01 | Architecture, platform foundation, CI, environments | ADR-001..006 | reproducible build, CI green |
| TEC-02 | Identity, profiles, permissions, audit | TEC-01, ADR-007 | authentication and object authorization tests pass |
| TEC-03 | Public website, CMS, catalogue | TEC-01, TEC-02 | page/publishing vertical slice accepted |
| TEC-04 | Admissions, registry, academic structure | TEC-02, TEC-03 | applicant-to-student E2E passes |
| TEC-05 | LMS, assessment, credentials | TEC-02, TEC-04 | learning-to-credential E2E passes |
| TEC-06 | Commerce, finance, membership, payments | TEC-02, ADR-008 | sandbox and reconciliation tests pass |
| TEC-07 | Enterprise, partnerships, events, research, analytics | TEC-02..06 | tenant-safe workflows accepted |

## Sequence and integration gates
1. Inventory repository and reproduce environment.
2. Approve architecture ADRs and threat model.
3. Build identity + public catalogue vertical slice.
4. Add admissions and student registry.
5. Add LMS and assessment.
6. Add credentials and public verification.
7. Add commerce with sandbox/mock adapter before live payments.
8. Add finance reconciliation and refunds.
9. Add enterprise and remaining ecosystem capabilities.
10. Run production readiness, recovery and security gates.

Parallel work begins only after interfaces, data ownership and dependencies are agreed. Integrate continuously; do not let branches invent incompatible schemas or authorization rules.

## Definition of ready
Requirement/owner identified; testable acceptance criteria; dependencies/API agreed; data classification and permissions defined; failure states and test data identified.

## Definition of done
Reviewed and merged; migrations/rollback documented; unit/integration/contract/E2E tests pass; security/accessibility checks pass; observability and support notes exist; traceability updated; deployment verified.

## Release gates
G0 architecture/risk approved; G1 CI/environment reproducible; G2 identity secure; G3 core learner journey passes; G4 financial and academic integrity verified; G5 accessibility/performance/restore/runbooks accepted; G6 institutional and regulatory sign-off recorded.

No delivery dates are invented; estimates require team capacity, funding and decision availability.
