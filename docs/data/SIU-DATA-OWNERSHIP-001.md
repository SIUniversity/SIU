# SIU Data Ownership and Stewardship Register
**Status:** Proposed; named institutional owners must be appointed.

| Domain | System of record | Steward | Key control |
|---|---|---|---|
| Identity | MOD-003 | IAM/security owner | unique identity, recovery and access audit |
| Institution | MOD-021 | Registrar/institutional secretary | approval and effective dates |
| Admissions | MOD-004 | Admissions lead | evidence privacy and decision rationale |
| Student | MOD-005 | Registrar | accuracy and history |
| Academic | MOD-006 | Academic governance | approved versions |
| Learning | MOD-007 | Learning operations | entitlement and progress integrity |
| Assessment | MOD-008 | Examination office | confidentiality and grade history |
| Credentials | MOD-009 | Credential authority | issuer authority and revocation |
| Commerce | MOD-010 | Commerce lead | price snapshot and idempotency |
| Finance | MOD-011 | Finance lead | reconciliation and segregation |
| Instructor | MOD-012 | Academic/HR | vetting and agreement |
| Membership | MOD-013 | Membership lead | consent and benefit limits |
| Enterprise | MOD-014 | Partnerships lead | tenant isolation and contract access |
| Events | MOD-015 | Events lead | capacity and attendance |
| Library | MOD-016 | Librarian | licence enforcement |
| Research | MOD-017 | Research office | review confidentiality and rights |
| Communications | MOD-018 | Communications lead | consent and suppression |
| Support | MOD-019 | Service desk lead | ticket isolation and redaction |
| Analytics | MOD-020 | Data lead | lineage, scope and freshness |
| Security/privacy | MOD-023 | Security/privacy officers | tamper evidence and least privilege |
| Platform | MOD-024 | Platform/SRE lead | secrets, restore and release evidence |

Domain owners approve schema changes. Cross-domain writes are commands to the owning module, never direct table updates. Exports require purpose, scope, approval, audit and expiry. Resolve conflicting records with the authoritative owner. Legal basis, retention and cross-border transfer require qualified Ugandan privacy/legal review.
