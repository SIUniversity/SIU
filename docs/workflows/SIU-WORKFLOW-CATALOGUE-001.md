# SIU Workflow Catalogue and State Transitions

## Shared rules
State changes occur through named commands, not arbitrary status updates. Every transition defines actor permission, preconditions, side effects, audit and notifications. Invalid transitions return conflict errors. Critical histories are append-only.

## Admissions
```mermaid
stateDiagram-v2
 [*] --> Draft
 Draft --> Submitted: applicant submits
 Submitted --> Screening
 Screening --> UnderReview
 UnderReview --> Offer: approve
 UnderReview --> Rejected: decline
 UnderReview --> Waitlisted
 Offer --> Accepted
 Offer --> Declined
 Accepted --> Matriculated
```
Controls: evidence validation, duplicate detection, reviewer assignment, reasoned decisions, offer deadline and idempotent matriculation.

## Commerce/payment
```mermaid
stateDiagram-v2
 [*] --> Cart
 Cart --> CheckoutPending
 CheckoutPending --> OrderPending
 OrderPending --> Paid: verified provider confirmation
 OrderPending --> Failed
 OrderPending --> Cancelled
 Paid --> RefundPending
 RefundPending --> Refunded
```
Controls: price snapshot, idempotency, signed server-side confirmation, ledger posting and entitlement only after confirmed payment.

## Learning/assessment
```mermaid
stateDiagram-v2
 [*] --> Enrolled
 Enrolled --> InProgress
 InProgress --> Completed: rules met
 Completed --> AssessmentEligible
 AssessmentEligible --> Attempted
 Attempted --> Marking
 Marking --> Moderated
 Moderated --> ResultApproved
 ResultApproved --> Published
```

## Credential
```mermaid
stateDiagram-v2
 [*] --> PendingEvidence
 PendingEvidence --> Eligible
 Eligible --> Approved
 Approved --> Issued
 Issued --> Suspended
 Issued --> Revoked
 Issued --> Expired
```

## Membership
```mermaid
stateDiagram-v2
 [*] --> Application
 Application --> Active: payment/approval
 Active --> Grace: renewal due
 Grace --> Active: payment succeeds
 Grace --> Suspended: grace expires
 Active --> Cancelled
 Active --> Expired
```

## Support
```mermaid
stateDiagram-v2
 [*] --> New
 New --> Triaged
 Triaged --> Assigned
 Assigned --> InProgress
 InProgress --> WaitingCustomer
 WaitingCustomer --> InProgress
 InProgress --> Resolved
 Resolved --> Closed
```

## Cross-module journeys
| Journey | Sequence | Invariant |
|---|---|---|
| Learner purchase | Catalogue → Order → Payment → Entitlement → LMS | paid access follows trusted confirmation |
| Academic admission | Application → Decision → Registry → Enrolment | one matriculation per accepted application |
| Certification | Eligibility → Payment → Learning/Exam → Result → Credential | credential requires approved evidence |
| Live training | Event → Registration → Payment if needed → Attendance → Recording | capacity and recording rights enforced |
| Instructor | Application → Vetting → Agreement → Role → Assignment | no teaching access before approval |
| Partnership | Enquiry → Due diligence → Agreement → Pilot → Active | no provisioning before signed approval |
| Enterprise | Contract → Tenant → Seats → Learning → Aggregate report | strict tenant isolation |
| Membership | Plan → Payment/approval → Entitlement → Renewal/cancel | explicit entitlement end date |
