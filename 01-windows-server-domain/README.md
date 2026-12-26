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

- [Item]: [short description] ([details](docs/build-guide.md))
- [Item]: [short description] ([details](docs/build-guide.md))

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
