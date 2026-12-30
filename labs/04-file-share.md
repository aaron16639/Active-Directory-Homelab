# Lab 4: Group-locked file share

**Goal:** share a folder that only HR can use, and recover a deleted file from it.

## What I built

- **HR-Files-Modify**, a security group with the HR user as its only member
- **\\\\DC01\HR-Files**, a shared folder on DC01
- **A shadow copy** of the drive, taken by hand

| Permission | Who | Access |
| --- | --- | --- |
| Share | Authenticated Users | Change and Read |
| NTFS | HR-Files-Modify | Modify |
| NTFS | Administrators, SYSTEM, CREATOR OWNER | Kept |
| NTFS | Users | Removed |

## Why the rule is on NTFS

Over the network, a user has to pass both the share and NTFS permissions, and the stricter one wins. Someone signed in on the server itself skips the share permissions. Putting the HR-only rule on NTFS covers both cases.

![HR-Files-Modify group members](../screenshots/fileshare/01-hr-files-modify-members.png)

## How I proved it

| Test | Result |
| --- | --- |
| HR user opens and edits a file | The edit saved |
| Help desk user opens the share | "You do not have permission" |
| HR user deletes the file, then recovers it from Previous Versions | The file came back with the edit in it |

**The HR user opens the share:**

![HR user opens the HR-Files share](../screenshots/fileshare/02-hr-user-opens-share.png)

**The help desk user is denied:**

![Help desk user denied access to HR-Files](../screenshots/fileshare/03-help-desk-denied.png)

**Previous Versions, used to recover the deleted file:**

![Previous Versions of HR-Files](../screenshots/fileshare/04-previous-versions.png)

## Troubleshooting

**The group had the wrong access.** The group is called HR-Files-Modify, but its NTFS entry said Read & execute, which is where a new entry starts. The name is only a label, so I changed the permission to Modify.

![NTFS permissions before the fix](../screenshots/fileshare/05-ntfs-before-modify.png)

## What I'd do differently at work

- Put the share on a separate file server, not on a domain controller.
- Keep a real backup. A shadow copy is on the same drive as the files, so a dead drive loses both.

[Back to the README](../README.md)
