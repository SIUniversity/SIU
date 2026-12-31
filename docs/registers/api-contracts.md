# API and Integration Contract Register
No endpoint or schema is approved yet.

| ID | Producer → consumer | Capability | Status | Safeguards |
|---|---|---|---|---|
| API-001 | Website → CMS | Published content | TO DESIGN | Public fields, cache/version |
| API-002 | Client → IAM | Authentication/session/profile | TO DESIGN | Secure session, rate limits, audit |
| API-003 | Admissions → Registry | Applicant-to-student transition | TO DESIGN | Authorization, idempotency |
| API-004 | Academic → LMS | Offering/enrolment sync | TO DESIGN | Stable IDs, reconciliation |
| API-005 | LMS → Assessment | Assessments/submissions | TO DESIGN | Ownership and access control |
| API-006 | Assessment → Credentials | Eligibility/result confirmation | TO DESIGN | Approval, idempotency, audit |
| API-007 | Commerce → Finance | Payment/refund events | TO DESIGN | Signed events, ledger reconciliation |
| API-008 | Modules → Notifications | Transactional messages | TO DESIGN | Consent, retry, delivery status |
| API-009 | Modules → Analytics | Governed reporting events | TO DESIGN | Minimization, retention |
| API-010 | Provider → Integration layer | Webhooks | TO DESIGN | Signature and replay protection |

Every contract must define version, schema, auth, authorization, errors, pagination, idempotency, rate limits, audit, classification, timeout/retry and tests. Never place secrets or real personal data in examples.
