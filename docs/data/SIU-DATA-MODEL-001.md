# SIU Logical Data Model — Increment 03
**Status:** Proposed logical design, not an implemented schema. PostgreSQL remains proposed pending ADR.

## Principles
- Each module owns writes to its authoritative records; other modules use IDs, contracts and events.
- Use stable UUID/ULID identifiers, UTC timestamps and explicit IANA time zones for schedules.
- Preserve immutable or append-only financial, academic, credential and audit histories.
- Version published programme, course, price, policy and assessment definitions.
- Use transactions for matriculation, payment posting, seat allocation, result approval and credential issuance.
- Store file metadata in the database and binaries in controlled storage; scan uploads.
- Never store raw payment-card details.
- Define classification, lawful purpose, retention and deletion/anonymisation before production.

## Entity ownership
| Domain | Entities | Owner |
|---|---|---|
| Identity | User, Credential, Role, Permission, RoleGrant, Session | MOD-003 |
| Institution | Institution, Campus, Faculty, Department, AcademicCalendar, Policy | MOD-021 |
| Admissions | Application, ApplicationChoice, EvidenceDocument, Review, AdmissionDecision | MOD-004 |
| Registry | StudentRecord, StudentIdentifier, Enrolment, Registration, StatusHistory | MOD-005 |
| Academic | Programme, ProgrammeVersion, CourseUnit, CourseOffering, Pathway, Prerequisite | MOD-006 |
| Learning | LearningCourse, CourseModule, Lesson, LearningActivity, LearningAttempt, ProgressRecord | MOD-007 |
| Assessment | Assessment, Question, ExamSession, Attempt, Submission, Rubric, Mark, GradeDecision | MOD-008 |
| Credentials | Credential, Issuer, Holder, Evidence, CredentialStatus, VerificationEvent | MOD-009 |
| Commerce | Product, Price, Cart, Order, OrderItem, Subscription, Entitlement | MOD-010 |
| Finance | PaymentIntent, ProviderTransaction, Invoice, Refund, LedgerEntry, ReconciliationBatch | MOD-011 |
| Instructor | InstructorProfile, VettingReview, Agreement, TeachingAssignment | MOD-012 |
| Membership | Membership, MembershipPlan, Benefit, Redemption, ProfileVisibility | MOD-013 |
| Enterprise | Organization, Partnership, Agreement, EnterpriseAccount, Team, Seat, TrainingPlan | MOD-014 |
| Events | Event, Session, Registration, Attendance, Recording | MOD-015 |
| Library | Resource, Collection, ResourceVersion, Licence, AccessRule, DownloadRecord | MOD-016 |
| Research | ResearchProject, ResearchOutput, Manuscript, Review, Publication, Dataset | MOD-017 |
| Communications | Notification, Template, DeliveryAttempt, Preference, Consent | MOD-018 |
| Support | SupportTicket, TicketMessage, Assignment, SLAClock, Attachment | MOD-019 |
| Analytics | MetricDefinition, DataMartSnapshot, Report, Dashboard, ExportJob | MOD-020 |
| Governance | AuditEvent, SecurityIncident, DataSubjectRequest, RetentionPolicy, AccessReview | MOD-023 |
| Platform | Environment, Deployment, BuildArtifact, Release, BackupRun, RestoreTest | MOD-024 |

## Principal relationships
```mermaid
erDiagram
 USER ||--o{ ROLE_GRANT : receives
 USER ||--o{ APPLICATION : submits
 APPLICATION ||--o{ EVIDENCE_DOCUMENT : supplies
 APPLICATION ||--o| ADMISSION_DECISION : receives
 STUDENT_RECORD ||--o{ ENROLMENT : has
 PROGRAMME ||--o{ PROGRAMME_VERSION : versions
 PROGRAMME_VERSION ||--o{ COURSE_UNIT : includes
 COURSE_UNIT ||--o{ COURSE_OFFERING : offered_as
 LEARNING_COURSE ||--o{ LESSON : contains
 ASSESSMENT ||--o{ ATTEMPT : receives
 ATTEMPT ||--o{ SUBMISSION : produces
 SUBMISSION ||--o{ MARK : receives
 STUDENT_RECORD ||--o{ CREDENTIAL : earns
 ORDER ||--o{ ORDER_ITEM : contains
 ORDER ||--o{ PAYMENT_INTENT : paid_by
 PAYMENT_INTENT ||--o{ PROVIDER_TRANSACTION : maps_to
 SUBSCRIPTION ||--o{ ENTITLEMENT : grants
 ORGANIZATION ||--o{ ENTERPRISE_ACCOUNT : owns
 ENTERPRISE_ACCOUNT ||--o{ SEAT : allocates
 EVENT ||--o{ SESSION : contains
 EVENT ||--o{ REGISTRATION : receives
 RESEARCH_PROJECT ||--o{ RESEARCH_OUTPUT : produces
 SUPPORT_TICKET ||--o{ TICKET_MESSAGE : contains
```

## Integrity and open decisions
Enforce uniqueness for student number, credential public ID, provider transaction reference and scoped idempotency keys. Use check constraints for non-negative amounts, date ranges and seat limits. Prevent deletion of referenced financial/academic history. Use row locking or optimistic concurrency for capacity and benefit inventory. Enterprise records require tenant-scoped authorization. Database version, tenancy model, storage, retention, search and audit immutability remain open ADRs.
