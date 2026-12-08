# cp wiki

CyberPatriot training material: checklists, study notes and helper scripts for hardening the
competition images (Windows 10/11, Windows Server, Linux) and for the Cisco / Packet Tracer part.

> **AI is banned during CyberPatriot rounds** (CP19 rule 3010.4). This material was made with help from AI: study it *before* a round, never use it during one. See [[Rules and AI]].

## Where to start

1. **[[Getting Started]]**: how a round works, how to split the team, what to do first.
2. **[[Rules and AI]]**: what you can and can't use in a round. Read this before anything else.
3. Pick your image:

| Image | Wiki page | Checklist | Forensics | Final sweep |
|---|---|---|---|---|
| Windows 10/11 | [[Windows]] | [checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/checklist.md) | [forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/forensics.md) | [scored items](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/scored-items.md) |
| Windows Server 2019/2022 | [[Windows Server]] | [checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows-server/checklist.md) | [forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/forensics.md) | [scored items](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows-server/scored-items.md) |
| Linux (Ubuntu / Mint / Debian) | [[Linux]] | [checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md) | [forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/forensics.md) | [scored items](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/scored-items.md) |
| Cisco | [[Cisco]] | [networking basics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/cisco/networking-basics.md) | | [Packet Tracer guide](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/cisco/packet-tracer.md) |

## The 10 rules that win most points

1. **Read the README on the desktop twice.** It lists authorized users, admins, required services and software.
2. **Do the forensics questions first.** Fixing the image can destroy the evidence.
3. **Never delete or disable your own account.**
4. **Don't remove critical services** the README names.
5. **Check the scoring report often.** If points go *down*, undo the last thing you did.
6. **Users and groups are easy points.**
7. **Password / lockout / audit policy** is almost always scored.
8. **Updates**: OS, auto-update settings, and the apps the README mentions.
9. **Hunt for prohibited files and hacking tools.**
10. **Firewall on, remote access off** unless the README needs it.

The docs live in the repo (wiki pages link to them), so there's only one copy to keep up to date.
See [[Contributing]] to add or fix something.
