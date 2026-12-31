# SIU Exhaustive Reconnaissance & Documentation Pack


---



<!-- Source file: README.md -->


# Software Innovations University (SIU)
## Exhaustive Competitive Reconnaissance & Platform Documentation

**Status:** Working baseline — not an exhaustive completed audit  
**Baseline date:** 2026-12-31  
**Source targets:** https://www.blockchain-council.org/ and https://101blockchains.com/

This documentation preserves the reconnaissance checklist, known findings, open verification work, proposed SIU platform architecture, traceability approach, and implementation backlog.

> **Accuracy notice:** The current audit is not complete. The tracker has 0 of 14 categories fully completed. Nine are partially investigated and five have not yet been substantively verified. Do not describe the competitor scan as exhaustive or claim zero omissions until the exit criteria in this documentation are met.

## Document map

- `docs/reconnaissance/AUDIT-STATUS.md` — 14-category tracker, evidence and gaps.
- `docs/reconnaissance/AUDIT-PROTOCOL.md` — no-omission audit method and evidence schema.
- `docs/reconnaissance/SOURCE-INVENTORY.md` — discovered sources and known catalogue entries.
- `docs/reconnaissance/USER-JOURNEYS.md` — journeys requiring inspection.
- `docs/architecture/SIU-PLATFORM-ARCHITECTURE.md` — proposed integrated SIU platform.
- `docs/requirements/REQUIREMENTS-BACKLOG.md` — SIU-001 through SIU-038 baseline requirements.
- `docs/requirements/ACCEPTANCE-AND-TESTING.md` — traceability, acceptance criteria and test strategy.

## Repository placement

These files are prepared to be copied into the SIU repository. Suggested location:

```text
docs/
  reconnaissance/
  architecture/
  requirements/
```

## Governance

1. Preserve source product identity even when SIU consolidates similar capabilities.
2. Separate verified facts, observed behaviour, competitor marketing claims, hypotheses and SIU proposals.
3. Record the exact URL, inspection timestamp, evidence and status for every page or product.
4. Never bypass authentication, payment controls, access restrictions or other security controls.
5. Do not claim accreditation, degree-awarding authority or regulated status without documentary verification from the relevant authority.
6. Keep this baseline versioned. Every subsequent audit update must include a date and evidence references.


---



<!-- Source file: docs/reconnaissance/AUDIT-STATUS.md -->


# Exhaustive Reconnaissance — Audit Progress Tracker

**Baseline date:** 2026-12-31  
**Overall status:** 0/14 fully completed  
**Partially investigated:** 9  
**Not yet substantively verified:** 5

## Status definitions

- `NOT STARTED`: no meaningful inspection evidence recorded.
- `IN PROGRESS`: some relevant evidence exists, but scope or exit criteria remain incomplete.
- `BLOCKED`: inspection requires access, information or permissions not presently available.
- `COMPLETE`: all defined exit criteria are met and evidence is recorded.
- A homepage or navigation inspection alone never completes a category.

## Tracker

| # | Category | Status | Existing evidence | Outstanding work |
|---:|---|---|---|---|
| 1 | Public website and navigation | IN PROGRESS | Both homepages and substantial navigation inspected. | Every menu, footer, dropdown, CTA, linked landing page, responsive state and relevant locale. |
| 2 | Individual courses | IN PROGRESS | Course names and selected catalogue information collected. | Every course detail page, curriculum, prerequisites, pricing, access rules, enrolment and course-level interactions. |
| 3 | Certifications | IN PROGRESS | 101 Blockchains lists 21 certifications; Blockchain Council certification categories and examples observed. | Every credential, exam-only product, bundle, syllabus, exam rules, pricing, issuance and public verification page. |
| 4 | Masterclasses and live training | IN PROGRESS | Categories and selected examples identified. | Every individual product, schedule, instructor, registration, live delivery, recording and post-event access. |
| 5 | Skill pathways | IN PROGRESS | Pathway names identified. | Every pathway page, ordered learning unit, prerequisite, completion rule and credential outcome. |
| 6 | Career pathways and accelerator | IN PROGRESS | Several career-path names and accelerator features identified. | Every occupation/path, career resource, coaching offer, assessment, job feature and learner journey. |
| 7 | Partnerships and commercial programmes | IN PROGRESS | Partnership, affiliate, referral, instructor and enterprise pages located. | Application forms, eligibility, terms, attribution, commission, payout, onboarding, partner dashboards and lifecycle. |
| 8 | Membership and subscriptions | IN PROGRESS | Membership benefits and subscription navigation identified. | Every tier, price, discount, entitlement, renewal, cancellation, upgrade/downgrade and access-control rule. |
| 9 | Resources and publishing | IN PROGRESS | Resource categories and blog topics identified. | Every article/archive page, ebook, presentation, podcast, webinar, flashcard and free resource; download and access rules. |
| 10 | Authenticated experiences | NOT STARTED | No comprehensive authenticated dashboard inspection. | Authorized learner, instructor, member and corporate dashboard inspection; record access limitations. |
| 11 | Transaction and user journeys | NOT STARTED | No complete end-to-end transaction journey verified. | Registration, checkout, payment, receipts, refunds, exam purchase, exam attempt, credential issue and verification. |
| 12 | Pagination and archives | IN PROGRESS | Some catalogue pagination observed; older crawl indicates changing pagination. | Enumerate every page of every catalogue, blog archive, category archive, search result and resource listing. |
| 13 | Technical discovery | IN PROGRESS | Public-facing platform behaviour and selected integration claims observed. | Public APIs, browser-observable requests, integrations, accessibility, performance, security headers and architecture evidence. |
| 14 | SIU traceability | IN PROGRESS | Initial SIU backlog and feature mapping proposed. | Map every source item to SIU requirement, page/module, implementation status, acceptance criteria and test evidence. |

## Completion rule

A category is `COMPLETE` only when:
1. Its scope has been enumerated.
2. Every in-scope item has a stable inventory record and exact URL or documented access limitation.
3. Relevant page content and functionality have been inspected.
4. Relevant user journeys have been followed as far as authorized and possible.
5. Pagination and archive coverage is demonstrated.
6. Findings have been classified as fact, observed behaviour, marketing claim, hypothesis or SIU proposal.
7. SIU traceability and tests are recorded.
8. An independent reviewer can reproduce the evidence.

## Current assessment

The reconnaissance has established a useful foundation, but it is not exhaustive. Do not mark any category complete based on the current baseline alone.


---



<!-- Source file: docs/reconnaissance/AUDIT-PROTOCOL.md -->


# No-Omission Reconnaissance Protocol

## 1. Objective

Build a reproducible, URL-by-URL and feature-by-feature inventory of the public and authorized experiences of:
- https://www.blockchain-council.org/
- https://101blockchains.com/

Translate every discovered capability into traceable SIU requirements without losing individual source-product identities.

## 2. Coverage procedure

For each domain:

1. Capture homepage, global header, all navigation menus, dropdowns, mega-menus, footer and mobile navigation.
2. Follow every internal link, CTA and linked landing page.
3. Enumerate catalogues and every pagination state.
4. Open every individual product and detail page.
5. Record page sections, metadata, curriculum, prerequisites, outcomes, instructors, price, access, related products and calls to action.
6. Inspect all relevant registration, enrolment, checkout, assessment, credential and verification steps.
7. Inspect public resources, article categories, archives, search, downloads and webinar listings.
8. Inspect authenticated experiences only when access is authorized. Do not circumvent controls.
9. Observe browser-visible technical behaviour and public documentation; do not infer private architecture from appearance.
10. Map every feature to SIU requirements and tests.

## 3. Required evidence record

Each page/product/feature must have a record with these fields:

| Field | Meaning |
|---|---|
| Audit ID | Stable unique identifier, e.g. BC-PAGE-0001 or 101-CERT-0001 |
| Source site | Blockchain Council or 101 Blockchains |
| Canonical URL | Exact inspected URL |
| Page/product title | Exact displayed title |
| Item type | Page, course, certification, masterclass, pathway, resource, dashboard, flow, etc. |
| Parent/category | Catalogue or navigation parent |
| Inspection date/time | Timestamp and timezone |
| Inspection state | Inspected, partial, inaccessible, blocked, not found, redirect, etc. |
| Evidence | Notes, screenshots where permitted, source refs, observed interactions |
| Content | Curriculum, benefits, prerequisites, outcomes and related details |
| Commercial terms | Displayed price, currency, discount, billing and access conditions |
| Journey | Entry point, steps, decisions, end state and error states |
| Technical observations | Browser-visible behaviour and documented integrations |
| Confidence | Verified, observed, claimed, inferred, unknown |
| SIU mapping | Requirement ID, module and proposed SIU route |
| Test mapping | Test ID and acceptance criteria |
| Reviewer | Person or agent responsible |
| Follow-up | Open questions and next action |

## 4. Evidence classification

- **VERIFIED FACT:** directly established by reliable page content or documentation.
- **OBSERVED BEHAVIOUR:** directly exercised in an authorized user journey.
- **MARKETING CLAIM:** statement made by the provider but not independently validated.
- **INFERENCE:** plausible interpretation; must not be presented as fact.
- **SIU PROPOSAL:** design recommendation for SIU, not a competitor fact.
- **UNKNOWN:** not inspected or evidence unavailable.

## 5. Catalogue enumeration

Maintain separate item records for every individual course, certification, exam, bundle, masterclass, skill path, career path and resource. Shared functionality may map to one SIU service, but the source item identity must remain intact.

For each catalogue:
- Capture total count when the provider states one.
- Capture page size and every pagination URL.
- Record sort/filter/search behaviour.
- Check whether items appear in multiple categories.
- Deduplicate only by canonical identity, not by similar titles.
- Record removed, redirected, unavailable and region-restricted items.
- Recheck counts because catalogues change over time.

## 6. Authenticated and transactional inspection

Use only accounts and permissions legitimately available to the audit team. Never:
- bypass authentication or paywalls;
- use another person's credentials;
- submit false identity or payment details;
- trigger real purchases or irreversible transactions without authorization;
- access private data belonging to other users.

Where a journey cannot be completed safely, record the exact stopping point and mark the remaining steps `BLOCKED` or `NOT VERIFIED`.

## 7. Technical discovery

Permitted public observations include:
- HTML and page metadata;
- public robots and sitemap files when accessible;
- publicly documented APIs and integrations;
- browser-visible network requests generated by normal public page use;
- performance, responsive behaviour and accessibility observations;
- public security headers and cookie/consent behaviour.

Do not attempt penetration testing, credential attacks, exploitation or access to private endpoints without explicit authorization and a defined test scope.

## 8. Exit criteria

The audit may be declared exhaustive only when:
- all 14 categories meet their completion criteria;
- all discovered pages and products are represented;
- all pagination and archives are enumerated;
- inaccessible areas are clearly bounded and disclosed;
- all source items map to SIU requirements or an explicit out-of-scope rationale;
- test evidence supports functional claims;
- a second reviewer checks the inventory for gaps;
- the report states its coverage date and limitations.

No finite public-web scan can prove the absence of every hidden, personalized, region-specific or authenticated page. State the actual coverage boundary rather than claiming absolute certainty.


---



<!-- Source file: docs/reconnaissance/SOURCE-INVENTORY.md -->


# Source Inventory — Current Reconnaissance Baseline

**Important:** This is a partial evidence register, not a complete inventory of either website.

## 1. Primary websites

| Source | URL | Evidence state |
|---|---|---|
| Blockchain Council | https://www.blockchain-council.org/ | Homepage inspected |
| Blockchain Council Academy | https://academy.blockchain-council.org/ | Catalogue/search evidence observed; individual catalogue coverage incomplete |
| 101 Blockchains | https://101blockchains.com/ | Homepage inspected |

## 2. Blockchain Council observations

The inspected homepage showed:
- Navigation areas for Certifications, Live Trainings, Membership, For Organizations, Subscriptions and Resources.
- Certification subject groupings including blockchain, blockchain development, AI and machine learning, Web3 and metaverse, cryptocurrency and digital assets, and blockchain for business.
- Selected certification examples including Certified Blockchain Expert, Certified Cryptocurrency Expert, Certified Agentic AI Expert, Certified Cryptocurrency Trader, Certified Web3 Expert, Online Degree in Blockchain, Certified Uniswap Expert and Certified Quorum Expert.
- Live training examples, alumni network and member directory.
- Membership benefits such as training discounts, member certificate, premium content, webinars/workshops, publishing and course bundles.
- Enterprise solution themes including custom learning paths, account management, progress analytics, compliance reporting and volume licensing.
- Research and Knowledge Hub.

The homepage's “500+ certifications” statement is a provider marketing claim and should not be treated as a verified count of currently available individual products.

### Known detail pages

| Feature | URL | What is known |
|---|---|---|
| Affiliate partner programme | https://www.blockchain-council.org/affiliate-partner-program/ | Affiliate application, tracking, marketing assets, dashboard and commission information were described in the page evidence. Terms must be rechecked before SIU adopts any model. |
| Instructor programme | https://academy.blockchain-council.org/pages/become-an-instructor | Instructor/course creation and delivery model, course materials and revenue-share concepts identified. |
| Enterprise & academic partnerships | https://www.blockchain-council.org/partner-with-us/ | Enterprise licensing, custom learning paths, co-branded learning and partnership management themes identified. |

The Academy catalogue search showed a paginated course catalogue and examples including Certified Claude AI Expert, AI Security Professional, Master AI & Web3, Certified SLM Expert, Certified LLM Developer and Certified Fintech Expert. A historical page crawl showed course/exam product separation and different pagination. These observations require fresh item-by-item verification.

## 3. 101 Blockchains observations

The inspected homepage navigation exposed:
- Training Library;
- Career Accelerator;
- Certifications;
- Courses;
- Masterclasses;
- Skill Paths;
- Career Paths;
- Pricing Plans;
- Platform Overview;
- Find Your Dream Job;
- Accreditation;
- Webinars, Free Course, Free Resources, Flashcards, Presentations, eBooks, Blog and Expense My Learning;
- Business offerings including Technology, Consulting, Universities and Team Plans.

### Individual course names observed in navigation

- Blockchain Fundamentals (Free)
- NFT Fundamentals
- Web3 Application Development
- DeFi
- Ethereum Technology
- How to Build Your Career in Blockchain
- RWA Tokenization Fundamentals
- Advanced RWA Tokenization
- Stablecoins Mastery
- Machine Learning Fundamentals
- Web3 Development with Foundry
- Mastering Generative AI with LLMs
- Blockchain Scalability and Interoperability
- Smart Contracts Development
- Advanced Solidity Development
- FinTech Fundamentals
- Blockchains & Supply Chain Management

This list is only the set observed in the inspected navigation evidence, not a guarantee that it is the complete current course catalogue.

### Masterclass names observed

- Central Bank Digital Currency
- Stablecoin
- Blockchain Like a Boss
- AI and Fintech
- Blockchain in Healthcare
- Blockchain for Real Estate
- Blockchain and Data Privacy
- Blockchain in Finance
- Zero Knowledge Proofs

### Skill path names observed

- DeFi
- Ethereum
- NFT
- Cryptocurrency
- Fintech
- Generative AI
- Tokenization
- Smart Contracts
- Metaverse
- Solidity

### Career path names observed

- Crypto Bull Run Ready
- Web3 Expert
- Blockchain Engineer
- Blockchain Developer
- Prompt Engineer
- Web3 Security Expert

More career-path entries may exist; this list is not asserted as exhaustive.

### Distinct commercial programme pages

| Feature | URL | SIU capability to assess |
|---|---|---|
| Partnerships | https://101blockchains.com/partnerships/ | Institutional and strategic partnerships |
| Affiliate programme | https://101blockchains.com/affiliates/ | Affiliate applications, tracking, commissions and payouts |
| Become an Instructor | https://101blockchains.com/become-an-instructor/ | Instructor recruitment, vetting and onboarding |
| Refer a Friend | https://101blockchains.com/refer-a-friend/ | Referral attribution and rewards |

## 4. Known evidence references from the prior web reconnaissance

These are conversation evidence references, not repository file paths:
- `turn781732view0` — Blockchain Council homepage.
- `turn781732view1` — 101 Blockchains homepage.
- `turn192752view0` — 101 Blockchains partnerships page/navigation evidence.
- `turn192752view1` — affiliate page/navigation evidence.
- `turn192752view2` — instructor page/navigation evidence.
- `turn192752view3` — refer-a-friend page/navigation evidence.
- `turn192752search0` — Blockchain Council affiliate programme.
- `turn192752search1` — Blockchain Council instructor page.
- `turn192752search2` — Blockchain Council enterprise and academic partnerships.
- `turn781732view4` — historical Blockchain Council Academy catalogue crawl; stale and not current proof.

These references should be retained in the audit working record when the corresponding source snapshots or citations are available. Do not treat them as substitutes for a fresh inspection.

## 5. Known limitations

- Sitemap index retrieval attempts were unsuccessful in the prior reconnaissance. This does not prove that the sites lack sitemaps.
- Individual course, certification and masterclass pages remain incompletely inspected.
- Authenticated dashboards and complete transactional journeys remain unverified.
- Catalogue counts and promotions can change; record capture dates and recheck.


---



<!-- Source file: docs/reconnaissance/USER-JOURNEYS.md -->


# User Journeys Requiring Inspection and SIU Design

This document defines journeys to inspect on competitor platforms and journeys SIU should support. Competitor behaviour must be marked unverified until actually observed.

## Learner journeys

1. Discover a course from homepage, search, category or recommendation.
2. Review course detail, curriculum, instructor, outcomes, prerequisites and price.
3. Register or sign in.
4. Enrol in a free or paid course.
5. Complete payment where required and receive confirmation.
6. Access course content and resume progress.
7. Complete lessons, quizzes, assignments and practical work.
8. Sit an examination where applicable.
9. Receive a course-completion certificate, professional credential or participation certificate as appropriate.
10. Verify a credential through a public verification mechanism.
11. Purchase or enrol in a next course, bundle or pathway.
12. Request support, refund or account assistance under published policy.

## Certification journey

Discovery → credential detail → eligibility and syllabus → exam/learning product selection → payment/enrolment → preparation → exam scheduling/attempt → result → issuance/appeal or retake → verification.

Keep separate product types:
- learning course;
- exam-only product;
- course plus exam bundle;
- professional certification;
- course-completion certificate;
- participation certificate;
- academic qualification.

## Live training and masterclass journey

Discover event → inspect instructor/topic/schedule/time zone → register/pay → reminders → attend live session → access authorized recording/materials → complete assessment if applicable → obtain participation credential if offered.

## Career accelerator journey

Career self-assessment → select target role → skill-gap analysis → pathway recommendation → learning plan → projects/portfolio → CV/interview support → job discovery/referral → progress and outcome tracking.

## Instructor journey

Instructor application → identity and expertise verification → topic review → teaching demonstration or content review → agreement and revenue terms → onboarding → course creation → quality assurance → publication → learner support → performance and payout reporting.

## Affiliate journey

Programme discovery → application → approval → terms acceptance → tracking link/code → campaign → attributed conversion → commission calculation → payout eligibility → payout and dispute handling.

## Referral journey

Referral invitation → unique code/link → invitee registration → qualifying action → reward eligibility → reward issuance → fraud/abuse checks → history and support.

## Partnership journey

Partner enquiry → qualification → proposal → due diligence → agreement → pilot → integration/co-branding → launch → performance review → renewal or termination.

## Enterprise journey

Business enquiry → needs analysis → team plan/custom proposal → seat allocation → SSO/LMS integration if supported → learner provisioning → training → manager analytics → invoicing/renewal → compliance/report export.

## Membership/subscription journey

Plan comparison → eligibility → enrolment/payment → entitlement activation → benefit redemption → renewal notice → renewal/payment failure → upgrade/downgrade/cancellation → access transition and data retention.

## SIU journey requirements

For every journey define:
- actor and permissions;
- entry points;
- preconditions;
- normal flow;
- alternate and failure flows;
- notifications;
- payment and refund implications;
- data created and retained;
- security/privacy controls;
- audit events;
- accessibility and localization;
- acceptance tests.


---



<!-- Source file: docs/architecture/SIU-PLATFORM-ARCHITECTURE.md -->


# SIU Integrated Platform — Proposed Architecture

**Status:** Strategic proposal, not a description of an existing implemented system.

## 1. Architecture principles

- One coherent institutional identity and brand, with distinct user experiences.
- Modular architecture and explicit service boundaries.
- Shared identity, catalogue, enrolment, learning, assessment and credential records.
- API-first integration where justified.
- Responsive, accessible, secure and observable services.
- Incremental delivery and revenue-aware prioritization.
- Preserve auditability and regulatory credibility.

## 2. Fifteen platform pillars

1. University and Academic System
2. Learning Management System (LMS)
3. Professional Certifications
4. Skills Academy
5. Career Development and Employability
6. Business and Entrepreneurship Academy
7. Enterprise and Corporate Solutions
8. Research, Publishing and Knowledge Hub
9. Masterclasses, Events and Webinars
10. Membership and Professional Community
11. Digital Marketplace and Commerce
12. Instructor, Expert and Partner Network
13. Innovation, Technology and Digital Labs
14. Student and Learner Support
15. Governance, Trust and Compliance

## 3. User environments

- Student
- Professional Learner
- Instructor
- Enterprise / Corporate Manager
- Business / Entrepreneur
- Alumni / Community Member
- Administrator / Academic Operations

Access must be role-based and permission-checked. A person may hold multiple roles.

## 4. Shared platform capabilities

- Identity, authentication and account recovery
- User profiles and role/permission management
- Product and programme catalogue
- Search, taxonomy and recommendations
- Admissions and enrolment
- LMS content delivery and progress
- Assessments, examinations and grading
- Credential issuance and public verification
- Commerce, payments, invoicing and refunds
- Membership, subscription and entitlement management
- Instructor and partner operations
- Affiliate and referral attribution
- Events and webinar operations
- Notifications and communications
- Analytics, reporting and audit logs
- Support, disputes and service operations
- Content management and publishing

## 5. Product catalogue model

Maintain distinct records for:
- academic programme;
- course;
- course module/lesson;
- professional certification;
- exam;
- course-plus-exam bundle;
- skill pathway;
- career pathway;
- masterclass;
- live training event;
- workshop;
- webinar;
- membership plan;
- subscription plan;
- digital publication/resource;
- enterprise learning package.

A source product may map to a shared SIU capability, but must not be erased or conflated with other products.

## 6. Credential integrity

Clearly distinguish:
- course-completion certificate;
- participation certificate;
- professional certification;
- academic award/qualification;
- digital badge.

Do not market a credential as accredited, nationally recognized, degree-awarding or equivalent unless SIU has verified the legal and regulatory basis. Validate applicable Ugandan requirements with the appropriate authorities, including NCHE (https://unche.or.ug/) and UNEB (https://uneb.ac.ug/), as relevant to the proposed offering.

## 7. Commercial model candidates

Potential revenue lines, subject to legal, operational and market validation:
- individual courses;
- professional certification and examinations;
- subscriptions and memberships;
- masterclasses and workshops;
- digital publications;
- academic programmes where authorized;
- corporate learning and enterprise licensing;
- consulting and advisory;
- partnerships;
- instructor-led programmes.

Potential plan segments: Free, Student, Professional, Premium, Enterprise and Alumni. Define each tier's entitlements, pricing, limits, renewal, cancellation and eligibility before launch.

## 8. Delivery strategy

Recommended incremental phases:
1. Institutional foundation, identity, public site, CMS and core catalogue.
2. Revenue-capable learning products, checkout, enrolment and learner dashboard.
3. Assessment, credentialing, career pathways and professional development.
4. Instructor, community, affiliate, referral and enterprise features.
5. Research, publishing, advanced integrations and international expansion.

Use measurable release gates. Do not build all modules simultaneously without dependency sequencing, tests and operational ownership.


---



<!-- Source file: docs/requirements/REQUIREMENTS-BACKLOG.md -->


# SIU Requirements Backlog — Baseline SIU-001 to SIU-038

**Status:** Proposed requirements baseline. These entries are not proof of implementation.

| ID | Requirement domain | Scope / expected capability |
|---|---|---|
| SIU-001 | Public website | Responsive institutional website, navigation, landing pages, SEO and accessibility. |
| SIU-002 | CMS | Governed page, campaign, blog and resource publishing with revision workflows. |
| SIU-003 | Identity and access | Registration, sign-in, recovery, MFA options, sessions and secure identity lifecycle. |
| SIU-004 | Profiles and permissions | Role-based learner, instructor, partner, enterprise and administrator profiles. |
| SIU-005 | Master catalogue | Searchable catalogue for programmes, courses, credentials, pathways, events and resources. |
| SIU-006 | LMS | Lessons, media, progress, completion, learning plans and resume learning. |
| SIU-007 | Student information system | Academic records, cohorts, terms, progression and student administration where required. |
| SIU-008 | Admissions | Applications, eligibility, document handling, decisions and onboarding. |
| SIU-009 | Assessments | Quizzes, assignments, exams, grading, retakes and assessment integrity. |
| SIU-010 | Certifications | Certification products, exam rules, eligibility, results and issuance workflows. |
| SIU-011 | Credentials | Verifiable credentials, unique identifiers, revocation and public validation. |
| SIU-012 | Pathways | Skill and career pathways with ordered units, prerequisites and completion rules. |
| SIU-013 | Marketplace | Product discovery, bundles, cart, checkout, order history and fulfilment. |
| SIU-014 | Membership | Membership tiers, entitlements, benefits and access control. |
| SIU-015 | Instructor management | Recruitment, vetting, onboarding, content management and instructor operations. |
| SIU-016 | Enterprise learning | Organizations, teams, seat allocation, training plans and reporting. |
| SIU-017 | Research repository | Research, publications, reports, working papers and discoverability. |
| SIU-018 | Events and community | Webinars, masterclasses, live sessions, registrations and community activities. |
| SIU-019 | Finance and analytics | Orders, billing, reconciliation, refunds, revenue and operational dashboards. |
| SIU-020 | Security and governance | Privacy, security, audit, policy, records and compliance controls. |
| SIU-021 | Affiliate management | Applications, approval, tracking, attribution, commissions, payouts and disputes. |
| SIU-022 | Referral management | Referral codes, qualifying actions, reward rules, attribution and abuse prevention. |
| SIU-023 | Instructor recruitment | Application, expertise review, interview/demo, decision and onboarding. |
| SIU-024 | Instructor business management | Course publishing, learner support, revenue share and instructor dashboards. |
| SIU-025 | Institutional partnerships | University, industry, government and training partnerships, proposals and lifecycle. |
| SIU-026 | Career accelerator | Career plans, coaching, CV, portfolio, interview preparation and job readiness. |
| SIU-027 | Free learning centre | Free courses, previews, resources and conversion pathways. |
| SIU-028 | Interactive study tools | Flashcards, practice questions, revision and learning aids. |
| SIU-029 | Digital publications | eBooks, presentations, podcasts, reports and downloads. |
| SIU-030 | Employer learning sponsorship | Employer-sponsored learning, reimbursement documentation and learner claims. |
| SIU-031 | Professional directory | Consent-based verified member, alumni, instructor and expert profiles. |
| SIU-032 | Member publishing | Submission, review, editorial approval and publication by eligible members. |
| SIU-033 | Live training operations | Schedules, instructors, registration, attendance, reminders and recordings. |
| SIU-034 | Membership benefits | Benefit catalogue, eligibility, redemption, limits and expiry. |
| SIU-035 | Research repository | Research metadata, search, access rights, downloads and publication workflows. |
| SIU-036 | Enterprise licensing | Seat licensing, proposals, agreements, provisioning and renewals. |
| SIU-037 | Corporate learning analytics | Team progress, completion, skill gaps and authorized compliance reporting. |
| SIU-038 | Product subscription management | Plans, billing cycles, entitlements, renewal, cancellation and payment failures. |

## Cross-cutting requirement fields

Every backlog item must eventually have:
- business owner;
- user roles;
- priority and rationale;
- dependencies;
- user stories;
- functional and non-functional requirements;
- data classification and retention;
- security/privacy controls;
- acceptance criteria;
- test cases;
- implementation status;
- release and rollback plan.

## Priority guidance

Prioritize foundational dependencies first: identity, CMS, catalogue, permissions, commerce and LMS. Deliver a narrow working vertical slice before broad expansion. Validate demand and operational capacity before introducing complex marketplaces or multi-sided revenue programmes.


---



<!-- Source file: docs/requirements/ACCEPTANCE-AND-TESTING.md -->


# Acceptance Criteria and Test Strategy

## 1. Traceability chain

Every discovered source feature must link through:

`Source item → Evidence record → SIU requirement → SIU page/module → User story → Acceptance criteria → Test case → Release`

No source item may be silently dropped. If SIU deliberately does not implement a feature, record the decision, rationale, owner and review date.

## 2. Inventory completeness tests

- Every navigation item has a destination record.
- Every catalogue pagination page is recorded.
- Every product card has a corresponding detail-page record or documented unavailable state.
- Every internal CTA is mapped to a destination and journey.
- Every resource category has an archive and item inventory.
- Duplicate items are linked to one canonical identity with all category memberships preserved.
- Counts reconcile with provider-displayed counts where available; discrepancies are explained.

## 3. Functional acceptance examples

### Catalogue
- Users can search and filter by type, topic, level and availability.
- Product detail pages clearly state outcomes, prerequisites, delivery mode, price and terms.
- Product types remain distinguishable.

### Enrolment and commerce
- Free enrolment does not request payment.
- Paid checkout displays total, currency and applicable terms before confirmation.
- Failed payment does not create a falsely paid order.
- Receipts and order history are available to the authorized purchaser.
- Refund and cancellation states are auditable.

### Learning
- Authorized learners can access enrolled content.
- Progress persists and can be resumed.
- Completion rules are explicit and consistently applied.
- Instructor and administrator permissions are appropriately restricted.

### Credentials
- Credential type is explicit.
- Issuance follows verified completion/assessment rules.
- Verification exposes only intended public data.
- Revoked or invalid credentials are clearly identified.

### Affiliate/referral
- Attribution rules are documented and testable.
- Self-referral, duplicate and suspicious activity controls are applied.
- Commission/reward calculations are auditable.
- Payout status and disputes are traceable.

### Enterprise
- Organization administrators see only their organization's permitted data.
- Seat assignment and removal are audited.
- Reports respect role and privacy boundaries.

## 4. Test layers

- Unit tests for business rules and calculations.
- API and contract tests for service boundaries.
- Integration tests for identity, payments, notifications and LMS.
- End-to-end tests for critical journeys.
- Accessibility tests.
- Responsive/browser compatibility tests.
- Security and privacy tests within an authorized scope.
- Performance and reliability tests.
- Regression tests for catalogue, entitlement and credential rules.

## 5. Release gates

A feature is not complete merely because code exists. Require:
1. reviewed requirements;
2. passing automated tests;
3. documented manual acceptance;
4. security/privacy review appropriate to risk;
5. monitoring and support readiness;
6. migration/rollback plan where relevant;
7. release notes and owner.
