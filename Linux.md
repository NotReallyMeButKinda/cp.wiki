# Linux (Ubuntu / Linux Mint / Debian)

> **AI is banned during CyberPatriot rounds** (CP19 rule 3010.4). This material was made with help from AI: study it *before* a round, never use it during one. See [[Rules and AI]].

| Doc | What it covers |
|---|---|
| [checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md) | Full hardening checklist with commands |
| [forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/forensics.md) | Bash commands for forensics questions |
| [scored items](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/scored-items.md) | Tick-off list of commonly scored problems |

## Checklist sections
1. [Forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#1-forensics)
2. [Users and groups](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#2-users-and-groups)
3. [Password policy](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#3-password-policy): careful, PAM mistakes can lock you out
4. [Updates](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#4-updates)
5. [Firewall](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#5-firewall)
6. [Services](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#6-services)
7. [Prohibited software](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#7-prohibited-software)
8. [Prohibited files](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#8-prohibited-files)
9. [SSH](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#9-ssh-if-required)
10. [Persistence / backdoors](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#10-persistence--backdoors)
11. [File permissions](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md#11-file-permissions-often-scored)
12. Kernel / network hardening (sysctl)
13. Application configs (Apache, vsftpd, Samba, MySQL, PHP)
14. Misc points seen before

## Practice script
[[cp-harden]] is a menu script for practice VMs that walks you through most of the checklist,
swipe-style. **Practice only**: it was made with AI, so it can't be used in a round.
