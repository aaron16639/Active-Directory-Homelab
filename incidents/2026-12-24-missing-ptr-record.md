# Missing PTR record for a DHCP client

| | |
| --- | --- |
| **Date** | December 24, 2026 |
| **Systems** | DC01 (domain controller, DNS and DHCP), CLIENT01 |
| **Impact** | CLIENT01's address didn't resolve to a name. Nothing else was affected. |
| **Cause** | DHCP was running on a domain controller with no credentials for DNS updates |
| **Fix** | Gave DHCP a dedicated service account for DNS updates |
| **Status** | Resolved |

## What broke

I had just set up DHCP and a reverse lookup zone on DC01. DHCP should have added a PTR record for CLIENT01, so that 192.168.50.22 would resolve to its name. Instead, every lookup failed:

```
*** dc01.lab.local can't find 192.168.50.22: Non-existent domain
```

Renewing the lease didn't help.

![Reverse lookup of CLIENT01 failing](../screenshots/dhcp/06-ptr-lookup-failed.png)

## How I found the cause

**1. I read the error.** Non-existent domain means the DNS server answered and has no such record. DNS was working, and the record had never been written.

**2. I checked the zone.** The reverse zone had a PTR record for DC01, which I made when I set up the zone, and nothing for CLIENT01.

![Reverse zone with a PTR record for DC01 only](../screenshots/dhcp/07-reverse-zone-missing-client.png)

**3. My first guess was wrong.** I thought DHCP wasn't set to update DNS. With "Always dynamically update DNS records" selected, I released and renewed the address, and the lookup still failed.

![DHCP set to always update DNS records](../screenshots/dhcp/08-dhcp-dns-update-setting.png)

**4. The documentation pointed to the cause.** A [Microsoft post](https://learn.microsoft.com/fr-fr/archive/blogs/stdqry/dhcp-server-in-dcs-and-dns-registrations) says that DHCP on a domain controller won't register DNS records for its clients until it has credentials to do it with, and that it logs event 1056.

**5. The log confirmed it.** I filtered the System log for 1056 and found the warning from DHCP-Server. It was logged at 7:09 AM on the server's clock, before I had noticed any problem.

![Event 1056 from DHCP-Server](../screenshots/dhcp/04-event-1056.png)

## What I changed

1. Created **svc-dhcp**, a plain domain user with no added group memberships.
2. Set it as the DNS update credentials in DHCP, under IPv4 Properties, on the Advanced tab.
3. Released and renewed CLIENT01's address.

I didn't use the Administrator account. DHCP stores this password, so if it leaked, an attacker would get one ordinary account instead of the whole domain.

## How I know it worked

The same release, renew and lookup that failed before now returned CLIENT01's name.

![Reverse lookup returning CLIENT01](../screenshots/dhcp/05-ptr-record-fixed.png)

## What I took away

- **Check the event log early.** I changed settings before reading the log, and the log had the answer.
- **Read the exact error.** Non-existent domain and a timeout both look like "DNS is broken", but they send you to different places.
- **Set the credentials during setup.** Any time DHCP runs on a domain controller, this belongs in the install steps.

[Back to the README](../README.md)
