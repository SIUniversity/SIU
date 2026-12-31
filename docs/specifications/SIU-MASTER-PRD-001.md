# SOFTWARE INNOVATIONS UNIVERSITY (SIU)
## MASTER WEBSITE & DIGITAL UNIVERSITY PRODUCT SPECIFICATION

**Document:** SIU-MASTER-PRD-001  
**Version:** 1.0  
**Status:** Proposed baseline specification  
**Project type:** Greenfield development  
**Repository:** https://github.com/SIUniversity/SIU.git  
**Development model:** Parallel engineering workstreams  
**Initial financial constraint:** Zero-budget implementation  
**Reference competitor:** Blockchain Council  
**Scope:** Institutional website, digital commerce, student portal, LMS, university management, credentials and professional ecosystem.

---

# PART I — PRODUCT VISION AND SCOPE

## 1. Vision

Build an integrated digital university platform that supports the complete lifecycle of a learner, from discovering SIU and purchasing educational products through enrollment, studying, assessment, graduation, credential verification and professional development.

The platform must serve:

- Prospective students.
- Enrolled students.
- Alumni.
- Independent learners.
- Instructors and lecturers.
- Academic administrators.
- Admissions personnel.
- Finance personnel.
- Researchers.
- Corporate clients.
- Institutional partners.
- Employers.
- Platform administrators.

## 2. Product domains

| ID | Product domain | Primary responsibility |
|---|---|---|
| SIU-01 | Institutional website | Institutional identity and information |
| SIU-02 | Programme catalogue | Degrees, diplomas and short courses |
| SIU-03 | Digital marketplace | Courses, e-books and digital products |
| SIU-04 | Admissions | Applications and applicant processing |
| SIU-05 | Student information system | Student records and academic administration |
| SIU-06 | Learning management system | Teaching and learning |
| SIU-07 | Assessment system | Examinations, grading and results |
| SIU-08 | Credential management | Certificates and verification |
| SIU-09 | Membership and community | Professional networking and membership |
| SIU-10 | Enterprise education | Corporate training and institutional clients |
| SIU-11 | Research and publishing | Articles, publications and research |
| SIU-12 | Events and webinars | Educational events |
| SIU-13 | Financial management | Payments, invoices and financial records |
| SIU-14 | Institutional administration | Staff, departments and operations |
| SIU-15 | Analytics and reporting | Institutional and commercial intelligence |
| SIU-16 | Platform administration | Security, configuration and governance |

All domains should operate within one coherent platform.

---

# PART II — COMPLETE WEBSITE PAGE INVENTORY

## 3. Public website

Proposed URL structure:

### 3.1 Main institutional pages

| ID | Proposed URL | Page | Required functionality |
|---|---|---|---|
| WEB-001 | / | Homepage | Institutional introduction, programmes, news and CTAs |
| WEB-002 | /about/ | About SIU | History, mission, vision and institutional profile |
| WEB-003 | /leadership/ | Leadership | Leadership profiles |
| WEB-004 | /governance/ | Governance | Governance structure and policies |
| WEB-005 | /faculties/ | Faculties | Academic faculties |
| WEB-006 | /departments/ | Departments | Department directory |
| WEB-007 | /campuses/ | Campuses | Campus information |
| WEB-008 | /contact/ | Contact | Contact forms and institutional contacts |
| WEB-009 | /careers/ | Careers | Job advertisements and applications |
| WEB-010 | /news/ | News | Institutional news |
| WEB-011 | /events/ | Events | Upcoming and past events |
| WEB-012 | /faq/ | FAQs | Searchable institutional FAQs |

### 3.2 Academic programme pages

| ID | Proposed URL | Page |
|---|---|---|
| ACA-001 | /academics/ | Academic overview |
| ACA-002 | /programmes/ | Programme directory |
| ACA-003 | /programmes/degrees/ | Degree programmes |
| ACA-004 | /programmes/diplomas/ | Diploma programmes |
| ACA-005 | /programmes/certificates/ | Certificate programmes |
| ACA-006 | /programmes/short-courses/ | Short courses |
| ACA-007 | /programmes/professional/ | Professional certifications |
| ACA-008 | /programmes/online/ | Online programmes |
| ACA-009 | /programmes/{slug}/ | Individual programme |
| ACA-010 | /faculties/{slug}/ | Individual faculty |
| ACA-011 | /departments/{slug}/ | Individual department |
| ACA-012 | /academic-calendar/ | Academic calendar |
| ACA-013 | /academic-regulations/ | Academic regulations |
| ACA-014 | /tuition-fees/ | Tuition and fee schedules |
| ACA-015 | /scholarships/ | Scholarships and financial aid |

Every programme page must display:

- Programme title.
- Programme description.
- Award type.
- Faculty and department.
- Entry requirements.
- Learning outcomes.
- Curriculum.
- Duration.
- Study mode.
- Tuition information.
- Application requirements.
- Application deadline where applicable.
- Career opportunities.
- Programme status.
- Accreditation or approval status, where applicable.
- Application CTA.

Only officially approved awards and accreditation claims may be published as established facts.

### 3.3 Admissions pages

| ID | Proposed URL | Page |
|---|---|---|
| ADM-001 | /admissions/ | Admissions homepage |
| ADM-002 | /admissions/requirements/ | Entry requirements |
| ADM-003 | /admissions/how-to-apply/ | Application instructions |
| ADM-004 | /admissions/apply/ | Application portal |
| ADM-005 | /admissions/international/ | International applicants |
| ADM-006 | /admissions/transfer/ | Transfer admissions |
| ADM-007 | /admissions/fees/ | Admissions fees |
| ADM-008 | /admissions/status/ | Application tracking |
| ADM-009 | /admissions/acceptance/ | Acceptance information |
| ADM-010 | /admissions/faq/ | Admissions FAQs |

### 3.4 Digital products and commerce

Inspired by Blockchain Council's unified catalogue, SIU should provide one product catalogue with distinct product types.

| ID | Proposed URL | Page |
|---|---|---|
| COM-001 | /store/ | Digital marketplace |
| COM-002 | /store/courses/ | Course catalogue |
| COM-003 | /store/certifications/ | Professional certifications |
| COM-004 | /store/examinations/ | Examination products |
| COM-005 | /store/ebooks/ | E-books |
| COM-006 | /store/templates/ | Digital templates |
| COM-007 | /store/software/ | Software and tools |
| COM-008 | /store/learning-paths/ | Bundled learning paths |
| COM-009 | /store/{slug}/ | Individual product |
| COM-010 | /cart/ | Shopping cart |
| COM-011 | /checkout/ | Checkout |
| COM-012 | /orders/ | Order history |
| COM-013 | /orders/{id}/ | Order details |
| COM-014 | /downloads/ | Purchased downloads |
| COM-015 | /refund-policy/ | Refund policy |

Product types must include:

1. Free products.
2. Paid self-paced courses.
3. Instructor-led training.
4. Professional certification programmes.
5. Examination-only products.
6. E-books.
7. Learning bundles.
8. Subscriptions.
9. Memberships.
10. Enterprise licences.

A product must have a unique identifier, price, description, product type, access rules, publication status and associated fulfilment process.

### 3.5 Membership and professional network

| ID | Proposed URL | Page |
|---|---|---|
| MEM-001 | /membership/ | Membership homepage |
| MEM-002 | /membership/plans/ | Membership plans |
| MEM-003 | /membership/benefits/ | Member benefits |
| MEM-004 | /membership/apply/ | Membership registration |
| MEM-005 | /community/ | Professional community |
| MEM-006 | /community/directory/ | Public member directory |
| MEM-007 | /community/events/ | Member events |
| MEM-008 | /alumni/ | Alumni network |
| MEM-009 | /partners/ | Partnership programme |
| MEM-010 | /affiliate/ | Affiliate programme |
| MEM-011 | /enterprise/ | Corporate education |

Membership tiers should be configurable rather than hardcoded.

Proposed initial tiers:

- Free.
- Student.
- Professional.
- Premium.
- Enterprise.

Membership entitlements must be configurable independently of membership pricing.

### 3.6 Research and knowledge platform

| ID | Proposed URL | Page |
|---|---|---|
| RES-001 | /research/ | Research homepage |
| RES-002 | /research/publications/ | Publications |
| RES-003 | /research/journals/ | Journals |
| RES-004 | /research/projects/ | Research projects |
| RES-005 | /research/centres/ | Research centres |
| RES-006 | /knowledge/ | Knowledge hub |
| RES-007 | /articles/ | Articles |
| RES-008 | /articles/{slug}/ | Individual article |
| RES-009 | /authors/ | Authors |
| RES-010 | /authors/{slug}/ | Author profile |
| RES-011 | /ebooks/ | E-book library |
| RES-012 | /resources/ | Educational resources |
| RES-013 | /case-studies/ | Case studies |
| RES-014 | /whitepapers/ | White papers |

The publishing engine must support categories, tags, authors, editors, featured content, publication dates, revisions and search.

### 3.7 Additional institutional pages

- /library/
- /student-services/
- /international-relations/
- /industry-collaboration/
- /innovation/
- /incubation/
- /entrepreneurship/
- /technology-transfer/
- /community-outreach/
- /webinars/
- /workshops/
- /competitions/
- /hackathons/
- /accreditation/
- /policies/
- /privacy-policy/
- /terms/
- /accessibility/
- /security/
- /sitemap.xml

The existence of a page does not authorize SIU to make unsupported institutional or accreditation claims.

---

# PART III — AUTHENTICATED APPLICATION INVENTORY

## 4. Student portal

Base URL: /portal/

| ID | Page | Functional requirements |
|---|---|---|
| STU-001 | Dashboard | Personalized student dashboard |
| STU-002 | Profile | Personal and contact information |
| STU-003 | Academic records | Academic history |
| STU-004 | Enrolment | Programme and course enrolment |
| STU-005 | Course registration | Semester registration |
| STU-006 | Timetable | Personal timetable |
| STU-007 | Learning access | Enrolled courses |
| STU-008 | Results | Examination results |
| STU-009 | Transcript | Academic transcript |
| STU-010 | Financial account | Student financial ledger |
| STU-011 | Payments | Payment history |
| STU-012 | Invoices | Invoice downloads |
| STU-013 | Applications | Application tracking |
| STU-014 | Documents | Document submission and downloads |
| STU-015 | Library | Library resources |
| STU-016 | Announcements | Institutional notices |
| STU-017 | Support | Support requests |
| STU-018 | Notifications | Alerts and notifications |
| STU-019 | Credentials | Certificates and awards |
| STU-020 | Settings | Account and security settings |

Students must only access their own authorized records.

## 5. Learning management system

Base URL: /learn/

### Student learning functions

- Course dashboard.
- Course modules.
- Lessons.
- Video lectures.
- Downloadable notes.
- Reading materials.
- Learning objectives.
- Interactive activities.
- Quizzes.
- Assignments.
- Project submissions.
- Discussion forums.
- Instructor feedback.
- Course progress.
- Assessment history.
- Completion status.
- Course certificates.

### Instructor functions

- Instructor dashboard.
- Course creation.
- Course editing.
- Curriculum management.
- Lesson authoring.
- Content uploads.
- Student enrollment management.
- Assignment creation.
- Quiz creation.
- Question banks.
- Grading.
- Feedback.
- Attendance.
- Learning analytics.
- Course announcements.
- Discussion moderation.

### LMS administrative functions

- Course approval.
- Instructor assignment.
- Curriculum approval.
- Course publication.
- Course versioning.
- Enrollment monitoring.
- Learning activity monitoring.
- Content moderation.
- Completion management.
- LMS reporting.

### Course structure

University  
→ Faculty  
→ Department  
→ Programme  
→ Academic year  
→ Semester  
→ Course unit  
→ Module  
→ Lesson  
→ Learning activity  
→ Assessment

Short professional courses may use a simplified structure without forcing them into the university semester model.

---

# PART IV — UNIVERSITY MANAGEMENT SYSTEM

## 6. Administrative modules

| ID | Module | Required functionality |
|---|---|---|
| UMS-001 | Institutional setup | University configuration |
| UMS-002 | Faculties | Faculty administration |
| UMS-003 | Departments | Department management |
| UMS-004 | Programmes | Academic programme management |
| UMS-005 | Admissions | Applicant management |
| UMS-006 | Student registry | Student records |
| UMS-007 | Staff registry | Employee records |
| UMS-008 | Course management | Course and curriculum management |
| UMS-009 | Academic calendar | Academic scheduling |
| UMS-010 | Enrolment | Student enrolment |
| UMS-011 | Timetabling | Class scheduling |
| UMS-012 | Attendance | Attendance management |
| UMS-013 | Examinations | Examination management |
| UMS-014 | Grading | Results and grading |
| UMS-015 | Transcripts | Academic transcript generation |
| UMS-016 | Finance | Student billing and finance |
| UMS-017 | Scholarships | Financial aid administration |
| UMS-018 | Human resources | Staff administration |
| UMS-019 | Library | Library management |
| UMS-020 | Research administration | Research records |
| UMS-021 | Quality assurance | Academic quality monitoring |
| UMS-022 | Credential issuance | Certificate management |
| UMS-023 | Alumni | Alumni management |
| UMS-024 | Reporting | Management reports |
| UMS-025 | Audit logs | Administrative activity records |

## 7. Financial management

The system must support:

- Student tuition invoices.
- Application fees.
- Course purchases.
- Membership fees.
- Examination fees.
- Installments.
- Scholarships and discounts.
- Payment allocation.
- Receipts.
- Refund requests.
- Financial adjustments.
- Outstanding balances.
- Revenue reporting.

Uganda-oriented payment architecture should accommodate:

- Mobile money integrations.
- Bank transfers.
- Card payments through an available supported provider.
- Manual payment verification where necessary.

Provider integrations must be selected after confirming availability, transaction costs, merchant requirements and API documentation.

No successful payment should be assumed solely because a browser redirects to a success page. Payment status must be confirmed by a trusted server-side provider notification or reconciliation process.

---

# PART V — FUNCTIONAL REQUIREMENTS

## 8. Core functional requirements

### FR-001: Identity and access

The platform shall:

- Support secure account registration.
- Support login and logout.
- Support password recovery.
- Support email verification.
- Support role-based permissions.
- Support optional multi-factor authentication.
- Support session management.
- Support account suspension.
- Maintain authentication audit records.

### FR-002: Unified user identity

A user shall maintain one account across public commerce, student services, learning, membership and professional services.

Multiple roles may be attached to the same identity.

### FR-003: Programme catalogue

Administrators shall create, update, publish, archive and categorize programmes.

Programme changes must not silently alter the historical academic records of enrolled students.

### FR-004: Admissions

Applicants shall be able to:

1. Create accounts.
2. Select programmes.
3. Complete application forms.
4. Upload required documents.
5. Pay applicable fees.
6. Track application status.
7. Receive admissions decisions.
8. Accept or decline offers.

Staff shall review and approve or reject applications with recorded reasons.

### FR-005: Commerce

The marketplace shall support:

- Product search.
- Category filtering.
- Sorting.
- Pricing.
- Discounts.
- Coupons.
- Cart management.
- Checkout.
- Payment confirmation.
- Order management.
- Digital fulfilment.
- Refund processing.

### FR-006: LMS

The learning system shall support the complete teaching and learning lifecycle, including course authoring, delivery, assessment, grading, feedback and completion.

### FR-007: Examination management

The examination engine shall support:

- Question banks.
- Multiple-choice questions.
- True/false questions.
- Short-answer questions.
- Essay questions.
- Randomized questions.
- Configurable examination duration.
- Attempt limits.
- Automatic grading where appropriate.
- Manual grading.
- Examination results.
- Review and moderation.

High-stakes examinations require additional identity, integrity and incident-management controls.

### FR-008: Credentials

Each issued credential shall have:

- Unique credential identifier.
- Holder identity.
- Issuing institution.
- Qualification or course.
- Issue date.
- Expiration date where applicable.
- Credential status.
- Verification URL.
- Authorized issuance record.

Public verification must reveal only information approved for public disclosure.

### FR-009: Publishing

Authorized editors shall be able to create, review, approve, publish, update and archive institutional content.

### FR-010: Notifications

The system shall support in-platform notifications and configurable email notifications.

SMS and messaging integrations may be introduced when funding and provider access permit.

### FR-011: Reporting

Administrators shall have access to authorized reports covering:

- Applications.
- Admissions.
- Enrolment.
- Course participation.
- Student performance.
- Completion.
- Payments.
- Revenue.
- Product sales.
- Membership.
- Certificates.
- Staff activity.

### FR-012: Auditability

Sensitive actions shall generate audit records identifying the actor, action, affected record, timestamp and relevant outcome.

---

# PART VI — USER JOURNEYS

## 9. Journey A: Prospective student to enrolled student

1. Visitor accesses SIU homepage.
2. Visitor discovers a programme.
3. Visitor reads programme details.
4. Visitor creates an account.
5. Visitor submits an application.
6. Visitor uploads supporting documents.
7. Applicant pays any applicable fee.
8. Admissions staff review the application.
9. Applicant receives a decision.
10. Applicant accepts an offer.
11. Student is created in the institutional registry.
12. Student completes registration.
13. Student receives access to the student portal.
14. Student registers for courses.
15. Student receives LMS access.

**Acceptance criteria:** A successful admission must create or update one authoritative student record, without duplicate identities.

## 10. Journey B: Independent learner purchasing a course

1. Visitor opens the marketplace.
2. Visitor searches for a course.
3. Visitor reviews learning objectives and price.
4. Visitor adds the course to the cart.
5. Visitor registers or signs in.
6. Visitor completes checkout.
7. Payment is confirmed.
8. Order becomes fulfilled.
9. Course access is granted.
10. Learner completes course content.
11. Learner completes assessments.
12. Completion eligibility is evaluated.
13. Credential is issued if requirements are satisfied.

**Acceptance criteria:** A paid course must never be unlocked solely on an unverified client-side payment confirmation.

## 11. Journey C: Instructor delivering a course

1. Instructor signs in.
2. Instructor creates a course draft.
3. Instructor defines learning outcomes.
4. Instructor creates modules and lessons.
5. Instructor uploads learning materials.
6. Instructor creates assessments.
7. Academic authority reviews the course.
8. Course is approved and published.
9. Students enroll.
10. Instructor monitors progress.
11. Instructor grades submissions.
12. Instructor provides feedback.
13. Course completion is recorded.

## 12. Journey D: Certificate verification

1. Learner completes an eligible programme.
2. Assessment results are finalized.
3. Credential eligibility is checked.
4. Authorized issuer approves issuance.
5. Unique credential is generated.
6. Student receives the credential.
7. Student shares its verification URL.
8. Employer opens public verification.
9. System confirms authenticity and current status.

Revoked or corrected credentials must retain an auditable history.

## 13. Journey E: Corporate training

1. Organization visits the enterprise page.
2. Organization submits an enquiry.
3. SIU business representative reviews the enquiry.
4. Training requirements are collected.
5. Proposal is prepared.
6. Contract and pricing are agreed.
7. Organization purchases a training package.
8. Employee seats are allocated.
9. Employees receive learning accounts.
10. Training is delivered.
11. Completion and performance reports are produced.

---

# PART VII — TECHNICAL ARCHITECTURE

## 14. Architectural principles

The initial architecture should be:

- Modular.
- Secure.
- Maintainable.
- Open-source-first.
- Mobile responsive.
- API-ready.
- Accessible.
- Extensible.
- Cost-conscious.

Start with a modular monolith, not a large microservices deployment.

Each business domain should have clearly defined application boundaries, data ownership and service interfaces.

Modules may be separated into independent services only when operational scale or genuine technical requirements justify doing so.

## 15. Proposed reference technology stack

The following is a proposed implementation baseline, not a claim about the repository's existing technology.

| Layer | Proposed technology |
|---|---|
| Backend | Python and Django |
| Frontend | Django templates, HTMX and modern CSS |
| Styling | Tailwind CSS |
| Database | PostgreSQL |
| API | Django REST Framework |
| Authentication | Django authentication and secure session management |
| Background tasks | Celery when required |
| Cache | Redis when justified |
| Search | PostgreSQL full-text search initially |
| File storage | Local development storage; S3-compatible storage later |
| Testing | Pytest and Django test framework |
| Browser testing | Playwright |
| Version control | Git and GitHub |
| CI | GitHub Actions |
| Deployment | Supported Linux hosting |
| Documentation | Markdown and OpenAPI |

A simpler initial deployment should avoid making Redis, Celery, paid search infrastructure or external storage mandatory before they are needed.

## 16. Proposed repository structure

```text
SIU/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── .env.example
│
├── docs/
│   ├── strategy/
│   ├── architecture/
│   ├── requirements/
│   ├── specifications/
│   ├── api/
│   ├── security/
│   ├── operations/
│   └── decisions/
│
├── config/
│   ├── settings/
│   ├── urls.py
│   └── asgi.py
│
├── apps/
│   ├── identity/
│   ├── users/
│   ├── institutions/
│   ├── faculties/
│   ├── departments/
│   ├── programmes/
│   ├── admissions/
│   ├── students/
│   ├── staff/
│   ├── academics/
│   ├── enrolment/
│   ├── timetable/
│   ├── attendance/
│   ├── lms/
│   ├── assessments/
│   ├── examinations/
│   ├── grading/
│   ├── credentials/
│   ├── catalogue/
│   ├── commerce/
│   ├── payments/
│   ├── subscriptions/
│   ├── membership/
│   ├── enterprise/
│   ├── research/
│   ├── publishing/
│   ├── events/
│   ├── library/
│   ├── finance/
│   ├── hr/
│   ├── communications/
│   ├── support/
│   ├── analytics/
│   └── audit/
│
├── templates/
├── static/
├── media/
├── tests/
│
├── scripts/
├── deployment/
└── .github/
    └── workflows/
```

Applications must be introduced incrementally. The directory tree is the target architecture, not a requirement to create empty modules without functionality.

## 17. Core data model

The platform should maintain clearly defined relationships among:

### Institutional entities

- Institution
- Campus
- Faculty
- Department
- Programme
- AcademicYear
- Semester
- CourseUnit

### Identity entities

- User
- Role
- Permission
- UserRole
- Student
- Staff
- Instructor
- Applicant
- Member

### Academic entities

- Application
- Admission
- Enrolment
- Registration
- CourseOffering
- Timetable
- Attendance
- Assessment
- Examination
- Submission
- Grade
- Transcript

### LMS entities

- LearningCourse
- CourseModule
- Lesson
- LearningResource
- LearningActivity
- Quiz
- Question
- QuestionOption
- LearningAttempt
- ProgressRecord

### Commerce entities

- Product
- ProductCategory
- Price
- Cart
- CartItem
- Order
- OrderItem
- Payment
- Invoice
- Refund
- Coupon
- Subscription

### Credential entities

- Credential
- CredentialIssuer
- CredentialHolder
- CredentialEvidence
- CredentialStatus
- VerificationEvent

### Operational entities

- Notification
- SupportTicket
- Document
- AuditEvent
- Publication
- Event
- ResearchProject

Important integrity rules:

1. Use stable unique identifiers.
2. Maintain foreign-key relationships.
3. Use database transactions for financial and academic operations.
4. Maintain immutable or append-only histories for critical financial and academic events.
5. Preserve historical programme and course versions.
6. Avoid duplicate student and user identities.
7. Store timestamps consistently.
8. Apply explicit authorization to every sensitive data operation.

## 18. API architecture

Proposed API namespace:

`/api/v1/`

Core resource groups:

- /identity/
- /users/
- /institutions/
- /programmes/
- /applications/
- /students/
- /enrolments/
- /courses/
- /learning/
- /assessments/
- /examinations/
- /results/
- /credentials/
- /catalogue/
- /orders/
- /payments/
- /membership/
- /events/
- /research/
- /notifications/
- /reports/

Requirements:

- Consistent response structures.
- Input validation.
- Pagination.
- Filtering.
- Authentication.
- Permission checks.
- Rate limiting.
- Versioning.
- API documentation.
- Error handling.
- Audit logging for sensitive operations.

---

# PART VIII — SECURITY, QUALITY AND PERFORMANCE

## 19. Security requirements

### Authentication and authorization

- Secure password hashing.
- Secure session handling.
- CSRF protection.
- Protection against brute-force login attempts.
- Role-based access control.
- Object-level authorization.
- Optional MFA.
- Account recovery protections.
- Administrative session controls.

### Application security

- Input validation.
- Output escaping.
- SQL injection protection.
- XSS protection.
- File upload validation.
- Secure HTTP headers.
- Dependency vulnerability monitoring.
- Secret management.
- HTTPS.
- Backup protection.
- Audit logging.

### Financial security

- Never store raw payment-card details.
- Verify payment-provider notifications.
- Prevent duplicate transaction processing.
- Use idempotency where appropriate.
- Maintain payment reconciliation records.
- Separate payment initiation from payment confirmation.

### Academic integrity

- Record assessment attempts.
- Protect examination materials.
- Record grading changes.
- Restrict result modification.
- Maintain result publication histories.
- Protect transcripts and credentials.

## 20. Privacy requirements

The platform must implement:

- Data minimization.
- Purpose limitation.
- Consent management where applicable.
- Data access controls.
- Secure document handling.
- Data retention schedules.
- Account lifecycle procedures.
- Data export processes.
- Incident response.
- Privacy notices.

Legal requirements must be evaluated against applicable Ugandan data protection legislation and any additional jurisdictions in which SIU operates.

## 21. Quality requirements

| Area | Requirement |
|---|---|
| Availability | Defined deployment and recovery objectives |
| Performance | Optimized server responses and assets |
| Accessibility | WCAG 2.2 AA target |
| Responsiveness | Mobile, tablet and desktop |
| Browser support | Current major browsers |
| Reliability | Transactions and integrity checks |
| Maintainability | Modular code and documentation |
| Scalability | Horizontal deployment readiness |
| Observability | Structured logs and error monitoring |
| Backup | Scheduled database and file backups |
| Recovery | Tested restoration procedures |
| SEO | Search-friendly public pages |

Performance should be measured using real deployment data and Core Web Vitals, not assumed from development-machine performance.

---

# PART IX — TRACEABILITY AND ACCEPTANCE TESTING

## 22. Requirement traceability model

Every requirement must have a unique identifier and link to:

1. The business objective.
2. The relevant website or application page.
3. The responsible module.
4. The implementation issue.
5. The test case.
6. The evidence of completion.

Example:

| Requirement | Page | Module | Test |
|---|---|---|---|
| FR-001 | /portal/login/ | Identity | AUTH-001 |
| FR-003 | /programmes/ | Programmes | ACA-001 |
| FR-004 | /admissions/apply/ | Admissions | ADM-001 |
| FR-005 | /checkout/ | Commerce | COM-001 |
| FR-006 | /learn/ | LMS | LMS-001 |
| FR-007 | /examinations/ | Examinations | EXM-001 |
| FR-008 | /verify/{id}/ | Credentials | CRE-001 |
| FR-011 | /admin/reports/ | Analytics | REP-001 |

## 23. Minimum acceptance tests

**AUTH-001:** Users can register, authenticate and recover accounts.

**AUTH-002:** Users cannot access unauthorized roles or records.

**ADM-001:** Applicants can complete and submit applications.

**ADM-002:** Admissions decisions are recorded and communicated.

**ACA-001:** Approved programmes can be published and discovered.

**STU-001:** An admitted student can access their own student dashboard.

**LMS-001:** Enrolled students can access authorized course materials.

**LMS-002:** Instructors can create and manage course content.

**EXM-001:** Students can complete authorized assessments.

**EXM-002:** Unauthorized users cannot modify examination results.

**COM-001:** A successful verified purchase generates an order.

**COM-002:** Failed or unverified payments do not grant paid entitlements.

**CRE-001:** Issued credentials can be independently verified.

**CRE-002:** Revoked credentials cannot be represented as currently valid.

**FIN-001:** Payments reconcile with financial records.

**AUD-001:** Sensitive administrative actions create audit records.

**PUB-001:** Authorized editors can publish and update institutional content.

**MOB-001:** Core user journeys work on mobile devices.

A module is not complete merely because its pages render. It must satisfy its business requirements, authorization rules, data integrity rules and acceptance tests.

---

# PART X — COMPETITIVE GAP ANALYSIS

## 24. Blockchain Council versus SIU target

| Capability | Blockchain Council reference | SIU target |
|---|---|---|
| Institutional presence | Certification-oriented organization | Full institutional website |
| Product catalogue | Courses, certifications, exams, live training, e-books | Unified academic and commercial catalogue |
| Programme hierarchy | Certification categories | Faculties, departments, programmes and courses |
| Admissions | Commercial enrolment | Full applicant lifecycle |
| Student records | Learner and member access | Institutional student information system |
| LMS | Self-paced and instructor-led training | Integrated LMS |
| Examinations | Certification examinations | Academic and professional examinations |
| Credentials | Verifiable digital credentials | Academic and professional credential registry |
| Membership | Individual and business plans | Student, alumni and professional memberships |
| Corporate training | Corporate programmes | Enterprise training and institutional partnerships |
| Publishing | Large educational knowledge hub | Research, journals and institutional publishing |
| Events | Webinars and workshops | Institutional and professional events |
| Financial management | Product and membership commerce | Institutional finance and student accounts |
| Governance | Organizational information | University governance and administrative workflows |
| Analytics | Commercial and training indicators | Academic, financial and institutional intelligence |

### Competitive strengths worth studying

1. Unified product discovery.
2. Clear product categories.
3. Multiple training formats.
4. Membership-based retention.
5. Professional credential verification.
6. Corporate training.
7. Educational content marketing.
8. Searchable educational resources.
9. Professional networking.
10. Partnership and affiliate channels.

### SIU differentiation opportunities

1. Integrate institutional admissions with commercial enrollment.
2. Integrate academic records with LMS activity.
3. Provide academic transcripts alongside professional certificates.
4. Support complete academic administration.
5. Integrate research and publishing with faculty and student activities.
6. Build an institutional library.
7. Support employer partnerships and graduate outcomes.
8. Provide comprehensive financial and academic reporting.
9. Support local payment methods.
10. Offer a unified identity across the entire institution.

---

# PART XI — PARALLEL ENGINEERING PROGRAMME

## 25. Workstream organization

The existing TEC-01–TEC-07 workstream convention should be retained and mapped to the following functional responsibilities.

| Workstream | Responsibility | Primary deliverables |
|---|---|---|
| TEC-01 | Architecture and infrastructure | Architecture, environments, CI/CD, engineering standards |
| TEC-02 | Public website and branding | Website, navigation, design system, CMS |
| TEC-03 | Catalogue and commerce | Products, checkout, orders, payments |
| TEC-04 | Student portal and identity | Accounts, admissions, student records |
| TEC-05 | LMS and assessment | Courses, lessons, examinations, grading |
| TEC-06 | University management | Academic administration, finance, HR, institutional operations |
| TEC-07 | Quality, security and integration | Testing, security, accessibility, observability, integration |

Cross-cutting capabilities:

- Research and publishing.
- Credentials.
- Membership.
- Enterprise training.
- Analytics.
- Support and communications.

These capabilities must be assigned to responsible modules rather than allowed to become unowned development areas.

## 26. Parallel engineering rules

1. Maintain one canonical requirements register.
2. Maintain one architecture decision register.
3. Assign clear ownership for each module.
4. Define API and data contracts before integrating parallel work.
5. Avoid multiple workstreams editing the same critical files without coordination.
6. Use isolated branches.
7. Require automated tests before merging.
8. Require security checks for sensitive modules.
9. Maintain integration builds.
10. Track unfinished, partially implemented and blocked modules.
11. Record technical debt.
12. Verify repository changes and remote synchronization.

No module may be marked complete based only on a development claim.

---

# PART XII — IMPLEMENTATION ROADMAP

## 27. Delivery phases

### Phase 0 — Foundation

Deliverables:

- Repository structure.
- Engineering documentation.
- Architecture decisions.
- Development environment.
- Base application.
- CI pipeline.
- Database configuration.
- Authentication foundation.
- Design system.
- Initial test infrastructure.

Exit criteria: Clean reproducible development environment and successful automated build.

### Phase 1 — Revenue-generating public platform

Deliverables:

- Institutional homepage.
- About and contact pages.
- Programme catalogue.
- Digital marketplace.
- Product details.
- User registration.
- Checkout.
- Order management.
- Payment-provider integration.
- Basic CMS.
- Basic analytics.

Exit criteria: A visitor can discover, purchase and receive an eligible digital product through a fully tested transaction.

### Phase 2 — Learning and credentials

Deliverables:

- Learner dashboard.
- Course authoring.
- Course delivery.
- Assessments.
- Progress tracking.
- Instructor tools.
- Credential issuance.
- Credential verification.

Exit criteria: A learner can complete a course, meet assessment requirements and receive a verifiable credential.

### Phase 3 — University administration

Deliverables:

- Admissions.
- Student registry.
- Faculties and departments.
- Academic programmes.
- Academic calendar.
- Course registration.
- Timetable.
- Attendance.
- Examinations.
- Results.
- Transcripts.
- Student finance.

Exit criteria: Complete tested student and academic administration workflows.

### Phase 4 — Institutional expansion

Deliverables:

- Research management.
- Publishing.
- Library.
- Membership.
- Alumni.
- Enterprise training.
- Events.
- Partnerships.
- Staff administration.
- Institutional analytics.

Exit criteria: All institutional domains are integrated with the identity, academic and financial systems.

### Phase 5 — Optimization and expansion

Deliverables:

- Advanced analytics.
- Automation.
- Advanced learning features.
- Mobile applications where justified.
- Expanded integrations.
- Advanced assessment integrity.
- Performance optimization.
- Disaster recovery improvements.

Exit criteria: Operationally reliable and independently tested platform.

---

# PART XIII — ZERO-BUDGET DEVELOPMENT POLICY

## 28. Financial sustainability

The initial build must prioritize open-source technologies and available free development infrastructure.

Avoid unnecessary paid subscriptions, duplicated infrastructure and premature microservices.

Potential early revenue products:

1. E-books.
2. Downloadable templates.
3. Short professional courses.
4. Self-paced training.
5. Professional development packages.
6. Workshops.
7. Digital learning bundles.
8. Enterprise training when commercially viable.

Revenue must be reinvested according to a documented institutional development and operating budget.

Do not make the platform dependent on paid integrations before the business model can sustain them.

---

# PART XIV — GOVERNANCE AND DELIVERY CONTROL

## 29. Definition of done

A feature is complete only when:

- Its requirements are documented.
- Its interface is implemented.
- Its backend behavior works.
- Its data is correctly persisted.
- Its authorization rules are tested.
- Its error cases are handled.
- Its automated tests pass.
- Its documentation is updated.
- Its integration is verified.
- Its deployment behavior is checked.

## 30. Required project registers

The repository should maintain:

| Register | Purpose |
|---|---|
| requirements-register.md | Complete functional requirements |
| page-inventory.md | URL-by-URL website inventory |
| module-register.md | Module implementation status |
| traceability-matrix.md | Requirement-to-test relationships |
| architecture-decisions.md | Architectural decisions |
| api-contracts.md | Integration contracts |
| security-register.md | Security findings |
| risk-register.md | Project risks |
| technical-debt.md | Outstanding technical debt |
| test-register.md | Test coverage and outcomes |
| release-register.md | Release history |

Every entry must have an owner, status and evidence where applicable.

---

# PART XV — OUTSTANDING DECISIONS AND ACCEPTANCE GATES

## 31. Decisions requiring institutional confirmation

The following are intentionally not invented:

1. SIU's legally registered institutional identity and operating status.
2. Approved programmes and qualification levels.
3. Relevant regulatory approvals and accreditation.
4. Official institutional address and contact details.
5. Academic governance and grading policies.
6. Tuition and product pricing.
7. Refund and cancellation rules.
8. Payment provider and merchant arrangements.
9. Official branding assets and brand guidelines.
10. Academic calendar and operational policies.
11. Staff responsibilities and approval authorities.
12. Data retention and privacy policies.

These are governance inputs. Development can establish configurable structures without publishing unverified institutional claims.

---

# PART XVI — FINAL PRODUCT ACCEPTANCE

## 32. Master acceptance conditions

The SIU platform shall be considered ready for institutional production only when:

1. The public website works across supported devices.
2. The complete public page inventory is accounted for.
3. Public content is editable by authorized personnel.
4. User identities and roles are secure.
5. Admissions workflows are operational.
6. Student records are protected and accurate.
7. LMS workflows are operational.
8. Assessment and grading are reliable.
9. Commerce and payment reconciliation work.
10. Credentials are securely issued and verifiable.
11. Financial records are auditable.
12. Institutional administration is operational.
13. Security and accessibility testing is completed.
14. Backups and restoration are verified.
15. Critical user journeys pass end-to-end testing.
16. Documentation and operational procedures are available.
17. Production deployment is independently verified.
18. Institutional and regulatory requirements are satisfied.

**Final product objective:** One integrated, secure, extensible and financially sustainable digital university ecosystem for Software Innovations University.

**Document status:** Baseline specification ready for requirements decomposition, architecture implementation and parallel engineering execution. It is not evidence that any feature has already been built or deployed.
