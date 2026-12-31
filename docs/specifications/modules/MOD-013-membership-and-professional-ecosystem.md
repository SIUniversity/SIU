# MOD-013 — Membership and professional ecosystem

**Status:** specification workspace; not implemented by this document.

## Purpose
Membership, benefits, affiliates, referrals, directory and community.

## Responsibilities
- Own domain rules and lifecycle for this bounded context.
- Expose documented application services and versioned API contracts.
- Enforce authorization at service and object level.
- Emit domain events for cross-module integration; do not directly mutate another module's data.
- Maintain auditability for sensitive state transitions.

## Required specification before implementation
1. Domain glossary and boundaries.
2. Actors, roles and permissions.
3. User stories and acceptance criteria.
4. State machines and exception paths.
5. Data entities, ownership and retention.
6. API endpoints, schemas, errors and idempotency.
7. Events emitted and consumed.
8. Security and privacy controls.
9. Unit, integration, contract and E2E tests.
10. Observability, support runbook and rollback plan.

## Design constraints
- Modular monolith initially; no microservice extraction without an ADR.
- No cross-module direct database writes.
- No hard-coded institutional claims, fees, accreditation or legal status.
- No client-side trust for payment or credential state.
- Preserve historical academic and financial records.
