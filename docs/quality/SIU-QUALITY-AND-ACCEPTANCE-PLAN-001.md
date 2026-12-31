# SIU Quality Assurance and Production Acceptance Baseline

## Security
Threat-model identity, admissions documents, academic records, exams, payments, credentials and enterprise isolation. Enforce server-side object authorization; secure password hashing, CSRF, XSS protection, validation, escaping and secure headers. Rate-limit login/recovery/verification. Scan dependencies and secrets in CI. Validate uploads and isolate private files. Verify webhook signatures, timestamps and replay protection. Never store raw card data. Audit sensitive actions without logging secrets. Test backup encryption and restoration.

## Privacy and governance
Define purpose, lawful basis, owner, retention and deletion/archive policy per data class. Minimize public credential output. Require opt-in for directory and marketing communications. Define access/export/correction and incident workflows. Validate Ugandan legal obligations and other operating jurisdictions with qualified counsel; this is not a legal determination.

## Accessibility
Target WCAG 2.2 AA: keyboard access and visible focus; semantic landmarks/headings/labels; associated errors; contrast and non-colour status cues; screen-reader announcements; captions/transcripts where required; zoom/reflow and touch-target checks; manual assistive-technology review in addition to automated scans.

## Performance and reliability
Set budgets only after baseline measurement. Measure Core Web Vitals on representative devices/networks. Load-test catalogue, auth, course access, checkout and reporting. Profile queries and prevent N+1. Approve availability, RPO and RTO targets. Monitor errors, latency, queues, failed jobs, reconciliation and backups. Test graceful degradation when providers fail.

## Critical end-to-end journeys
1. Visitor discovers programme → applies → admissions decision → student record → enrolment.
2. Learner discovers free course → enrols without payment → learns → progress persists.
3. Learner purchases paid product → server-side payment verification → order fulfilled → access granted.
4. Learner completes assessment → grade moderated → credential issued → public verification.
5. Instructor applies → approved → course draft → reviewed → published → teaches.
6. Enterprise enquiry → proposal/agreement → seats assigned → employees learn → authorized aggregate report.
7. Member joins → benefit entitlement → redemption → expiry/cancellation.
8. Subscription renews, fails, retries and cancels with correct entitlement state.

## Release acceptance
No unresolved critical security defect; high-risk defects have owner/mitigation and approved exception; critical journeys pass; cross-user/tenant denial tests pass; payment lifecycle and reconciliation pass in sandbox/test harness; restore demonstrated; WCAG 2.2 AA audit completed with exceptions documented; performance meets approved deployment budgets; monitoring, incident, rollback and support runbooks exist; institutional/regulatory claims are verified before publication.
