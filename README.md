# Manniesoma-Health-Systems-Security-Lab
Simulated healthcare enterprise cybersecurity environment focused on IAM, GRC, Active Directory, Security Monitoring and Risk Management


# Manniesoma Health Systems (MHS)

## Enterprise Cybersecurity & Identity Governance Lab

![Status](https://img.shields.io/badge/Status-In_Progress-blue)
![Industry](https://img.shields.io/badge/Industry-Healthcare-green)
![Focus](https://img.shields.io/badge/Focus-IAM_%26_GRC-purple)

## Project Overview

Manniesoma Health Systems is a simulated healthcare enterprise designed to demonstrate practical cybersecurity, identity and access management, governance, risk and compliance, and enterprise IT administration skills.

The project uses a controlled virtualized environment to implement, assess, monitor, and document enterprise security controls.

## Project Objectives

- Enterprise infrastructure administration
- Active Directory and identity management
- Role-based access control and least privilege
- Identity lifecycle management
- Healthcare security and risk management
- Security monitoring and incident response
- Security control assessment and documentation

## Technology Stack

| Technology | Purpose |
|---|---|
| Proxmox VE | Enterprise virtualization |
| OPNsense | Network security and firewall administration |
| Windows Server 2025 | Active Directory and DNS |
| Windows 11 | Enterprise endpoint |
| Kali Linux | Authorized security validation |
| Ubuntu Linux | Linux infrastructure |
| Wazuh | SIEM and security monitoring |
| PowerShell | Identity administration and automation |

## Project Roadmap

| Lab | Project | Status |
|---|---|---|
| MHS-01 | Enterprise Infrastructure | In Progress — Baseline Established |
| MHS-02 | [Employee Identity Provisioning](MHS-02-Identity-Provisioning/README.md) | Completed — governance follow-ups open |
| MHS-03 | [Role-Based Access Control](MHS-03-Role-Based-Access-Control/README.md) | Phase C3 completed — resource tests and governance pending |
| MHS-04 | Identity Lifecycle Management | Planned |
| MHS-05 | Group Policy and Endpoint Hardening | Planned |
| MHS-06 | SSO and Multifactor Authentication | Planned |
| MHS-07 | Access Governance and Review | Planned |
| MHS-08 | Healthcare GRC | Planned |
| MHS-09 | Enterprise Risk Assessment | Planned |
| MHS-10 | Security Monitoring | Planned |
| MHS-11 | Incident Response | Planned |
| MHS-12 | Vulnerability Management | Planned |
| MHS-13 | Internal Security Audit | Planned |
| MHS-14 | Cloud Infrastructure and Security | Planned |
| MHS-15 | Infrastructure Automation | Planned |
| MHS-16 | DevSecOps and Secure CI/CD | Planned |
| MHS-17 | Container and Kubernetes Security | Planned |
| MHS-18 | Machine Learning Infrastructure Security | Planned |
| MHS-19 | AI and LLM Security | Planned |
| MHS-20 | Enterprise MLSecOps and AI Security Architecture | Planned |

## Career-Aligned Implementation Plan

Immediate employment focus (January 2027 target): IAM Analyst, Junior GRC Analyst, SOC Analyst and Systems Administrator. Prioritize MHS-02 through MHS-04, access governance, audit evidence and monitoring alongside certification preparation and coursework.

Intermediate focus: Identity Security Engineer, Cloud Security Engineer and DevSecOps Engineer. Long-term focus: AI Security Engineer and Principal AI Security Engineer. Engineering leadership requires professional experience beyond this lab.

| Planned module | Technologies and portfolio deliverables |
|---|---|
| MHS-03 | AD RBAC, AGDLP, PowerShell, access matrix, simulated approval workflow, allowed/denied access tests, group-change audit evidence |
| MHS-04 | Joiner/mover/leaver workflows, PowerShell, Python validation, deprovisioning and reconciliation tests |
| MHS-06–07 | Microsoft Entra ID where feasible, SSO/MFA, access reviews and entitlement governance |
| MHS-08–13 | Risk register, control mapping, Wazuh monitoring, incident response, vulnerability remediation and audit reporting |
| MHS-14 | AWS and Microsoft Entra ID; cloud IAM, logging, network isolation and cost controls |
| MHS-15 | Terraform, Python, Linux and Git; reproducible infrastructure and policy validation |
| MHS-16 | GitHub Actions, Docker, CI/CD; secret, dependency and image scanning; pipeline security gates |
| MHS-17 | Kubernetes RBAC, network policies, workload identities and secrets management |
| MHS-18 | Python, PyTorch and MLflow; isolated training environment, model artifact integrity and access controls |
| MHS-19 | LLM security, prompt injection tests on owned models, AI threat modeling and data protection |
| MHS-20 | MLSecOps, model supply-chain controls, secure deployment pipelines, monitoring and AI governance |

## Current Lab — MHS-03: Role-Based Access Control

Phase C3 implemented nine new global departmental groups, nine domain-local resource groups, nine role memberships and nine AGDLP nesting relationships. Two separated administrative identities were created disabled. Automated membership validation passed 9/9 tests. Resource-level NTFS/SMB access enforcement, positive/negative tests, approvals, group-change monitoring and remediation remain open. [View the MHS-03 evidence](MHS-03-Role-Based-Access-Control/README.md).

MHS-04 identity lifecycle management is the next planned module after completing or explicitly carrying forward the MHS-03 follow-ups. Do not publish credentials or real secrets.

## Current Implementation Checkpoint

MHS-02 Phase B9: eight automated accounts created, nine workforce identities reconciled, seven regular employees assigned the custom baseline group, and one representative first-logon authentication test completed. MHS-03 Phase C3: nine departmental global groups and nine domain-local groups created, nine group nesting relationships verified, two disabled administrative identities created and automated RBAC membership validation passed 9/9. Contractor approval, Sarah's baseline exception, effective NTFS/SMB authorization, monitoring and publication of sanitized source remain open.

## Security Frameworks

Future control assessments will reference:

- HIPAA Security Rule
- NIST Cybersecurity Framework 2.0
- CIS Critical Security Controls
- Principles of least privilege and defense in depth

## Disclaimer

Manniesoma Health Systems is a fictional organization created exclusively for educational and professional development purposes. All identities, organizational operations and security scenarios are simulated.

This project is independent and is not affiliated with any existing healthcare provider.

All security testing is conducted within personally owned and authorized infrastructure.

**Project initiated:** November 28, 2026
