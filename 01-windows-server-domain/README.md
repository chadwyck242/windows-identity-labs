# Windows Server Domain

## Overview

I built an Active Directory domain with Windows Server 2025 and Windows 11 Enterprise to practice identity and access management. I configured DNS, DHCP, organizational units (OUs), Group Policy and role-based access to department file shares, then worked through common service desk scenarios such as account lockouts and denied share access.

## Environment

- **Hypervisor:** VMware Workstation
- **Virtual machines:** Windows Server 2025 (DC01) and Windows 11 Enterprise (CLIENT01)
- **Tools:** Windows PowerShell 5.1, VS Code

```mermaid
flowchart LR
  subgraph VMnet10["VMnet10 host-only, 10.10.10.0/24"]
    DC01["DC01: Windows Server 2025<br/>AD DS, DNS, DHCP, file shares<br/>10.10.10.10 (static)"]
    CLIENT01["CLIENT01: Windows 11<br/>Domain-joined client<br/>IP from DHCP"]
  end
  CLIENT01 <-->|AD, DNS, DHCP, SMB| DC01
```

## What I Configured

- **AD DS:** Promoted Windows Server 2025 (DC01) to a domain controller for the new `corp.lab` domain. ([details](docs/build-guide.md#ad-ds))
- **DNS:** Hosted the domain's DNS zone on DC01 so domain-joined clients can locate the domain controller. ([details](docs/build-guide.md#dns))
- **DHCP:** Set up a DHCP scope on DC01 to give CLIENT01 its IP address, gateway, and DNS settings. ([details](docs/build-guide.md#dhcp))
- **OUs, Groups & Users:** Built an OU structure for departments (IT, HR, Sales), computers, servers, and disabled accounts, with security groups and user accounts in each. ([details](docs/build-guide.md#ous-groups-users))
- **Group Policy:** Created GPOs for password and lockout rules, removable storage blocking, screen lock, Control Panel restriction for Sales, and department drive mappings. ([details](docs/build-guide.md#group-policy))
- **File Shares (AGDLP):** Created department shares where users go into global groups, which are nested in domain local groups that hold the Modify permission on each folder. ([details](docs/build-guide.md#file-shares))

## Verification

| Test | Expected result | Actual result |
|------|-----------------|---------------|
| [What you tested] | [What should happen] | [What happened] |

![Description of screenshot](screenshots/example.png)

## Troubleshooting

### [Short problem title]

- **Problem:** [what went wrong]
- **Checks:** [what you looked at]
- **Cause:** [what you found]
- **Fix:** [what you changed]
- **Verification:** [how you confirmed it]

## What I Learned and Next Steps

- **Learned:** [one or two takeaways]
- **Next:** [what you'd add or improve]
