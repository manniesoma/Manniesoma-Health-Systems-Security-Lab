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

## Current Progress

The organizational structure and enterprise login suffix have been established.

Initial employee provisioning and group membership verification are the current implementation milestone. Final results will be recorded after verification.

## Upcoming Activities

- Provision remaining workforce identities.
- Create departmental security groups.
- Implement role-based access control.
- Test employee authentication.
- Document employee lifecycle procedures.
