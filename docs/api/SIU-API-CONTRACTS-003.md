# SIU API Contracts — Increment 03
**Status:** Proposed, not deployed. Base namespace `/api/v1/`.

## Conventions
JSON UTF-8; UTC ISO-8601 timestamps; UUID identifiers; cursor pagination; request/correlation IDs; server-side object authorization; documented validation. Require `Idempotency-Key` for checkout, payment, refunds, seat allocation and retry-sensitive commands. Use optimistic version/`If-Match` for concurrent edits.

## Success envelope
```json
{"data":{"id":"uuid","type":"resource"},"meta":{"request_id":"req-id","version":1}}
```
## Error envelope
```json
{"error":{"code":"VALIDATION_ERROR","message":"The request could not be processed.","details":[{"field":"email","code":"invalid"}],"request_id":"req-id"}}
```
## HTTP mapping
| Code | Meaning | Client action |
|---|---|---|
| 400 | malformed request/transition | correct request |
| 401 | unauthenticated | authenticate |
| 403 | forbidden | do not retry |
| 404 | missing/concealed object | verify ID and scope |
| 409 | state/idempotency conflict | fetch current state |
| 412 | stale version | refresh and merge |
| 422 | domain validation | correct fields |
| 429 | rate limit | honor Retry-After |
| 500 | unexpected failure | retry only idempotent operation |
| 502/503/504 | dependency unavailable | bounded backoff with jitter |

## Representative endpoint map
| Module | Endpoints |
|---|---|
| MOD-001 | `GET /pages`, `GET /navigation`, `GET /catalogue/search`, `POST /enquiries` |
| MOD-002 | `POST /content`, `PATCH /content/{id}`, `POST /content/{id}/submit`, `POST /content/{id}/publish` |
| MOD-003 | `POST /identity/register`, `/login`, `/logout`, `/recovery`, `POST /role-grants` |
| MOD-004 | `POST /applications`, `POST /applications/{id}/submit`, `POST /applications/{id}/decisions` |
| MOD-005 | `GET /students/{id}`, `POST /enrolments`, `POST /students/{id}/status-transitions` |
| MOD-006 | `POST /programmes`, `POST /programmes/{id}/versions`, `GET /pathways`, `POST /course-offerings` |
| MOD-007 | `GET /learning/courses`, `POST /lessons/{id}/progress`, `GET /learners/{id}/progress` |
| MOD-008 | `POST /assessments`, `POST /assessments/{id}/attempts`, `POST /attempts/{id}/submit`, `POST /submissions/{id}/marks` |
| MOD-009 | `POST /credentials/issue`, `POST /credentials/{id}/revoke`, `GET /verify/{public_id}` |
| MOD-010 | `GET /catalogue`, `POST /cart/items`, `POST /checkout`, `GET /orders/{id}`, `POST /subscriptions` |
| MOD-011 | `POST /payment-intents`, `POST /webhooks/{provider}`, `POST /refunds`, `POST /reconciliations` |
| MOD-012 | `POST /instructor-applications`, `POST /instructor-applications/{id}/reviews`, `POST /instructors/{id}/assignments` |
| MOD-013 | `GET /membership/plans`, `POST /memberships`, `POST /benefits/{id}/redeem`, `PATCH /profiles/{id}/visibility` |
| MOD-014 | `POST /partner-enquiries`, `POST /enterprise/accounts`, `POST /enterprise/seats/assign`, `GET /enterprise/reports` |
| MOD-015 | `GET/POST /events`, `POST /events/{id}/registrations`, `POST /sessions/{id}/attendance` |
| MOD-016 | `GET/POST /library/resources`, `POST /library/resources/{id}/access-check` |
| MOD-017 | `POST /research/projects`, `POST /research/submissions`, `POST /research/{id}/reviews`, `POST /publications/{id}/publish` |
| MOD-018 | `GET/PATCH /notification-preferences`, `POST /notifications`, `GET /delivery-status/{id}` |
| MOD-019 | `POST /support/tickets`, `POST /support/tickets/{id}/messages`, `POST /support/tickets/{id}/resolve` |
| MOD-020 | `GET /analytics/metrics`, `POST /reports`, `POST /reports/{id}/exports`, `GET /dashboards/{id}` |
| MOD-021 | `GET/POST /institutions`, `POST /academic-calendars`, `PATCH /institutional-policies/{id}` |
| MOD-022 | `POST /integrations`, `POST /webhooks/{endpoint}`, `GET /integrations/{id}/runs` |
| MOD-023 | `GET /audit/events`, `POST /security/incidents`, `POST /privacy/requests`, `POST /access-reviews` |
| MOD-024 | `GET /ops/health`, `POST /ops/releases`, `GET /ops/deployments`, `POST /ops/restore-tests` |

## Payment contract
Checkout returns `202 Accepted` with pending order/payment-intent identifiers. Browser redirect is not proof of payment. Webhooks require signature verification over raw bytes, replay-window checks, unique provider event IDs and idempotent processing. Invalid signatures are rejected; valid duplicate events are acknowledged without a second ledger posting. Provider selection remains open pending Uganda merchant eligibility, mobile-money/card support, fees and settlement review.

OpenAPI schemas and contract tests are required before implementation acceptance.
