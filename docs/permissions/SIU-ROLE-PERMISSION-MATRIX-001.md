# SIU Role and Permission Matrix
**Status:** Proposed baseline; roles are composable and permissions object-scoped.

## Roles
PublicVisitor; Applicant; Learner/Student; Instructor; Marker/Examiner; AdmissionsOfficer; Registrar; AcademicAdmin/ProgrammeLead; ContentAuthor/Editor/Publisher; CommerceOperator; FinanceOfficer; Member; EnterpriseManager; PartnerManager; SupportAgent; Analyst; InstitutionalAdmin; SecurityOfficer; PrivacyOfficer; Auditor; PlatformEngineer/SRE; ServiceIdentity.

## Authorization decision
Every request must validate: active identity; permission; object ownership/assignment; organization/tenant boundary; record state; purpose and data classification; separation-of-duties restrictions.

## High-risk capability matrix
| Capability | User | Domain operator | Approver | Finance | Security/privacy | Auditor |
|---|---|---|---|---|---|---|
| View own application/record | Own | Assigned | Scoped | No by default | Case basis | Evidence only |
| Decide admission | No | Review/recommend | Authorized | No | No | Read |
| Change official grade | No | Mark assigned | Moderate/approve | No | No | Read |
| Issue/revoke credential | No | Recommend | Authorized issuer | No | Audit | Read |
| Refund | Request | No | Approve threshold | Execute/reconcile | No | Read |
| Change role grants | No | No | No | No | Security admin | Read |
| Export personal data | Own request | No | Controlled | No | Privacy workflow | Evidence |
| View enterprise learners | Own only | No | No | No | No | Approved aggregate |
| Publish content | No | Draft/review | Publisher | No | No | Read |
| Deploy production | No | No | Release approver | No | Security gate | Evidence |

## Separation of duties
No self-approval for admissions decisions, refunds, credential revocation, privileged policy changes or production releases. Grade author/marker and moderator must be distinct where policy requires. Until refund thresholds are ratified, dual approval applies. Privileged grants require expiry and periodic review. Break-glass access is time-limited, logged and reviewed.

## Acceptance tests
Cross-user ID substitution is denied; learners cannot read other learner records; enterprise managers cannot cross tenants; service identities have narrow scopes; revoked accounts lose sessions per policy; privileged actions produce actor/purpose/target/time/outcome audit evidence.
