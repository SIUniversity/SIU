# SIU Deployment and Operations Specification
**Status:** Proposed; hosting and providers unselected.

## Environments
Local uses synthetic data; CI is isolated; staging is production-like with anonymized/synthetic data and provider sandboxes; production is hardened, monitored and access-controlled.

## Proposed deployment
Modular monolith, application process, PostgreSQL, controlled file storage, TLS reverse proxy and background worker only when justified. Avoid mandatory distributed infrastructure before measured need.

## Release pipeline
1. Reviewed pull request.
2. Formatting, lint and static checks.
3. Unit/integration tests.
4. Dependency and secret scanning.
5. Immutable build artifact.
6. Migration compatibility review.
7. Staging deploy and smoke/E2E tests.
8. Production approval.
9. Deploy and health checks.
10. Verify metrics and critical journeys.
11. Rollback or forward-fix using runbook.

## Secrets and access
Commit `.env.example` only, never real secrets. Use managed secret storage, environment separation, rotation, scoped access and production access review. Redact secrets and personal data from logs.

## Database and backup
Use versioned migrations and expand/migrate/contract where possible. Define RPO/RTO with owners. Encrypt and restrict backups; retain independent copy where risk warrants. Monitor backup completion. A backup is not valid until restoration is tested in isolation.

## Observability and incident response
Structured logs, request IDs, metrics for availability/latency/errors/saturation/queue lag/payment/auth/storage/backup health, and traces where practical. Runbooks cover breach, payment mismatch, identity compromise, corruption, outage, failed deployment, backup failure and provider outage.

## Operational acceptance
Approved environment owners; passing CI; health/alert routes; restore drill; rollback rehearsal; secrets review; security findings triaged; support runbooks; ratified SLO/RPO/RTO and maintenance windows.

## Regulatory caveat
Confirm applicable Ugandan legal and regulatory obligations with qualified counsel and relevant authorities. Do not describe credentials as accredited or degree-awarding without verified legal authority.
