# Windows Identity Labs

Hands-on Windows Server, Active Directory and Entra ID labs, focused on
identity and access management (IAM) and security.

## Labs

| # | Lab | Focus | Status |
| --- | ----- | ------- | -------- |
| 1 | [Windows Server Domain](01-windows-server-domain/README.md) | AD DS, DNS, DHCP, GPO, file shares | In progress |
| 2 | PowerShell AD Automation | Onboarding, offboarding, account audits | Planned |
| 3 | Entra ID and Microsoft 365 Identity | MFA, conditional access, role assignments | Planned |

## Lab 1 environment

```mermaid
flowchart LR
  subgraph VMnet10["VMnet10 host-only, 10.10.10.0/24"]
    DC01["DC01: Windows Server 2025<br/>AD DS, DNS, DHCP, file shares<br/>10.10.10.10 (static)"]
    CLIENT01["CLIENT01: Windows 11<br/>Domain-joined client<br/>IP from DHCP"]
  end
  CLIENT01 <-->|AD, DNS, DHCP, SMB| DC01
```

More about me and my certifications: [my GitHub profile](https://github.com/chadwyck242)
