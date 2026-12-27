# Windows Active Directory Homelab

A Windows Server 2025 domain built in Hyper-V on an isolated network, where I practice the identity, Group Policy, file share and network work a junior sysadmin or IAM role handles every day.

## Overview

I built this lab to get hands-on practice beyond my help desk job. Each lab follows the same pattern: build it, prove it works with a test, then break or troubleshoot something and fix it. Every lab ends with a written recap.

- **Host:** Windows 10 Pro PC, about 28 GB RAM, Hyper-V
- **Server:** DC01, Windows Server 2025 Standard (Desktop Experience), Gen 2 VM, 2 vCPU, 4 GB RAM
- **Client:** CLIENT01, Windows 11 Enterprise evaluation, joined to the domain
- **Domain:** lab.local (NetBIOS name LAB), a new forest with one domain controller

## Network layout

LabNet is a Hyper-V internal switch, so the lab has no route to the internet or my home network.

| Device | Role | Address |
| --- | --- | --- |
| DC01 | Domain controller, DNS, DHCP | 192.168.50.10 (static) |
| CLIENT01 | Domain-joined Windows 11 client | DHCP, from the LabNet Clients scope |
| Network | LabNet internal switch | 192.168.50.0/24 |
| Server range | Kept for servers, outside DHCP | 192.168.50.1 to .19 |
| DHCP scope | LabNet Clients, 8 day lease | 192.168.50.20 to .200 |

**OUs:** IT and HR. **Groups:** IT-Admins, Helpdesk, HR-Restricted, HR-Files-Modify. **Test accounts:** an IT admin, an HR user, a help desk user, and a DHCP service account.

## Labs

| Lab | What I built | How I proved it |
| --- | --- | --- |
| 1. Domain setup | DC01 with a static IP, AD DS and DNS, promoted to the first DC of lab.local. OUs, users and an IT-Admins group. Joined CLIENT01 and moved it to the HR OU. | Signed in to CLIENT01 as the HR domain user. |
| 2. Password policy, logon script, delegation | Domain password policy (minimum 8 characters, 60 day maximum age). A logon script in NETLOGON. A Helpdesk group with password reset rights delegated on the HR OU only. | DC01 rejected a short password. The script ran at sign-in. Help desk could reset an HR password but got Access is denied on an IT account. |
| 3. Group Policy | One user GPO on the HR OU that blocks Control Panel and Settings, and one computer GPO that shows a sign-in notice. Security filtering to limit the block to the HR-Restricted group. | Checked every case with gpresult: applied, disabled link, denied by security filtering, and applied again after adding the user back to the group. |
| 4. Group-locked file share | An HR-Files share on DC01, with NTFS Modify for the HR-Files-Modify group only. A shadow copy of the drive. | The HR user opened and edited a file. The help desk user was denied. A deleted file came back from Previous Versions. |
| 5. DHCP and DNS (in progress) | DHCP role installed and authorized, a scope that leaves server addresses out, and CLIENT01 switched to an automatic address. A reverse lookup zone with PTR records. | ipconfig /all showed the lease from DC01. nslookup returned names for both DC01 and CLIENT01 by IP. |

## Screenshots

### Group Policy

The HR user policy linked to the HR OU:

![HR user policy linked to the HR OU](screenshots/gpo/01-hr-user-policy-linked.png)

The HR user is blocked from Control Panel:

![Control Panel blocked for the HR user](screenshots/gpo/02-hr-user-control-panel-blocked.png)

The sign-in notice on the HR workstation:

![Sign-in notice on CLIENT01](screenshots/gpo/03-hr-sign-in-notice.png)

gpresult shows the policy applied to the HR user:

![gpresult with the HR policy applied](screenshots/gpo/04-gpresult-policy-applied.png)

Security filtering limits the policy to the HR-Restricted group:

![Security filtering set to HR-Restricted](screenshots/gpo/05-security-filtering.png)

gpresult shows Denied (Security) while the user was outside the group:

![gpresult with the policy denied by security filtering](screenshots/gpo/06-gpresult-denied-security.png)

After adding the user back and restarting, the policy applies again:

![gpresult with the policy applied after a restart](screenshots/gpo/07-gpresult-applied-after-restart.png)

### Group-locked file share

The HR-Files-Modify group with the HR user as its only member:

![HR-Files-Modify group members](screenshots/fileshare/01-hr-files-modify-members.png)

The HR user opens the share:

![HR user opens the HR-Files share](screenshots/fileshare/02-hr-user-opens-share.png)

The help desk user is denied:

![Help desk user denied access to HR-Files](screenshots/fileshare/03-help-desk-denied.png)

Previous Versions, used to recover a deleted file:

![Previous Versions of HR-Files](screenshots/fileshare/04-previous-versions.png)

### DHCP and DNS

The LabNet Clients scope, 192.168.50.20 to .200:

![DHCP address pool](screenshots/dhcp/01-dhcp-scope.png)

CLIENT01 gets its address and DNS server from DC01:

![ipconfig showing the DHCP lease](screenshots/dhcp/02-client-ipconfig-dhcp-lease.png)

The BAD_ADDRESS lease caused by an address conflict:

![DHCP leases with BAD_ADDRESS](screenshots/dhcp/03-leases-bad-address.png)

Event ID 1056 named the cause of the missing PTR records:

![Event 1056 from DHCP-Server](screenshots/dhcp/04-event-1056.png)

After the fix, nslookup resolves CLIENT01 by IP:

![nslookup returns CLIENT01 by IP](screenshots/dhcp/05-ptr-record-fixed.png)

## Troubleshooting

- **Stale group membership:** a GPO didn't apply after I added a user to a group. gpresult showed the group missing from the sign-in, and a restart fixed it, since membership loads at sign-in.
- **Sign-in blocked in Hyper-V:** Enhanced Session uses Remote Desktop, so a normal domain user couldn't sign in. Basic Session fixed it.
- **Delegation looked broken:** net user /domain returned Access Denied for the help desk account. I checked the OU's permissions in Advanced Features and tested over LDAP, which showed the delegation worked and the older SAMR protocol needs more rights.
- **NTFS group showed Read & execute:** a new NTFS entry starts at Read & execute, so I changed it to Modify by hand.
- **BAD_ADDRESS in the DHCP leases:** DHCP offered an address that CLIENT01 was still using as a static IP. I read the lease list, matched the times, and cleaned up the entry.
- **Missing PTR records:** clients' reverse records never appeared. Event ID 1056 showed DHCP on a domain controller had no credentials for DNS updates. I made a plain svc-dhcp service account, set it as DHCP's DNS credentials, and the record appeared after a renew.

## What I learned

- AD depends on DNS. Clients find the domain controller through DNS records, so a client pointed at a public DNS server can browse but can't find the domain.
- Assign access to groups, not people, and give each account only what it needs. Delegating one right on one OU beats making someone an admin, and a service account beats using the Administrator login.
- User GPO settings follow the user's OU, and computer settings follow the computer's OU. Disabling a link is a quick, safe rollback.
- Over the network, share and NTFS permissions both apply and the stricter one wins, so the real access rule belongs on NTFS.
- A shadow copy recovers a deleted file but isn't a backup, since it lives on the same drive.
- Event Viewer usually names the cause. Reading the log beat changing settings by guesswork.

## What's next

1. Finish the DHCP and DNS lab: a CNAME record, then break and fix both services
2. New hire, transfer and exit, with a PowerShell script that creates users from a CSV
3. Map the HR share as a drive for HR users through Group Policy
4. Entra ID with MFA
5. pfSense firewall
6. Linux admin on Ubuntu
7. Wazuh (SIEM)
8. Attack and investigate with Kali

No passwords or secrets are stored in this repo.
