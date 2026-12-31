# Active Directory Homelab

A small Active Directory lab built in Oracle VirtualBox to practice Windows domain administration and common help-desk tasks.

## Lab setup

- **DC01** — Windows Server 2025 Standard Evaluation (Desktop Experience)
  - Static IP: `10.0.2.10/24`
  - Gateway: `10.0.2.1`
  - DNS: `127.0.0.1`
  - Domain: `lab.local` (NetBIOS: `LAB`)
  - DNS Server and Active Directory Domain Services installed
- **CLIENT01** — Windows 11 Enterprise Evaluation
  - DNS pointed to DC01 (`10.0.2.10`)
  - Joined to `lab.local`
  - Signed in as a domain user
- **Network** — VirtualBox NAT Network `ADLab`, `10.0.2.0/24`, DHCP enabled

## What was built

- Promoted DC01 to a domain controller for a new forest, `lab.local`
- Created organizational units:
  - `Company Users`
    - `IT`
    - `Sales`
    - `HR`
  - `Company Computers`
- Created four domain users across Sales, HR, and IT
- Created a `HelpDesk` security group and added the IT user
- Joined CLIENT01 to the domain and verified domain sign-in

## Help-desk tasks practiced

- Reset a user's password and set **change password at next logon**
- Unlock a user account
- Disable a user account
- Verify account state with PowerShell:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Company Users,DC=lab,DC=local" -Properties Enabled,LockedOut |
    Select-Object Name,Enabled,LockedOut
```

Result: the disabled HR account shows `Enabled = False`; the other accounts remain enabled and unlocked.

## Screenshots

### Lab network
![VirtualBox NAT Network](screenshots/01-lab-network.png)

### Domain created
![lab.local domain](screenshots/02-domain-created.png)

### Users and groups
![Domain users and HelpDesk group](screenshots/03-users-and-groups.png)

### Client joined to the domain
![CLIENT01 signed in as a domain user](screenshots/04-pc-joined-domain.png)

### Help-desk tasks
![Password reset, unlock, and disabled account verification](screenshots/05-help-desk-task.png)

## Next steps

- Account lockout policy test
- Group Policy test for the Sales OU
- Move CLIENT01 into the `Company Computers` OU

## Notes

This is an isolated lab using evaluation software and fictional users. No production systems, real user data, ISO files, VM files, or real passwords are included.
