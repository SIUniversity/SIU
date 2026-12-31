# SIU Requirements Register — Increment 02

**Status:** decomposition baseline; owner validation and institutional approval remain required. Original identifiers are preserved. Mappings are proposed, not implementation evidence.

| ID | Domain | Baseline scope | Module mapping | Journey | Test ID |
|---|---|---|---|---|---|
| SIU-001 | Public website | Responsive institutional website, navigation, landing pages, SEO and accessibility | MOD-001 | Visitor discovery | WEB-001 |
| SIU-002 | CMS | Governed page, campaign, blog and resource publishing with revision workflows | MOD-002 | Editor publishing | CMS-001 |
| SIU-003 | Identity and access | Registration, sign-in, recovery, MFA options, sessions and secure identity lifecycle | MOD-003 | All journeys | AUTH-001 |
| SIU-004 | Profiles and permissions | Role-based learner, instructor, partner, enterprise and administrator profiles | MOD-003 | All authenticated journeys | AUTH-002 |
| SIU-005 | Master catalogue | Searchable catalogue for programmes, courses, credentials, pathways, events and resources | MOD-001/MOD-006 | Discovery to detail | CAT-001 |
| SIU-006 | LMS | Lessons, media, progress, completion, learning plans and resume learning | MOD-007 | Enrolment to learning | LMS-001 |
| SIU-007 | Student information system | Academic records, cohorts, terms, progression and student administration where required | MOD-005 | Admission to progression | SIS-001 |
| SIU-008 | Admissions | Applications, eligibility, document handling, decisions and onboarding | MOD-004 | Applicant to enrolled student | ADM-001 |
| SIU-009 | Assessments | Quizzes, assignments, exams, grading, retakes and assessment integrity | MOD-008 | Learning to result | ASM-001 |
| SIU-010 | Certifications | Certification products, exam rules, eligibility, results and issuance workflows | MOD-009 | Candidate to certification | CER-001 |
| SIU-011 | Credentials | Verifiable credentials, unique identifiers, revocation and public validation | MOD-009 | Completion to verification | CRE-001 |
| SIU-012 | Pathways | Skill and career pathways with ordered units, prerequisites and completion rules | MOD-006/MOD-007 | Pathway progression | PATH-001 |
| SIU-013 | Marketplace | Product discovery, bundles, cart, checkout, order history and fulfilment | MOD-010 | Browse to fulfilment | COM-001 |
| SIU-014 | Membership | Membership tiers, entitlements, benefits and access control | MOD-013 | Join to entitlement | MEM-001 |
| SIU-015 | Instructor management | Recruitment, vetting, onboarding, content management and instructor operations | MOD-012 | Instructor operations | INS-001 |
| SIU-016 | Enterprise learning | Organizations, teams, seat allocation, training plans and reporting | MOD-014/MOD-020 | Corporate training | ENT-001 |
| SIU-017 | Research repository | Research, publications, reports, working papers and discoverability | MOD-017 | Research publication | RES-001 |
| SIU-018 | Events and community | Webinars, masterclasses, live sessions, registrations and community activities | MOD-015 | Event participation | EVT-001 |
| SIU-019 | Finance and analytics | Orders, billing, reconciliation, refunds, revenue and operational dashboards | MOD-011/MOD-020 | Payment to reconciliation | FIN-001 |
| SIU-020 | Security and governance | Privacy, security, audit, policy, records and compliance controls | MOD-023 | Cross-platform governance | SEC-001 |
| SIU-021 | Affiliate management | Applications, approval, tracking, attribution, commissions, payouts and disputes | MOD-013 | Affiliate lifecycle | AFF-001 |
| SIU-022 | Referral management | Referral codes, qualifying actions, reward rules, attribution and abuse prevention | MOD-013 | Referral reward | REF-001 |
| SIU-023 | Instructor recruitment | Application, expertise review, interview/demo, decision and onboarding | MOD-012 | Instructor candidate lifecycle | REC-001 |
| SIU-024 | Instructor business management | Course publishing, learner support, revenue share and instructor dashboards | MOD-012/MOD-007 | Instructor delivery | INS-002 |
| SIU-025 | Institutional partnerships | University, industry, government and training partnerships, proposals and lifecycle | MOD-014 | Partner lifecycle | PAR-001 |
| SIU-026 | Career accelerator | Career plans, coaching, CV, portfolio, interview preparation and job readiness | MOD-006/MOD-019 | Career development | CAR-001 |
| SIU-027 | Free learning centre | Free courses, previews, resources and conversion pathways | MOD-007/MOD-001 | Free enrolment | FREE-001 |
| SIU-028 | Interactive study tools | Flashcards, practice questions, revision and learning aids | MOD-007 | Study and practice | STUDY-001 |
| SIU-029 | Professional community | Professional networking, discussion, knowledge exchange and community engagement | MOD-013/MOD-019 | Community participation | COMMU-001 |
| SIU-030 | Employer learning sponsorship | Employer-sponsored learning, reimbursement documentation and learner claims | MOD-014/MOD-011 | Sponsor to reimbursement | SPON-001 |
| SIU-031 | Professional directory | Consent-based verified member, alumni, instructor and expert profiles | MOD-013 | Directory opt-in and search | DIR-001 |
| SIU-032 | Member publishing | Submission, review, editorial approval and publication by eligible members | MOD-013/MOD-002 | Submit to publication | PUB-001 |
| SIU-033 | Live training operations | Schedules, instructors, registration, attendance, reminders and recordings | MOD-015 | Live session lifecycle | LIVE-001 |
| SIU-034 | Membership benefits | Benefit catalogue, eligibility, redemption, limits and expiry | MOD-013 | Benefit redemption | BEN-001 |
| SIU-035 | Research repository | Research metadata, search, access rights, downloads and publication workflows | MOD-017 | Repository access | RPO-001 |
| SIU-036 | Enterprise licensing | Seat licensing, proposals, agreements, provisioning and renewals | MOD-014/MOD-010 | License lifecycle | LIC-001 |
| SIU-037 | Corporate learning analytics | Team progress, completion, skill gaps and authorized compliance reporting | MOD-020 | Corporate reporting | AN-001 |
| SIU-038 | Product subscription management | Plans, billing cycles, entitlements, renewal, cancellation and payment failures | MOD-010/MOD-013 | Subscription lifecycle | SUB-001 |

## Mandatory requirement detail
Every requirement must be further decomposed into accountable owner, rationale, priority, roles, preconditions, user stories, functional rules, data classification, retention, dependencies, exception paths, acceptance criteria, automated tests, monitoring, release target, rollback and evidence.

## Preservation notes
- SIU-017 and SIU-035 remain separate because both appear in the original baseline; clarify boundaries rather than silently deleting one.
- SIU-015 (instructor operations) and SIU-023 (instructor recruitment) remain distinct.
- SIU-013 (commerce) and SIU-038 (recurring subscriptions) remain distinct.
- No requirement is marked implemented, tested or accepted by this document.
