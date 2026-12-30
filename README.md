# Active Directory Homelab

A Windows Server 2025 domain built in Hyper-V, where I practice the identity, Group Policy, file share and network work that a junior sysadmin or IAM role handles every day.

I built it to get hands-on practice beyond my help desk job. Each lab follows the same pattern: build it, prove it works with a test, then troubleshoot what breaks.

**Short on time?** Read [the missing PTR record incident](incidents/2026-12-24-missing-ptr-record.md). It shows how I work through a problem, including a first guess that was wrong.

## Labs

| Lab | What I built | How I proved it |
| --- | --- | --- |
| [1. Domain setup](labs/01-domain-setup.md) | A new forest on DC01, OUs, users, a security group, and a domain-joined client | Signed in to CLIENT01 as the HR domain user |
| [2. Password policy, logon script and delegation](labs/02-password-policy-and-delegation.md) | Domain password rules, a NETLOGON script, and password reset rights for help desk on the HR OU only | Help desk could reset an HR password but got Access is denied on an IT account |
| [3. Group Policy](labs/03-group-policy.md) | A user policy, a computer policy, and security filtering | Checked each case with `gpresult`: applied, link disabled, and denied |
| [4. Group-locked file share](labs/04-file-share.md) | A share that only the HR group can use, plus a shadow copy | The HR user could edit, help desk was denied, and a deleted file was recovered |
| [5. DHCP and DNS](labs/05-dhcp-and-dns.md) | A DHCP scope, a reverse lookup zone, and a CNAME record | Checked leases and lookups, then diagnosed and fixed a stopped DHCP server and a stopped DNS service |

## Incidents

What broke, why, and what I changed.

| Date | Incident | Cause |
| --- | --- | --- |
| Dec 24, 2026 | [Missing PTR record for a DHCP client](incidents/2026-12-24-missing-ptr-record.md) | DHCP was running on a domain controller with no credentials for DNS updates |

Smaller problems are in the Troubleshooting section of each lab page.

## Environment

- **Host:** Windows 10 Pro PC, about 28 GB RAM, Hyper-V
- **Server:** DC01, Windows Server 2025 Standard (Desktop Experience), Gen 2 VM, 2 vCPU, 4 GB RAM
- **Client:** CLIENT01, Windows 11 Enterprise evaluation, joined to the domain
- **Domain:** lab.local (NetBIOS name LAB), a new forest with one domain controller

LabNet is a Hyper-V internal switch. It connects the VMs to each other and to the host PC, and it has no router, so the VMs can't reach the internet or my home network.

| Device or range | Role | Address |
| --- | --- | --- |
| LabNet | Hyper-V internal switch | 192.168.50.0/24 |
| DC01 | Domain controller, DNS, DHCP | 192.168.50.10 (static) |
| CLIENT01 | Domain-joined Windows 11 client | From DHCP |
| Server range | Kept for servers, outside DHCP | 192.168.50.1 to .19 |
| DHCP scope | LabNet Clients, 8 day lease | 192.168.50.20 to .200 |

**OUs:** IT and HR. **Groups:** IT-Admins, Helpdesk, HR-Restricted, HR-Files-Modify. **Test accounts:** an IT admin, an HR user (Jane Doe), a help desk user, and a DHCP service account. The people are made up.

## What I learned

- **Clients find the domain through DNS.** A client pointed at a public DNS server can browse the web but can't find the domain.
- **Access goes to groups, not people.** Delegating one right on one OU beats making someone an admin.
- **User settings follow the user's OU, and computer settings follow the computer's OU.** Disabling a link is a quick, safe rollback.
- **Share and NTFS permissions both apply over the network, and the stricter one wins.** The real access rule belongs on NTFS.
- **A shadow copy isn't a backup.** It recovers a deleted file, but it lives on the same drive.
- **Check the log early.** In the PTR incident, the warning that named the cause was there before I noticed the problem.

## What's next

1. New hire, transfer and exit, with a PowerShell script that creates users from a CSV
2. Map the HR share as a drive for HR users through Group Policy
3. Entra ID with MFA
4. pfSense firewall
5. Linux admin on Ubuntu
6. Wazuh (SIEM)
7. Attack and investigate with Kali

## Credits

Labs 1 and 2 are based on the [AD basics lab](https://jakestechlabs.com/labs/ad-basics) from Jake's Tech Labs, which I moved from Azure to local Hyper-V.

I built and tested everything hands-on in my own lab, using Claude as a guide and to help write these pages.

No passwords or secrets are stored in this repo.
