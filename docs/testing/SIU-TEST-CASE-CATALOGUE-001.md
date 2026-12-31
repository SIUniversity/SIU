# SIU Test Case Catalogue — Increment 03
**Status:** Designed; not executed.

| Test | Module | Scenario | Expected |
|---|---|---|---|
| WEB-001 | MOD-001 | Responsive published page | semantic accessible layout |
| WEB-002 | MOD-001 | Anonymous unpublished page request | not disclosed |
| CMS-001 | MOD-002 | Edit content | attributable revision |
| CMS-002 | MOD-002 | Author publishes without permission | denied and audited |
| IAM-001 | MOD-003 | Register and verify | account activates |
| IAM-002 | MOD-003 | Reuse expired recovery token | rejected |
| IAM-003 | MOD-003 | Substitute another user's ID | denied |
| ADM-001 | MOD-004 | Submit complete application | timestamp and receipt |
| ADM-002 | MOD-004 | Decision without reason | validation failure |
| ADM-003 | MOD-004 | Replay matriculation | one student only |
| REG-001 | MOD-005 | Duplicate student number | unique constraint rejects |
| REG-002 | MOD-005 | Unauthorized status change | denied and audited |
| ACA-001 | MOD-006 | Change programme after cohort enrolment | historic version preserved |
| ACA-002 | MOD-006 | Missing prerequisite | enrolment blocked |
| LMS-001 | MOD-007 | Access without entitlement | denied |
| LMS-002 | MOD-007 | Replay progress update | idempotent |
| LMS-003 | MOD-007 | Meet completion criteria | completion event emitted |
| ASM-001 | MOD-008 | Submit after deadline | rejected server-side |
| ASM-002 | MOD-008 | Change published mark | versioned audit |
| ASM-003 | MOD-008 | Read another learner attempt | denied |
| CRD-001 | MOD-009 | Issue without evidence | blocked |
| CRD-002 | MOD-009 | Public verification | minimal valid status |
| CRD-003 | MOD-009 | Revoke credential | history retained |
| COM-001 | MOD-010 | Retry checkout same key | one order |
| COM-002 | MOD-010 | Price changes after order | snapshot unchanged |
| COM-003 | MOD-010 | Payment fails | no paid entitlement |
| FIN-001 | MOD-011 | Invalid webhook signature | no ledger posting |
| FIN-002 | MOD-011 | Duplicate provider event | one posting |
| FIN-003 | MOD-011 | Reconciliation mismatch | exception recorded |
| INS-001 | MOD-012 | Applicant self-approves | denied |
| INS-002 | MOD-012 | Unapproved instructor authors course | denied |
| MEM-001 | MOD-013 | Concurrent last-benefit redemption | limit respected |
| MEM-002 | MOD-013 | Public profile disabled | private fields absent |
| ENT-001 | MOD-014 | Cross-tenant report request | denied |
| ENT-002 | MOD-014 | Allocate above licence | rejected |
| EVT-001 | MOD-015 | Concurrent capacity registrations | capacity not exceeded |
| EVT-002 | MOD-015 | Timezone display | correct conversion |
| EVT-003 | MOD-015 | Unauthorized recording | denied |
| LIB-001 | MOD-016 | Download after licence expiry | denied |
| LIB-002 | MOD-016 | Invalid upload type | rejected/quarantined |
| RES-001 | MOD-017 | Unassigned reviewer opens submission | denied |
| RES-002 | MOD-017 | Publish without editorial approval | blocked |
| NTF-001 | MOD-018 | Marketing opt-out | marketing suppressed |
| NTF-002 | MOD-018 | Duplicate delivery retry | deduplicated |
| SUP-001 | MOD-019 | Read another user's ticket | denied |
| SUP-002 | MOD-019 | Malicious attachment | quarantined |
| ANA-001 | MOD-020 | Out-of-scope dataset | denied |
| ANA-002 | MOD-020 | Report lacks lineage | cannot publish |
| ADM-OPS-001 | MOD-021 | Single-actor dual-control change | blocked |
| INT-001 | MOD-022 | Invalid webhook signature | rejected |
| INT-002 | MOD-022 | Replay outside window | rejected |
| INT-003 | MOD-022 | Dead-letter replay | safe idempotent result |
| SEC-001 | MOD-023 | Alter audit record | denied/tamper alert |
| SEC-002 | MOD-023 | Unverified privacy requester | held for verification |
| SEC-003 | MOD-023 | Expired privileged grant | denied |
| OPS-001 | MOD-024 | CI security/test gate fails | deployment blocked |
| OPS-002 | MOD-024 | Restore backup in isolation | recovery validated |
| OPS-003 | MOD-024 | Deployment health gate fails | rollback/recovery invoked |

## Test layers
Unit domain rules; integration transactions/constraints/events/providers; API contract and authorization; E2E primary learner/admissions/purchase/certification/event/instructor/enterprise/membership journeys; security and tenant isolation; WCAG 2.2 AA accessibility target; load, concurrency and restore testing.
