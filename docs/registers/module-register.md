# SIU Module Register
All entries are planning/specification work; no implementation is implied.

| ID | Module | Initial status | Dependencies |
|---|---|---|---|
| MOD-001 | Public website | SPECIFIED | CMS |
| MOD-002 | CMS and publishing | SPECIFIED | IAM, media storage |
| MOD-003 | Identity and access | SPECIFIED | Platform |
| MOD-004 | Admissions | SPECIFIED | IAM, notifications, registry |
| MOD-005 | Student registry | SPECIFIED | IAM, admissions |
| MOD-006 | Academic management | SPECIFIED | Registry, IAM |
| MOD-007 | LMS | SPECIFIED | Academic, IAM, storage |
| MOD-008 | Assessment and examinations | SPECIFIED | LMS, academic |
| MOD-009 | Credentials and verification | SPECIFIED | Assessment, registry |
| MOD-010 | Commerce | SPECIFIED | IAM, finance, payment adapter |
| MOD-011 | Finance | SPECIFIED | Commerce, admissions |
| MOD-012 | Staff and instructors | SPECIFIED | IAM, academic |
| MOD-013 | Membership and community | SPECIFIED | IAM, commerce |
| MOD-014 | Partnerships and affiliates | SPECIFIED | IAM, finance |
| MOD-015 | Events and live training | SPECIFIED | IAM, commerce, notifications |
| MOD-016 | Library and resources | SPECIFIED | IAM, storage, CMS |
| MOD-017 | Research and repository | SPECIFIED | IAM, library |
| MOD-018 | Notifications and messaging | SPECIFIED | Provider adapters |
| MOD-019 | Helpdesk and support | SPECIFIED | IAM, notifications |
| MOD-020 | Analytics and reporting | SPECIFIED | Governed data sources |
| MOD-021 | Administration and configuration | SPECIFIED | IAM, audit |
| MOD-022 | Integration platform | SPECIFIED | IAM, platform |
| MOD-023 | Security and compliance operations | SPECIFIED | All modules |
| MOD-024 | Platform engineering and DevOps | SPECIFIED | Repository, hosting |

Allowed statuses: NOT STARTED, DISCOVERY, SPECIFIED, IN DEVELOPMENT, IN REVIEW, TESTING, BLOCKED, COMPLETE. Completion requires requirements, UI, backend, persistence, authorization, error handling, tests, documentation, integration and deployment evidence.
