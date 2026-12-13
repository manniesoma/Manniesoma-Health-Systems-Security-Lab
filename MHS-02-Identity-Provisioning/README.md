# MHS-02 — Employee Identity Provisioning

**Date initiated:** November 28, 2026

**Status:** Completed through Phase B9 — governance follow-ups remain open

**Last updated:** December 12, 2026

## Objective

Implement secure employee identity provisioning within a simulated healthcare enterprise using Active Directory and PowerShell.

## Business Scenario

Manniesoma Health Systems requires a standardized onboarding process that supports unique workforce identities, least privilege, departmental organization and documented access approvals.

## Tools

- Windows Server 2025
- Active Directory Domain Services
- PowerShell
- Active Directory Users and Computers

## Simulated Access Request

| Attribute | Value |
|---|---|
| Request ID | MHS-IAM-001 |
| Employee | Sarah Mitchell |
| Employee ID | MHS-1001 |
| Department | Clinical |
| Position | Registered Nurse |
| Account Type | Standard User |
| Privileged Access | Not Authorized |

## Provisioning Workflow

1. Review the simulated onboarding request.
2. Collect the required identity attributes.
3. Establish a unique temporary password.
4. Provision the account in the appropriate departmental OU.
5. Verify identity attributes and group membership.
6. Verify mandatory password change.
7. Test employee authentication.
8. Document access and provisioning evidence.

## Security Principles

- Least privilege
- Unique workforce identities
- Secure credential handling
- Identity accountability
- Departmental access separation
- Authorization before access provisioning

## Implementation Progress — Through Phase B8

**Last updated:** December 3, 2026

| Activity | Result |
|---|---|
| Domain password policy audit | Completed |
| Initial employee provisioning | Initial failure corrected without weakening password requirements |
| Sarah Mitchell identity verification | Identity attributes and mandatory password change verified |
| Baseline group membership | Verified |
| HR roster validation | Eight fictional employee records validated |
| Identity reconciliation | Existing identity and duplicate checks performed |
| Departmental OU validation | Completed |
| PowerShell provisioning automation | Script developed; dry-run successful |

The Phase B8 dry run did not create additional employee accounts. Phase B9 subsequently executed the approved roster.

## Implementation Progress — Phase B9

| Activity | Verified outcome |
|---|---|
| Script and roster inspection | Original files preserved; pre-execution dry run passed |
| Automated provisioning | 8 new identities created; 8 successful audit records; 0 reported failures |
| Duplicate prevention | Repeat dry run rejected first existing identity before account creation |
| Workforce verification | 9 enabled identities, MHS-1001 through MHS-1009; departmental OU placement verified |
| Baseline group assignment | 7 new regular employees added to GG_Standard_Users; existing student01 membership preserved |
| Credential controls | All 9 accounts required password change before authentication testing; no password-never-expires or cannot-change-password flags |
| Workstation trust | WIN11-CLIENT01 domain membership and secure channel verified |
| Authentication | James Carter completed first-logon password change and authenticated; standard group present in session token |
| Reconciliation | 8 CSV identities each matched one AD record with matching department/title and enabled status; Sarah verified separately |

```mermaid
flowchart LR
    HR[Simulated HR CSV] --> V[Validate roster and OUs]
    V --> D[Duplicate checks]
    D --> P[PowerShell provisioning]
    P --> AD[Active Directory]
    P --> L[CSV audit log]
    AD --> G[Baseline group assignment]
    G --> W[Windows 11 logon test]
    AD --> R[Workforce reconciliation]
    HR --> R
```

The original provisioning script uses an explicit Apply switch, secure interactive password input, disabled-first account creation, mandatory password change and transaction logging. The script was not modified. Group assignment was performed separately with a WhatIf preview.

## Security Findings and Remediation

| Finding or risk | Assessment | Treatment |
|---|---|---|
| Initial provisioning failure | Operational issue | Corrected while preserving domain password controls |
| Duplicate workforce identities | Potential identity integrity risk | Reconciliation and duplicate detection performed |
| Incorrect departmental OU placement | Potential access governance risk | Departmental OU paths validated |
| Unintended changes during automation | Potential operational risk | Dry-run testing performed before workforce provisioning |

| Missing explicit baseline assignment in script | Access provisioning gap | Seven regular employees assigned separately; script enhancement planned |
| Sarah's custom group membership | Access review required | Account preserved; evaluate in MHS-03 |
| Contractor access | Approval pending | Sophia remains enabled with default Domain Users membership; custom access withheld; review expiry and resource access |
| Group description absent | Governance documentation gap | Review in MHS-03 |
| Effective resource permissions | Not established by membership alone | Positive and negative authorization tests planned for MHS-03 |
| Partial provisioning after failure | Operational risk | Script halts on failure; recovery workflow not tested |
| Workstation VirtIO serial driver | Code 52 signature/load failure | Signed driver installed; device OK; clipboard transfer and service restart persistence verified; Balloon driver final health unverified |

These are educational assessments, not formal compliance findings.

## Skills Demonstrated

- Active Directory identity administration
- PowerShell scripting and CSV-based workforce provisioning
- Password policy enforcement
- Identity reconciliation and duplicate detection
- Organizational unit validation
- Least-privilege verification
- Controlled automation testing and change documentation

## Implementation Evidence

### 01 — Domain password policy audit

![Domain password policy audit](screenshots/01-domain-password-policy-audit.png)

### 02 — Initial provisioning failure

![Initial provisioning failure](screenshots/02-initial-provisioning-failure.png)

### 03 — Corrective provisioning and identity verification

![Corrective provisioning and identity verification](screenshots/03-sarah-corrective-provisioning-verified.png)

### 04 — Baseline group membership

![Baseline group membership](screenshots/04-sarah-baseline-group-membership.png)

### 05 — Simulated HR employee roster

![Simulated HR employee roster](screenshots/05-hr-employee-csv-roster.png)

### 06 — Roster import validation

![Roster import validation](screenshots/06-employee-roster-import-validation.png)

### 07 — Existing identity reconciliation

![Existing identity reconciliation](screenshots/07-existing-identity-reconciliation.png)

### 08 — Departmental OU validation

![Departmental OU validation](screenshots/08-departmental-ou-validation.png)

### 09 — PowerShell provisioning script

![PowerShell provisioning script](screenshots/09-powershell-provisioning-script.png)

### 10 — Provisioning dry-run success

![Provisioning dry-run success](screenshots/10-provisioning-dry-run-success.png)

## Phase B9 Evidence

### 11 — Provisioning file verification

![provisioning file verification](screenshots/11-provisioning-file-verification.png)

### 12 — Pre execution dry run

![pre execution dry run](screenshots/12-pre-execution-dry-run.png)

### 13 — Automated workforce provisioning

![automated workforce provisioning](screenshots/13-automated-workforce-provisioning.png)

### 14 — Provisioning audit log verification

![provisioning audit log verification](screenshots/14-provisioning-audit-log-verification.png)

### 15 — Duplicate provisioning prevention

![duplicate provisioning prevention](screenshots/15-duplicate-provisioning-prevention.png)

### 16 — Workforce identity verification

![workforce identity verification](screenshots/16-workforce-identity-verification.png)

### 17 — Departmental ou placement verification

![departmental ou placement verification](screenshots/17-departmental-ou-placement-verification.png)

### 18 — Workforce baseline group audit

![workforce baseline group audit](screenshots/18-workforce-baseline-group-audit.png)

### 19 — Standard users group review

![standard users group review](screenshots/19-standard-users-group-review.png)

### 20 — Baseline membership dry run

![baseline membership dry run](screenshots/20-baseline-membership-dry-run.png)

### 21 — Baseline membership assignment

![baseline membership assignment](screenshots/21-baseline-membership-assignment.png)

### 22 — Workforce password control verification

![workforce password control verification](screenshots/22-workforce-password-control-verification.png)

### 23 — Workstation domain trust verification

![workstation domain trust verification](screenshots/23-workstation-domain-trust-verification.png)

### 24 — First logon password change enforcement

![first logon password change enforcement](screenshots/24-first-logon-password-change-enforcement.png)

### 25 — Employee authentication verification

![employee authentication verification](screenshots/25-employee-authentication-verification.png)

### 26 — Automated workforce reconciliation

![automated workforce reconciliation](screenshots/26-automated-workforce-reconciliation.png)

### 27 — Manual identity reconciliation

![manual identity reconciliation](screenshots/27-manual-identity-reconciliation.png)

## Lessons Learned

Provisioning failures should be investigated without weakening security policies. Validating source records, reconciling existing identities and checking OU destinations before executing automation reduces the risk of duplicate accounts and incorrect placement.

## Next Milestone — MHS-03: Role-Based Access Control

Planned: define an access matrix, document approvals and exceptions, inspect existing group permissions, implement departmental role groups and AGDLP for synthetic file resources, test allowed and denied access using standard accounts, and collect audit evidence. Preserve the existing identities and infrastructure.

Portfolio follow-ups: publish sanitized PowerShell source and sample CSV without secrets; add repeatable tests and structured risk documentation. These artifacts are planned, not claimed as completed.

Authentication was tested with one representative employee only. Full resource-level least privilege and formal compliance have not been established.

## Scope

All identities and business operations are fictional. All implementation is performed within personally owned and authorized lab infrastructure.
