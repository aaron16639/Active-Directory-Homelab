# Lab 5: DHCP and DNS

**Goal:** hand out addresses automatically, make lookups work in both directions, then diagnose both services when they fail.

## What I built

- **DHCP on DC01**, authorized in Active Directory
- **LabNet Clients**, a scope from 192.168.50.20 to .200 with an 8 day lease
- **A reverse lookup zone** for 192.168.50.0/24, so addresses resolve to names
- **files.lab.local**, a CNAME that points to DC01
- **svc-dhcp**, a service account that DHCP uses to write DNS records

I kept .1 to .19 out of the scope so DHCP can never give a server's address to another computer.

![DHCP address pool](../screenshots/dhcp/01-dhcp-scope.png)

## How I proved it

| Test on CLIENT01 | Result |
| --- | --- |
| `ipconfig /all` | DHCP Enabled: Yes, a lease, and DC01 as the DHCP server |
| `nslookup dc01.lab.local` | The DNS server now shows its name instead of UnKnown |
| `nslookup 192.168.50.22` | Returned CLIENT01, after [this fix](../incidents/2026-12-24-missing-ptr-record.md) |
| `nslookup files.lab.local` | Returned DC01, with files.lab.local as an alias |

![ipconfig showing the DHCP lease](../screenshots/dhcp/02-client-ipconfig-dhcp-lease.png)

**The CNAME record and its lookup:**

![New CNAME record for files.lab.local](../screenshots/dhcp/09-cname-record.png)

![nslookup of files.lab.local](../screenshots/dhcp/10-cname-lookup.png)

## Troubleshooting

### Missing PTR record

This one took the most work, so it has [its own page](../incidents/2026-12-24-missing-ptr-record.md).

### BAD_ADDRESS in the lease list

CLIENT01 got .22, even though the scope starts at .20. The lease list showed .20 as BAD_ADDRESS, because CLIENT01 was still using .20 as a static address when DHCP offered it to another device. That device, the host PC, took .21. Switching CLIENT01 to automatic addressing ended the conflict.

![DHCP leases with BAD_ADDRESS](../screenshots/dhcp/03-leases-bad-address.png)

## Practice outages

I broke both services on purpose and worked each one like a help desk ticket.

### Ticket 1: "My computer can't get on the network"

I stopped DHCP on DC01, then released and renewed CLIENT01's address.

- **Clue:** CLIENT01 had a 169.254 address, which Windows gives itself when no DHCP server answers.
- **Fix:** started DHCP and renewed. CLIENT01 got .22 back and could ping DC01.

![169.254 address while DHCP was stopped](../screenshots/dhcp/11-dhcp-stopped-apipa.png)

![Address restored after starting DHCP](../screenshots/dhcp/12-dhcp-restored.png)

At work, a DHCP outage can look small at first, because computers with a current lease keep working.

### Ticket 2: "I can't get to dc01.lab.local"

A script picked one of three DNS faults at random, so I didn't know the cause.

- **Clue 1:** pinging DC01 by address worked, but pinging it by name failed. The network was fine, so I looked at DNS.
- **Clue 2:** `nslookup` timed out. A missing record would have said Non-existent domain, so nothing was answering.
- **Clue 3:** `ipconfig /all` showed CLIENT01 was asking the right DNS server.
- **Cause:** the DNS Server service was stopped on DC01.
- **Fix:** started the service, then tested the lookup and the ping again.

![nslookup timing out](../screenshots/dhcp/13-dns-timeout.png)

![DNS Server service stopped on DC01](../screenshots/dhcp/14-dns-service-stopped.png)

![Lookup and ping by name working again](../screenshots/dhcp/15-dns-fixed.png)

## The order I check things in now

1. **Does it have a real address?** 169.254 means DHCP never answered.
2. **Can it ping the server by address?** If so, the network is fine.
3. **Can it ping the server by name?** If not, look at DNS.
4. **What does `nslookup` say?** Non-existent domain means the record is missing. Timed out means nothing answered.

[Back to the README](../README.md)
