# SIU API and Integration Contract Baseline

## Contract conventions
- Base namespace: `/api/v1/`.
- JSON by default; document file uploads separately.
- Document endpoints in OpenAPI.
- Use consistent pagination, filtering, validation and error envelopes.
- Require authentication and object-level authorization for private resources.
- Rate-limit authentication, public verification and expensive searches.
- Use idempotency keys for payment initiation and retry-sensitive commands.
- Webhooks must be signature-verified, replay-protected and idempotently processed.
- Never treat browser redirects as payment confirmation.

## Resource groups
| Domain | Resource group | Core operations | Sensitive controls |
|---|---|---|---|
| Identity | `/identity/`, `/users/` | register, login, recovery, profile, sessions | throttling, secure recovery |
| Admissions | `/applications/` | create, upload, submit, review, decide | applicant ownership, document access |
| Registry | `/students/`, `/enrolments/` | resolve student, register, progress | strict record access, immutable history |
| Academics | `/programmes/`, `/courses/` | browse, version, publish, enrol | approval, version preservation |
| Learning | `/learning/` | modules, lessons, progress | enrolled-user authorization |
| Assessment | `/assessments/`, `/examinations/`, `/results/` | attempt, submit, grade, moderate | exam secrecy, attempt limits, grading audit |
| Credentials | `/credentials/` | issue, retrieve, verify, revoke | issuer permission, minimal public disclosure |
| Commerce | `/catalogue/`, `/orders/` | browse, cart, order, fulfil | price snapshot, order ownership |
| Payments | `/payments/`, `/webhooks/` | initiate, status, reconcile, refund | signatures, idempotency, no card storage |
| Membership | `/membership/`, `/subscriptions/` | join, entitlement, renew, cancel | entitlement consistency |
| Enterprise | `/organizations/`, `/seats/` | organization, seat assignment, reporting | tenant isolation |
| Events | `/events/`, `/registrations/` | publish, register, attendance | capacity and eligibility |
| Research | `/research/`, `/publications/` | submit, review, publish, search | rights and embargo |
| Communications | `/notifications/` | list, acknowledge, preferences | consent and privacy |
| Reporting | `/reports/` | query approved aggregates | scoped access and minimization |

Use stable machine-readable error codes, safe messages, field validation details where appropriate and a correlation ID. Never expose stack traces, secrets or sensitive record existence. Create adapters for payments, email, SMS, storage, video and analytics; provider selection remains open until availability, price, merchant requirements, privacy and support are verified.
