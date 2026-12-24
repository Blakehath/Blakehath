# Windows Active Directory Lab

**Status:** In progress

## Goal
This lab simulates a small company network where the domain controller provides authentication, central account management, and DNS services for a group of domain-joined clients on the network. I built it to get hands-on experience using Windows Active Directory and other Microsoft products regularly used in IT support roles.

## What I built
The lab currently consists of two virtual machines running on Proxmox VE:

- **Domain controller:** Windows Server 2025, running Active Directory
  Domain Services and DNS
- **Client:** Windows 11 Enterprise, joined to the domain

Both VMs use static IPs, and the domain controller is backed up nightly.

## Skills shown

- Active Directory: domain controller promotion and domain join
- DNS troubleshooting with `nslookup`, `nltest`, and PowerShell
- Windows Server and Windows 11 deployment
- Proxmox virtualization, snapshots, and scheduled backups

## Problems I hit
| Problem | Cause | Fix |
|---|---|---|
| No network after installing Windows Server | Missing VirtIO drivers | Installed the VirtIO guest tools |
| Client couldn't find the domain | DC hadn't registered its own DNS A record | Ran `ipconfig /registerdns` on the DC, then confirmed the record |

## Evidence
**1. The client finds the domain controller through DNS and reaches it over LDAP**

![DNS lookup and port 389 test succeeding from the client](images/dns-check.png)

**2. The trust between the client and the domain is healthy**

![Test-ComputerSecureChannel returning True](images/secure-channel.png)

**3. The client appears in Active Directory**

![Windows 11 client listed in Active Directory Users and Computers](images/aduc-computer.png)

## Build log
- **2026-12-20:** Joined the Windows 11 client to the domain. The join
  failed until I fixed the DC's missing DNS record. Next: OUs, users,
  and Group Policy.
