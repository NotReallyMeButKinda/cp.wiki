# Windows 10/11

> **AI is banned during CyberPatriot rounds** (CP19 rule 3010.4). This material was made with help from AI: study it *before* a round, never use it during one. See [[Rules and AI]].

| Doc | What it covers |
|---|---|
| [checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/checklist.md) | Full hardening checklist with commands |
| [forensics](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/forensics.md) | PowerShell commands for forensics questions (also used on Server) |
| [scored items](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/scored-items.md) | Tick-off list of commonly scored problems |

## Checklist sections
Forensics · Users and groups · Account policies · Audit policy · Security Options · Updates ·
Defender · Firewall · Services · Remote access · Shares · Prohibited software & files ·
Persistence / backdoors · Browser hardening

## Scripts in [`Windows/`](https://github.com/NotReallyMeButKinda/cp/tree/main/Windows)
| File | What it does |
|---|---|
| `Windows_process.txt` | Step-by-step order of work |
| `password_config.txt` | `net accounts` password / lockout commands |
| `revencrypt.ps1` | Complexity on, reversible encryption off (backup in `C:\Temp\secpol.bak`) |
| `vidaud.ps1` | Find audio/video files in `C:\Users` |
| `wordlist_finder.ps1` | Search apps/processes/services/tasks/files for `words.txt` hits |
| `words.txt` | Wordlist of hacking tools / malware names |

Also: [[cp-harden.ps1|cp-harden-ps1]], the Windows version of the menu/swipe script (practice only).

Run PowerShell scripts as Administrator (Windows PowerShell 5.1). If scripts are blocked:
`Set-ExecutionPolicy -Scope Process Bypass`. Known issues are listed in
[artificiale/README.md](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/README.md#notes-on-the-existing-scripts-in-windows).
