# SIU Integrated Platform Architecture
**Status:** Proposed baseline; not implemented or deployed. **Version:** 0.1

## Principles
Modular monolith first; explicit domain boundaries; API-first contracts; least privilege; evidence-led delivery; configurable governance; open standards and cost discipline; accessibility; observability and recoverability.

## Domains
Public experience (website/CMS); identity/access; admissions and student registry; academic management; LMS; assessment; credentials; commerce and finance; staff/instructors; membership/community; partnerships; events; library/resources; research/repository; notifications; support; analytics; administration; integrations; security and platform operations.

## Logical shape
Browser/mobile → web application → API/application layer → bounded domain modules → relational persistence, object storage and background jobs → external provider adapters.

## Conceptual entities
User, Role, Permission, Applicant, Student, Staff, Programme, Course, CourseOffering, Cohort, Enrolment, LearningResource, Lesson, Progress, Assessment, Attempt, Grade, Credential, Product, Order, Payment, Refund, Invoice, Partner, Membership, Event, SupportCase and AuditEvent. Conceptual only; schemas require domain and privacy review.

## Cross-cutting controls
Central authorization; audit trails; versioned contracts; data classification and retention; encryption; rate limits; safe file handling; monitoring; backups and tested restoration; accessibility; localization; incident response.

## Architecture gates
Technology stack, hosting, database, identity provider, payment provider and deployment target remain unselected until approved ADRs.
