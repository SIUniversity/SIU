# SIU Cross-Module Event Catalogue
**Status:** Proposed asynchronous contract.

## Event envelope
```json
{"event_id":"uuid","event_type":"admissions.application_submitted","event_version":1,"occurred_at":"2026-12-31T00:00:00Z","producer":"MOD-004","aggregate_type":"Application","aggregate_id":"uuid","correlation_id":"uuid","data_classification":"confidential","payload":{}}
```
Events are immutable facts, not remote procedure calls. Consumers must be idempotent. Use transactional outbox/inbox when asynchronous messaging is introduced. Never place secrets or unnecessary personal data in payloads.

## Event catalogue
| Event | Producer | Consumers/purpose |
|---|---|---|
| identity.user_registered | MOD-003 | MOD-018 verification; MOD-020 funnel |
| identity.role_granted/revoked | MOD-003 | module authorization cache; MOD-023 audit |
| cms.content_published | MOD-002 | MOD-001 rendering; MOD-018 announcement |
| admissions.application_submitted | MOD-004 | MOD-018 receipt; MOD-020 metrics |
| admissions.decision_recorded | MOD-004 | MOD-005 matriculation command; MOD-018 notice |
| registry.student_matriculated | MOD-005 | MOD-006, MOD-007, MOD-011 |
| academic.programme_published | MOD-006 | MOD-001 and MOD-010 catalogue |
| learning.course_completed | MOD-007 | MOD-008, MOD-009 eligibility |
| assessment.result_approved | MOD-008 | MOD-005, MOD-009, MOD-018 |
| credential.issued/revoked | MOD-009 | MOD-018, MOD-020 |
| commerce.order_created | MOD-010 | MOD-011 payment; MOD-018 receipt |
| finance.payment_succeeded/failed | MOD-011 | MOD-010, MOD-013, MOD-015, MOD-018 |
| finance.refund_completed | MOD-011 | MOD-010 and MOD-018 |
| instructor.approved | MOD-012 | MOD-003 role; MOD-007 access |
| membership.activated/expired | MOD-013 | MOD-016, MOD-018, MOD-020 |
| enterprise.seat_assigned/revoked | MOD-014 | MOD-003, MOD-007, MOD-020 |
| event.registration_confirmed | MOD-015 | MOD-018 reminders; MOD-011 |
| library.resource_published | MOD-016 | MOD-001, MOD-007, MOD-020 |
| research.publication_published | MOD-017 | MOD-001, MOD-016, MOD-018 |
| support.ticket_escalated | MOD-019 | MOD-018, MOD-020 |
| security.incident_opened/closed | MOD-023 | authorized governance and MOD-024 |
| platform.release_deployed/rolled_back | MOD-024 | MOD-020, MOD-023 |

## Delivery guarantees
Assume at-least-once delivery; deduplicate by event ID and consumer inbox; preserve per-aggregate order where required; bounded retries with dead-letter handling; audited replay; additive schema evolution with explicit versioning. Monitor publish/consumer lag, retry and dead-letter rates.
