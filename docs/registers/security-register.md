# SIU Security and Privacy Register
| ID | Risk area | Required control | Evidence | Status |
|---|---|---|---|---|
| SEC-001 | Account takeover | Secure authentication, rate limits, recovery safeguards | Auth tests | OPEN |
| SEC-002 | Privilege escalation | Server-side authorization, least privilege | Permission tests | OPEN |
| SEC-003 | Data exposure | Classification, minimization, access control | Data-flow review | OPEN |
| SEC-004 | Injection | Safe validation, query and rendering | SAST/input tests | OPEN |
| SEC-005 | Session/CSRF abuse | Secure session and request protections | Security tests | OPEN |
| SEC-006 | File upload abuse | Type/size checks, scanning, isolated storage | Upload tests | OPEN |
| SEC-007 | Payment manipulation | Provider verification, idempotency, reconciliation | Sandbox evidence | OPEN |
| SEC-008 | Credential fraud | Authorized issue, audit, revocation | Lifecycle tests | OPEN |
| SEC-009 | Secrets exposure | Secret manager; no secrets in Git | Secret scan | OPEN |
| SEC-010 | Backup failure/compromise | Protected backups and restore drills | Restore report | OPEN |
| SEC-011 | Sensitive logs | Redaction and access controls | Log review | OPEN |
| SEC-012 | Supply-chain risk | Dependency review and provenance | CI reports | OPEN |

Controls are not implemented merely because listed. Record severity, owner, due date, mitigation and residual risk.
