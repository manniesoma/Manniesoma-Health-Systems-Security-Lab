# MHS-03 — Role-Based Access Control (RBAC)

**Lab:** Manniesoma Health Systems (fictional healthcare enterprise)  
**Last verified:** December 17, 2026  
**Status:** Phase C3 completed; module remains in progress

## Objective and scope

Build and validate a least-privilege Active Directory authorization model in the personally owned `cyberlab.test` lab. All workforce identities and clinical examples are simulated. This lab documents **group membership and nesting**, not yet effective file-level authorization.

## Tools and environment

- Proxmox VE, Windows Server 2025 domain controller (MHS-DC01), Active Directory, PowerShell.
- Windows 11 client and Wazuh are available for future authorization and audit testing.
- Domain: `cyberlab.test`. Global and domain-local groups were created in `OU=SecurityGroups,OU=Manniesoma,DC=cyberlab,DC=test`.

## Verified Phase C3 outcomes

| Item | Verified result |
|---|---|
| Existing workforce identities | 9 (`MHS-1001` through `MHS-1009`) |
| New departmental global security groups | 9 (`GG_MHS_*`) |
| New resource-oriented domain-local groups | 9 (`DL_MHS_*`) |
| Workforce departmental role assignments | 9 |
| Nested global-to-domain-local relationships | 9 |
| Dedicated administrative identity objects | 2, both **disabled** |
| Automated RBAC membership assertions | **9 passed / 0 failed** |
| Resource-level allow/deny tests | **Not performed** |

## AGDLP design

```mermaid
flowchart LR
  A[Workforce accounts] --> G[GG_MHS departmental groups]
  G --> DL[DL_MHS resource groups]
  DL -. Future ACL assignment .-> P[Synthetic SMB and NTFS resources]
```

The `RW` and `RO` group suffixes express *intended* access tiers. Neither suffix nor nesting alone grants or proves file access. Existing CyberLab groups (`GG_Standard_Users`, `GG_IT_Admins`, `GG_Security_Analysts`) were retained.

## Identity governance findings and open risks

| Item | Finding | Follow-up |
|---|---|---|
| Sarah Mitchell (`MHS-1001`) | Clinical group assigned; existing `GG_Standard_Users` membership still absent | Review baseline policy and approve any correction |
| Sophia Hayes (`MHS-1009`) | Contractor global role assigned and nested in contractor domain-local group; account previously observed enabled without an expiry date or manager | Keep contractor resource permissions withheld; review sponsor, expiration and approval; disable account if authorization cannot be established |
| Existing standard users group | Missing description; contains seven workforce users plus `student01` | Document purpose and reconcile access |
| Privileged accounts | `adm.daniel.brooks` and `adm.olivia.bennett` exist but are disabled | Establish approved duties and credentials before enabling; no domain admin assignment claimed |
| File resource authorization | Domain controller contained standard ADMIN$, C$, IPC$, NETLOGON and SYSVOL shares; no MHS departmental share was verified | Create synthetic resource shares on an appropriate member server, inspect NTFS/share ACLs, test authorized and unauthorized access |
| SYSVOL | Share-level entries include broad principals; effective rights depend on NTFS and other controls | Audit carefully; do not modify domain SYSVOL/NETLOGON permissions for this exercise |

These are provisional learning-lab findings, not compliance certification or a verified enterprise audit. A group-membership PASS is **not** proof of effective access restriction.

## Verification and evidence

The screenshots below use the **exact filenames currently committed** to GitHub, including legacy `.webp.png` filenames. They are linked as stored; filename cleanup can be performed separately without breaking links.

<details><summary>Domain baseline — 01-ad-domain-baseline-verification.png</summary>

![Domain baseline](Screenshots/01-ad-domain-baseline-verification.png)

</details>

<details><summary>Workforce inventory — 02-workforce-identity-inventory.png</summary>

![Workforce inventory](Screenshots/02-workforce-identity-inventory.png)

</details>

<details><summary>AD security groups — 03-ad-security-group-inventory.webp.png</summary>

![AD security groups](Screenshots/03-ad-security-group-inventory.webp.png)

</details>

<details><summary>Security group inventory (continued) — 03b-ad-security-group-inventory-continued.webp.png</summary>

![Security group inventory (continued)](Screenshots/03b-ad-security-group-inventory-continued.webp.png)

</details>

<details><summary>Standard users group review — 04-standard-users-group-assessment.webp.png</summary>

![Standard users group review](Screenshots/04-standard-users-group-assessment.webp.png)

</details>

<details><summary>Workforce membership audit — 05-workforce-group-membership-audit.webp.png</summary>

![Workforce membership audit](Screenshots/05-workforce-group-membership-audit.webp.png)

</details>

<details><summary>Custom group membership audit — 06-custom-security-group-membership-audit.webp.png</summary>

![Custom group membership audit](Screenshots/06-custom-security-group-membership-audit.webp.png)

</details>

<details><summary>Contractor identity controls — 07-contractor-identity-control-assessment.webp.png</summary>

![Contractor identity controls](Screenshots/07-contractor-identity-control-assessment.webp.png)

</details>

<details><summary>Sarah baseline review — 08-sarah-baseline-access-review.webp.png</summary>

![Sarah baseline review](Screenshots/08-sarah-baseline-access-review.webp.png)

</details>

<details><summary>Consolidated authorization audit — 09-workforce-authorization-group-audit.png</summary>

![Consolidated authorization audit](Screenshots/09-workforce-authorization-group-audit.png)

</details>

<details><summary>SMB share inventory — 10-smb-resource-inventory.png</summary>

![SMB share inventory](Screenshots/10-smb-resource-inventory.png)

</details>

<details><summary>SMB share-level permission baseline — 11-smb-share-permission-baseline.png</summary>

![SMB share-level permission baseline](Screenshots/11-smb-share-permission-baseline.png)

</details>

<details><summary>Organizational unit inventory — 12-organizational-unit-inventory.png</summary>

![Organizational unit inventory](Screenshots/12-organizational-unit-inventory.png)

</details>

<details><summary>Workforce titles and departments — 13-workforce-role-definition.png</summary>

![Workforce titles and departments](Screenshots/13-workforce-role-definition.png)

</details>

<details><summary>Existing custom group locations — 14-existing-security-group-locations.png</summary>

![Existing custom group locations](Screenshots/14-existing-security-group-locations.png)

</details>

<details><summary>Privileged account OU baseline — 15-privileged-account-inventory.png</summary>

![Privileged account OU baseline](Screenshots/15-privileged-account-inventory.png)

</details>

<details><summary>Nine new global groups — 16-departmental-security-groups.png</summary>

![Nine new global groups](Screenshots/16-departmental-security-groups.png)

</details>

<details><summary>Nine workforce role assignments — 17-workforce-role-memberships.png</summary>

![Nine workforce role assignments](Screenshots/17-workforce-role-memberships.png)

</details>

<details><summary>Nine domain-local groups — 18-domain-local-resource-groups.png</summary>

![Nine domain-local groups](Screenshots/18-domain-local-resource-groups.png)

</details>

<details><summary>Nine AGDLP nesting relationships — 19-agdlp-group-nesting.png</summary>

![Nine AGDLP nesting relationships](Screenshots/19-agdlp-group-nesting.png)

</details>

<details><summary>Two disabled administrative identities — 20-privileged-identity-separation.png</summary>

![Two disabled administrative identities](Screenshots/20-privileged-identity-separation.png)

</details>

<details><summary>RBAC membership validation: 9/9 passed — 21-automated-rbac-validation.png</summary>

![RBAC membership validation: 9/9 passed](Screenshots/21-automated-rbac-validation.png)

</details>

## Supplemental implementation evidence

- [Automated RBAC Validation 2.png](Screenshots/Automated%20RBAC%20Validation%202.png)
- [Automated RBAC Validation.png](Screenshots/Automated%20RBAC%20Validation.png)
- [Group Nesting Config Code.png](Screenshots/Group%20Nesting%20Config%20Code.png)
- [RoleMap Automation.png](Screenshots/RoleMap%20Automation.png)
- [Security Group Automation Creation.png](Screenshots/Security%20Group%20Automation%20Creation.png)
- [Security Group Creation.png](Screenshots/Security%20Group%20Creation.png)

## Remaining work before marking MHS-03 complete

- Document simulated resource owners, approval decisions, and an access matrix aligned to actual shares.
- Configure synthetic departmental resources and domain-local group ACLs using least privilege.
- Perform positive and negative authorization tests from ordinary user sessions; record access denied results.
- Record group-change audit events and verify monitoring in Wazuh where feasible.
- Remediate or formally document Sarah's baseline exception, Sophia's pending authorization and group descriptions.
- Publish sanitized PowerShell scripts, sample data and repeatable assertions with no real passwords or secrets.

## Documentation notes

Screenshot evidence records lab results as of December 17, 2026. All names and organizations in this lab are fictional. No real patient data or third-party systems were used.
