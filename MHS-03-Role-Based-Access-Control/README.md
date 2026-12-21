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

---

## Progress update — December 20, 2026 (Phases C4–C5.3)

**Current status:** Phases C3, C4 and C5.1–C5.3 completed to the scopes described below. **MHS-03 remains in progress; next checkpoint is C6.1 Security Auditing.**

> **Progress supersedes historical checkpoint statements above.** Earlier C3 findings and the original December 17 evidence remain preserved as a point-in-time record. The newly implemented file resources and remediations are documented here; earlier statements that file access tests were not performed or Sarah's baseline membership is missing no longer describe the current state.

### C4 — Resource permissions and authorization

Eight synthetic departmental resource folders and SMB shares were configured on domain-joined **Windows 11 Pro VM 104 (MHS-CL01 / WIN11-CLIENT01)**, using `C:\MHS-Resources`. This is a **simulation**, not a production Windows file server. Existing AD groups were reused; contractor resource access was withheld pending approval.

| Department / SMB share | Domain-local security group | Intended SMB access | Intended NTFS access |
|---|---|---|---|
| Billing / `MHS-Billing` | `DL_MHS_Billing_RW` | Change | Modify |
| Clinical / `MHS-Clinical` | `DL_MHS_Clinical_RW` | Change | Modify |
| Compliance / `MHS-Compliance` | `DL_MHS_Compliance_RO` | Read | Read & Execute |
| HR / `MHS-HR` | `DL_MHS_HR_RW` | Change | Modify |
| InfoSec / `MHS-InfoSec` | `DL_MHS_InfoSec_RW` | Change | Modify |
| IT / `MHS-IT` | `DL_MHS_IT_RW` | Change | Modify |
| Pharmacy / `MHS-Pharmacy` | `DL_MHS_Pharmacy_RW` | Change | Modify |
| Physicians / `MHS-Physicians` | `DL_MHS_Physicians_RW` | Change | Modify |

SMB share validation confirmed encryption enabled on all eight shares, intended departmental share permissions, and administrative full access. A targeted NTFS audit found **zero unexpected ACE principals** on the eight departmental folders and their synthetic test files. These scripted checks do **not** prove that all conceivable effective permissions or inherited external entitlements have been audited.

| Validated check | Result |
|---|---:|
| Departmental synthetic folders/test files present | 8/8 |
| Intended NTFS ACEs present | 8/8 |
| SMB share permission/encryption assertions | 8/8 |
| Targeted unexpected-principal ACE audit | 8/8 |
| Sarah Mitchell (Clinical): read, write, and denied HR read/write | 4/4 |
| David Foster (Compliance): allowed read, denied write, and denied Clinical read | 3/3 |
| **C4 configuration and authorization assertions (excluding resource-presence checks)** | **31/31 PASS** |

Clinical and Compliance access tests ran under **ordinary domain user sessions**, using SMB UNC paths against the Windows 11 lab machine. These demonstrate representative **positive and negative authorization** only; remote SMB reachability, comprehensive workforce coverage, and all possible ACL rights remain untested.

### C5 — Identity governance findings and response

| Control | Observed result | Remaining qualification |
|---|---|---|
| **C5.1 — Sarah Mitchell** | Membership in `GG_Standard_Users` added and verified (`True / PASS`) | A fresh user sign-in and the group's full direct entitlement/GPO review remain outside this test. |
| **C5.2 — Sophia Hayes** | Previously enabled contractor account **disabled** (`Enabled=False`, containment **PASS**); AD description records pending authorization | Sponsor/manager, approved expiration date and authorization are still missing. Previously established sessions were not checked. Keep access withheld until governance requirements are met. |
| **C5.3 — Privileged separation** | `adm.daniel.brooks` and `adm.olivia.bennett` remain **disabled** and separate from their enabled workforce accounts | AD authorization-group inspection showed no unexpected privileged group membership in the reviewed accounts; delegated AD rights and local admin assignments were not exhaustively tested. No privileged role activation is claimed. |

These outcomes support least-privilege and identity governance demonstrations, **not** a healthcare compliance certification or independent audit.

### C4–C5 evidence — committed screenshot paths

The following images are linked using the exact existing GitHub filenames:

| Screenshot | Evidence |
|---|---|
| [22 — Departmental resource creation](Screenshots/22-departmental-resource-creation.png) | Eight synthetic resource folders and test files |
| [23 — NTFS permission validation](Screenshots/23-ntfs-permission-validation.png) | 8/8 intended ACL checks |
| [24 — SMB permission validation](Screenshots/24-smb-permission-validation.png) | 8/8 encrypted share assertions |
| [25 — NTFS least-privilege audit](Screenshots/25-ntfs-least-privilege-audit.png) | 8/8 targeted unexpected ACE checks |
| [26 — Clinical authorization](Screenshots/26-clinical-authorization-testing.png) | Sarah: 4/4 allow/deny assertions |
| [27 — Compliance authorization](Screenshots/27-compliance-authorization-testing.png) | David: 3/3 allow/deny assertions |
| [28 — Baseline remediation](Screenshots/28-baseline-access-remediation.png) | Sarah's standard group membership confirmed |
| [29 — Contractor containment](Screenshots/29-contractor-governance-validation.png) | Sophia disabled; missing manager/expiry documented |
| [30 — Privileged identity separation](Screenshots/30-privileged-identity-separation.png) | Enabled workforce vs. disabled administrative identities and group review |

### Open work / next session

- **C6.1 — Security auditing:** validate relevant Windows Security log policy, log authorized group/account changes and representative access activity, and correlate with Wazuh where available.
- **C6.2 — Final governance documentation:** resource owners and approval decisions, risk register and documented residual risks; sanitized, repeatable PowerShell scripts and finalized evidence links.
- **Carry forward to MHS-04:** contractor sponsorship, expiration and approval workflow; post-disable session handling and lifecycle automation.
- **Review remaining exceptions:** `GG_Standard_Users` description and direct entitlements; GPO impact; complete administrative delegation/local privilege scope; remote SMB and additional workforce authorization scenarios.

**Next session starts at C6.1.** No need to repeat C3 or the successfully documented C4/C5 checks without a concrete configuration change or newly identified issue.
