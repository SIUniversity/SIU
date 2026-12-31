# SIU Architecture and ADR Register — Increment 02

## Proposed starting architecture
Modular monolith with explicit domain boundaries, one deployable application, PostgreSQL as the proposed authoritative relational store, server-rendered responsive UI, versioned APIs where integration is needed, and background jobs introduced only when justified. This follows the PRD's cost-conscious, open-source-first direction.

## Proposed technology baseline (not ratified)
| Concern | Proposed default | State / validation |
|---|---|---|
| Backend | Python + Django | Proposed; validate team skills and deployment |
| UI | Django templates + HTMX + accessible CSS | Proposed; validate interaction complexity |
| Styling | Tailwind CSS | Proposed; define tokens/build pipeline |
| Database | PostgreSQL | Proposed; verify backup and hosting |
| API | Django REST Framework + OpenAPI | Proposed; define version/auth policy |
| Identity | Django auth, secure sessions, optional MFA | Proposed; decide email/recovery policy |
| Background work | Synchronous initially; Celery if justified | Conditional |
| Cache | None mandatory initially; Redis if measured need | Conditional |
| Search | PostgreSQL full-text initially | Proposed; benchmark relevance |
| File storage | Local development; production object storage after review | Conditional |
| Testing | pytest/Django tests + Playwright | Proposed |
| CI | GitHub Actions | Proposed |
| Hosting | Linux host/container + PostgreSQL | OPEN; cost and provider review |
| Payments | Provider adapter; select after Uganda merchant/API verification | OPEN |
| Notifications | Email first; SMS only if justified | OPEN |

## Architecture constraints
- Modular monolith first; avoid premature microservices.
- Each module owns its data and application services.
- Cross-domain interactions use service interfaces or domain events.
- Financial writes and academic progression use database transactions.
- Payment confirmation requires verified server-side notification or reconciliation.
- Store no raw card data.
- Preserve histories for grades, credentials, payments and admin actions.
- Enforce organization/tenant boundaries.
- Separate public credential verification from private student records.

## ADR decision register
| ADR | Decision | State | Evidence / approver |
|---|---|---|---|
| ADR-001 | Modular monolith | PROPOSED | Technical lead review |
| ADR-002 | Django backend | PROPOSED | Skills/deployment review |
| ADR-003 | PostgreSQL | PROPOSED | Hosting/backup review |
| ADR-004 | Templates + HTMX | PROPOSED | UX/accessibility prototype |
| ADR-005 | DRF/OpenAPI | PROPOSED | API consumer and auth review |
| ADR-006 | Hosting topology/provider | OPEN | Current pricing, free-tier limits, data location, SLA, backups |
| ADR-007 | Identity/email/MFA | OPEN | Threat model, deliverability, recovery |
| ADR-008 | Payment providers | OPEN | Uganda merchant eligibility, mobile money/cards, fees, settlement, webhook docs |
| ADR-009 | Object storage | OPEN | Data classification, encryption, cost |
| ADR-010 | Notifications | OPEN | Deliverability, cost, opt-out, data processing |
| ADR-011 | Search expansion | OPEN | Scale, language and relevance benchmarks |
| ADR-012 | Multi-tenancy | OPEN | Corporate isolation and governance |

## Zero-budget constraint
Do not assume a free tier is permanent, production-grade or suitable for protected records. Prefer local development, open-source components, minimal infrastructure and staged provider adoption. Any paid dependency requires documented cost, owner, value case and funding source.

## Institutional decisions not invented
Legal identity, accreditation, award authority, approved programmes, official contacts, academic regulations, pricing, refunds, retention policy, staff authority and branding remain governance inputs.
