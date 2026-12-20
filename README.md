# Active Directory IAM Lab

A hands-on identity and access management (IAM) lab built on Windows Server Active Directory. It models the full identity lifecycle for a small company: building the directory, designing role-based access, onboarding and offboarding staff with PowerShell automation, resolving helpdesk tickets, and reviewing access for drift.

The company in this lab, **Falcon Tiles LLC**, is fictional. All employees, accounts and data are made up for the lab.

## Goals

- Build a Windows Server domain from scratch and join a workstation to it
- Design role-based access control using the AGDLP group model and least privilege
- Automate the joiner, mover and leaver lifecycle from an HR feed, with an audit trail
- Practise common helpdesk tickets: account lockouts, password resets and access requests
- Run an access review that detects drift, then remediate it under tickets
- Add single sign-on (SSO) and multi-factor authentication (MFA) for web applications

## The company

| Item | Detail |
| --- | --- |
| Company | Falcon Tiles LLC (fictional flooring distributor) |
| Locations | Head office in Dubai, warehouse in Jebel Ali |
| Size | 10 employees across Executive, Finance, Sales, Operations, HR and IT |

## Lab design

### Environment

| Item | Value |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| Network | NAT Network `IAMLab`, 10.0.60.0/24, DHCP disabled |
| Domain | `falcontiles.internal` (NetBIOS name `FALCONTILES`) |
| Naming standard | Location, role, number (DXB = Dubai head office) |
| Time zone | Pacific Time (UTC-7); all timestamps in logs and screenshots use this zone |

### Machines

| Machine | Operating system | IP address | Role |
| --- | --- | --- | --- |
| DXB-DC01 | Windows Server 2025 Standard (Desktop Experience) | 10.0.60.10 | Domain controller, DNS, file server |
| DXB-WS01 | Windows 11 Enterprise | 10.0.60.20 | Employee workstation |
| DXB-IAM01 | Ubuntu Server 22.04 | 10.0.60.30 | Keycloak identity provider (SSO and MFA) |

- **DC (domain controller):** runs Active Directory. It stores every user, group and password, checks every sign-in, provides DNS for the domain and hosts the company file shares.
- **WS (workstation):** the computer an employee signs in to. It is used to test access from the employee's side and has no administrative tools.
- **IAM server:** connects web applications to Active Directory, adding single sign-on and an authenticator-app second factor.

### Architecture

```mermaid
flowchart LR
    HR["HR feed<br/>hr_feed.csv"] --> JML["PowerShell<br/>joiner / mover / leaver"]
    JML --> DC["DXB-DC01<br/>Active Directory, DNS, file shares"]
    WS["DXB-WS01<br/>Employee workstation"] -->|"Sign-in and file access"| DC
    IAM["DXB-IAM01<br/>Keycloak SSO + MFA"] -->|"Reads users and groups (LDAP)"| DC
    WS -->|"Browser sign-in"| IAM
```

## Roadmap

- [ ] **Phase 1:** Build the domain controller and join a workstation
- [ ] **Phase 2:** Build the company structure: OUs, role-based groups, file shares and employees
- [ ] **Phase 3:** Helpdesk tickets and joiner, mover and leaver automation with an audit log
- [ ] **Phase 4:** Access review, remediation and a clean re-review
- [ ] **Phase 5:** Keycloak SSO and MFA for web applications

## Repository structure

```
active-directory-iam-lab/
├── README.md       Project overview (this page)
├── docs/           One write-up per phase
├── images/         Screenshots, organised by phase
├── scripts/        PowerShell scripts used in the lab
├── hr/             HR feed and role mapping files
└── samples/        Audit log and access review reports
```

## Tools

Windows Server 2025, Active Directory Domain Services, DNS, PowerShell, NTFS permissions, Windows 11, Oracle VirtualBox, Ubuntu Server, Docker, Keycloak.
