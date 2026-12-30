# Lab 1: Domain setup

**Goal:** build a Windows domain from nothing and sign in to a client as a domain user.

## What I built

- **LabNet**, a Hyper-V internal switch on 192.168.50.0/24
- **DC01**, Windows Server 2025 Standard with a static address of 192.168.50.10 and DNS pointing to itself
- **lab.local**, a new forest, with DC01 promoted to its first domain controller
- **IT and HR OUs**, with an admin user in IT and a standard user in HR
- **IT-Admins**, a global security group with the IT user as a member
- **CLIENT01**, a Windows 11 Enterprise VM, joined to the domain and moved to the HR OU

## Choices I made

- **I renamed the server before promoting it.** Changing a domain controller's name later is much harder.
- **DC01 has a static address.** Clients find the domain through DNS records that point to it, so its address can't change.
- **CLIENT01 used DC01 for DNS.** Only DC01's DNS knows about lab.local.
- **I moved CLIENT01 out of the default Computers container.** That container isn't an OU, so Group Policy can't be linked to it.

## How I proved it

| Test | Result |
| --- | --- |
| `nslookup lab.local` on CLIENT01 | Returned DC01's address |
| `nltest /dsgetdc:lab.local` on CLIENT01 | Found the domain controller |
| Sign in to CLIENT01 as the HR user | Signed in with the domain account |

## Troubleshooting

- **Windows 11 wouldn't install:** the VM had no TPM. I turned on the virtual TPM in the VM's security settings.
- **An error while joining the domain:** I had renamed the PC and joined it in one step. DNS and domain controller discovery both tested fine, and it turned out the join had already succeeded.

[Back to the README](../README.md)
