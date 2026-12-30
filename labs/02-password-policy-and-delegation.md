# Lab 2: Password policy, logon script and delegation

**Goal:** set password rules for the domain, run a script at sign-in, and let the help desk reset passwords without making anyone an admin.

## What I built

- **Password policy** in the Default Domain Policy: at least 8 characters, 60 day maximum age
- **Logon script** in the NETLOGON share, assigned on the HR user's Profile tab
- **Helpdesk group** with the right to reset passwords and force a change at next sign-in, on the HR OU only

## How I proved it

| Test | Result |
| --- | --- |
| `net accounts` after `gpupdate /force` | Showed the new password rules |
| Set a short, weak password | DC01 rejected it |
| Sign in to CLIENT01 as the HR user | The script ran and created a file on the desktop |
| Help desk resets the HR user's password | Worked |
| Help desk resets the IT admin's password | Access is denied |

The last two rows matter most. Help desk can do its job in HR and nothing more.

## Troubleshooting

- **A new user's password was rejected:** it contained the user's name, which the complexity rule blocks.
- **The HR user couldn't sign in to CLIENT01:** Hyper-V's Enhanced Session uses Remote Desktop, which a normal domain user isn't allowed to use. Switching to Basic Session fixed it.
- **Delegation looked broken:** `net user /domain` gave help desk Access Denied, even on an HR user. I checked the permissions on the HR OU, ran `whoami` to confirm which account I was testing as, and tried the reset over LDAP instead. It worked. `net user` uses an older protocol, SAMR, that asks for more rights than a password reset needs.

## What I'd add in a real domain

Lockout threshold and password history were still unset at the end of this lab. A real domain should have both.

[Back to the README](../README.md)
