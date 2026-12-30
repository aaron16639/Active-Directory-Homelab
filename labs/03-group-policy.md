# Lab 3: Group Policy

**Goal:** apply settings to HR only, then prove who gets each policy and why.

## What I built

- **HR - User Restrictions**, a user policy that blocks Control Panel and Settings
- **HR - Workstation Settings**, a computer policy that shows a notice before sign-in
- **HR-Restricted**, a security group that limits the Control Panel block to its members

Both policies are linked to the HR OU.

![HR user policy linked to the HR OU](../screenshots/gpo/01-hr-user-policy-linked.png)

## How I proved it

| Test | Result in `gpresult` |
| --- | --- |
| HR user, policy linked | Applied, and Control Panel was blocked |
| IT user on CLIENT01 | The user policy wasn't listed |
| CLIENT01, checked while the IT user was signed in | The computer policy still applied |
| HR user, link turned off | Disabled (Link) |
| HR user, not in HR-Restricted | Denied (Security), and Control Panel opened |
| HR user, back in HR-Restricted | Applied again |

The second and third rows show the main idea. User settings follow the user's OU, and computer settings follow the computer's OU.

**The HR user is blocked from Control Panel:**

![Control Panel blocked for the HR user](../screenshots/gpo/02-hr-user-control-panel-blocked.png)

**The sign-in notice on CLIENT01:**

![Sign-in notice on CLIENT01](../screenshots/gpo/03-hr-sign-in-notice.png)

**`gpresult` shows the policy applied:**

![gpresult with the HR policy applied](../screenshots/gpo/04-gpresult-policy-applied.png)

**Security filtering limits the policy to HR-Restricted:**

![Security filtering set to HR-Restricted](../screenshots/gpo/05-security-filtering.png)

**Denied (Security) while the HR user was outside the group:**

![gpresult with the policy denied by security filtering](../screenshots/gpo/06-gpresult-denied-security.png)

## Troubleshooting

**The block didn't come back after I added the user to the group.** The group was on the user's Member Of tab, but `gpresult` didn't list it for the current sign-in. I re-added the user and restarted CLIENT01, and the policy applied. The likely cause is that the sign-in was still using the old group list, since membership loads at sign-in.

![gpresult with the policy applied after a restart](../screenshots/gpo/07-gpresult-applied-after-restart.png)

[Back to the README](../README.md)
