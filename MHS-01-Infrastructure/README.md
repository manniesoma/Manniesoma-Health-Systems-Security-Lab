# MHS-01 — Enterprise Infrastructure and Security Baseline

**Date:** November 28, 2026

**Organization:** Manniesoma Health Systems

**Status:** Baseline established; maintenance items outstanding

## Objective

Establish a documented enterprise infrastructure and security baseline for a simulated healthcare organization using existing virtualized resources.

## Tools Used

- Proxmox VE 9.3.1
- OPNsense
- Windows Server 2025
- Active Directory Domain Services
- PowerShell
- Wazuh
- Kali Linux

## Infrastructure Inventory

| VM ID | Asset | Function |
|---|---|---|
| 100 | MHS-LNX01 | Linux infrastructure |
| 101 | MHS-FW01 | Firewall |
| 102 | MHS-DC01 | Domain controller |
| 103 | MHS-SEC01 | Security validation |
| 104 | MHS-CL01 | Enterprise workstation |
| 105 | MHS-SIEM01 | Security monitoring |

## Implementation

### Infrastructure Assessment

- Inventoried existing virtual machines.
- Assessed physical memory and storage capacity.
- Reviewed network bridges and VM network assignments.
- Identified an unavailable backup storage connection.
- Standardized all six VM display names.

### Active Directory Administration

- Audited the existing Active Directory domain.
- Reviewed existing user accounts.
- Reviewed direct Domain Admin membership.
- Created a dedicated Manniesoma organizational structure.
- Created 17 organizational units.
- Verified accidental-deletion protection on all 17 OUs.
- Configured an alternative enterprise UPN suffix.

### Security Baseline

| Control | Verified Configuration |
|---|---|
| Minimum password length | 14 characters |
| Password complexity | Enabled |
| Password history | 24 passwords |
| Account lockout threshold | 10 attempts |
| Account lockout duration | 15 minutes |
| Reversible encryption | Disabled |
| OU deletion protection | 17 of 17 protected |
| Secure Boot | Enabled |

## Risk Register

| Risk ID | Finding | Preliminary Risk | Status |
|---|---|---|---|
| MHS-R001 | Backup storage unavailable during assessment | High | Deferred |
| MHS-R002 | Disconnected Wazuh endpoint | Medium | Open |
| MHS-R003 | Potential memory pressure with concurrent workloads | Medium | Monitoring |
| MHS-R004 | Inconsistent VM naming | Low | Remediated |
| MHS-R005 | Internal network segmentation requires further assessment | Pending | Open |
| MHS-R006 | Secure Boot certificate update pending firmware application | Medium | Open |

Risk ratings are preliminary educational assessments.

## Change Management

Existing guest operating system hostnames, IP addresses, DNS settings and Active Directory domain configurations were preserved to minimize service disruption.

VM display names were standardized without performing a domain migration.

## Outstanding Maintenance

- Restore and verify backup storage connectivity.
- Verify Wazuh backend services and endpoint connectivity.
- Investigate the Secure Boot certificate update.
- Complete network segmentation assessment.

## Skills Demonstrated

- Enterprise asset inventory
- Virtualization administration
- Active Directory administration
- PowerShell automation
- Privileged access review
- Security baseline assessment
- IT change management
- Risk identification and documentation

## Lessons Learned

Infrastructure assessment should precede major configuration changes. Preserving existing dependencies reduces operational risk, while documented security findings support remediation tracking and governance.

## Implementation Evidence

### Enterprise Infrastructure Standardization

![VM Standardization](Screenshots/03-Standardized-VM-Names.png)

### Active Directory Provisioning Automation

![OU Automation](Screenshots/09-OU-Provisioning-Automation.png)

### Organizational Directory Structure

![ADUC Hierarchy](Screenshots/08-ADUC-Organizational-Hierarchy.png)

### Security Baseline Verification

![Security Baseline](Screenshots/04-Security-Baseline-Verification.png)

### Security Risk Identification

![Secure Boot Finding](Screenshots/06-Secure-Boot-Risk-Finding.png)

## Next Project

MHS-02 — Employee Identity Provisioning.
