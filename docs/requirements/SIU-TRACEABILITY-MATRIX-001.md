# SIU Requirement Traceability Matrix — Increment 02

**Trace chain:** evidence/source → requirement → module → journey → API/resource → acceptance → test → release evidence.

| Requirement | Module | Journey | API/resource group | Test ID |
|---|---|---|---|---|
| SIU-001 | MOD-001 | Visitor discovery | public-website | WEB-001 |
| SIU-002 | MOD-002 | Editor publishing | cms | CMS-001 |
| SIU-003 | MOD-003 | All journeys | identity-and-access | AUTH-001 |
| SIU-004 | MOD-003 | All authenticated journeys | profiles-and-permissions | AUTH-002 |
| SIU-005 | MOD-001/MOD-006 | Discovery to detail | master-catalogue | CAT-001 |
| SIU-006 | MOD-007 | Enrolment to learning | lms | LMS-001 |
| SIU-007 | MOD-005 | Admission to progression | student-information-system | SIS-001 |
| SIU-008 | MOD-004 | Applicant to enrolled student | admissions | ADM-001 |
| SIU-009 | MOD-008 | Learning to result | assessments | ASM-001 |
| SIU-010 | MOD-009 | Candidate to certification | certifications | CER-001 |
| SIU-011 | MOD-009 | Completion to verification | credentials | CRE-001 |
| SIU-012 | MOD-006/MOD-007 | Pathway progression | pathways | PATH-001 |
| SIU-013 | MOD-010 | Browse to fulfilment | marketplace | COM-001 |
| SIU-014 | MOD-013 | Join to entitlement | membership | MEM-001 |
| SIU-015 | MOD-012 | Instructor operations | instructor-management | INS-001 |
| SIU-016 | MOD-014/MOD-020 | Corporate training | enterprise-learning | ENT-001 |
| SIU-017 | MOD-017 | Research publication | research-repository | RES-001 |
| SIU-018 | MOD-015 | Event participation | events-and-community | EVT-001 |
| SIU-019 | MOD-011/MOD-020 | Payment to reconciliation | finance-and-analytics | FIN-001 |
| SIU-020 | MOD-023 | Cross-platform governance | security-and-governance | SEC-001 |
| SIU-021 | MOD-013 | Affiliate lifecycle | affiliate-management | AFF-001 |
| SIU-022 | MOD-013 | Referral reward | referral-management | REF-001 |
| SIU-023 | MOD-012 | Instructor candidate lifecycle | instructor-recruitment | REC-001 |
| SIU-024 | MOD-012/MOD-007 | Instructor delivery | instructor-business-management | INS-002 |
| SIU-025 | MOD-014 | Partner lifecycle | institutional-partnerships | PAR-001 |
| SIU-026 | MOD-006/MOD-019 | Career development | career-accelerator | CAR-001 |
| SIU-027 | MOD-007/MOD-001 | Free enrolment | free-learning-centre | FREE-001 |
| SIU-028 | MOD-007 | Study and practice | interactive-study-tools | STUDY-001 |
| SIU-029 | MOD-013/MOD-019 | Community participation | professional-community | COMMU-001 |
| SIU-030 | MOD-014/MOD-011 | Sponsor to reimbursement | employer-learning-sponsorship | SPON-001 |
| SIU-031 | MOD-013 | Directory opt-in and search | professional-directory | DIR-001 |
| SIU-032 | MOD-013/MOD-002 | Submit to publication | member-publishing | PUB-001 |
| SIU-033 | MOD-015 | Live session lifecycle | live-training-operations | LIVE-001 |
| SIU-034 | MOD-013 | Benefit redemption | membership-benefits | BEN-001 |
| SIU-035 | MOD-017 | Repository access | research-repository | RPO-001 |
| SIU-036 | MOD-014/MOD-010 | License lifecycle | enterprise-licensing | LIC-001 |
| SIU-037 | MOD-020 | Corporate reporting | corporate-learning-analytics | AN-001 |
| SIU-038 | MOD-010/MOD-013 | Subscription lifecycle | product-subscription-management | SUB-001 |

## Status rules
Use PROPOSED, SPECIFIED, IN_PROGRESS, IMPLEMENTED, TESTED, ACCEPTED, DEFERRED or BLOCKED. A transition requires linked issue/PR, test output or signed decision. Never infer TESTED from code presence or ACCEPTED from a successful build.

This is a first-pass allocation. Some requirements span modules. Every competitor source item must retain its own evidence ID and map to one or more SIU requirements or an approved out-of-scope rationale.
