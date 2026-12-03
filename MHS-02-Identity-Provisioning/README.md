# MHS-02 — Employee Identity Provisioning

**Date initiated:** November 28, 2026

**Status:** In Progress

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

The dry run did not create additional employee accounts. Automated workforce provisioning and employee authentication testing are not yet recorded as completed.

## Security Findings and Remediation

| Finding or risk | Assessment | Treatment |
|---|---|---|
| Initial provisioning failure | Operational issue | Corrected while preserving domain password controls |
| Duplicate workforce identities | Potential identity integrity risk | Reconciliation and duplicate detection performed |
| Incorrect departmental OU placement | Potential access governance risk | Departmental OU paths validated |
| Unintended changes during automation | Potential operational risk | Dry-run testing performed before workforce provisioning |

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

## Lessons Learned

Provisioning failures should be investigated without weakening security policies. Validating source records, reconciling existing identities and checking OU destinations before executing automation reduces the risk of duplicate accounts and incorrect placement.

## Next Milestone — Phase B9

- Execute automated workforce provisioning after reviewing the dry-run results.
- Verify created accounts, identity attributes, OU placement and baseline membership.
- Test authentication and mandatory password changes as appropriate.
- Record evidence and reconcile results against the approved roster.

Departmental security groups, role-based access control and employee lifecycle procedures remain future activities.

## Scope

All identities and business operations are fictional. All implementation is performed within personally owned and authorized lab infrastructure.
