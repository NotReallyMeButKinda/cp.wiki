# cp-harden.ps1

The Windows version of [[cp-harden]], for **Windows 10/11 and Windows Server 2019/2022**:
[artificiale/scripts/cp-harden.ps1](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/scripts/cp-harden.ps1).
Same menu, same swipe keys.

> ⚠️ **Practice only.** The script was made with an AI assistant, so CP19 rule 3010.4 bans it
> during competition rounds. Use it on practice images, then do the same things by hand with the
> [Windows checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/windows/checklist.md).

> ⚠️ **Not tested on a real image yet.** Try `-DryRun` first and tell us what breaks.

## Run it
Open PowerShell with **Run as Administrator** (not PowerShell ISE), then:
```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\cp-harden.ps1 -DryRun    # finds problems, changes nothing
.\cp-harden.ps1            # for real
```

## Swipe controls
| Key | Action |
|---|---|
| ← / `A` / `H` | remove / fix (swipe left) |
| → / `D` / `L` | keep / skip (swipe right) |
| `U` | undo the last swipe |
| `Q` | finish and go to the review screen |

Nothing changes until you type `yes` on the review screen. Registry keys, the security policy
and files are backed up to `C:\Temp\cp-backups\<time>\`. Removed files are moved there, not deleted.
Everything is logged to `C:\Temp\cp-harden.log`.

## Menu
| # | Option | What it does |
|---|---|---|
| 1 | Swipe users | Local users, or AD users on a domain controller. Flags no-password, hidden and `$` accounts |
| 2 | Swipe admins | Removes unauthorized admins, adds the README's admins, checks Remote Desktop Users / Backup Operators etc. and dangerous user rights |
| 3 | Swipe apps | FTP, remote access, torrents, games, servers, hacking tools, Store games |
| 4 | Swipe files | Music/video, password lists, card/SSN data, pictures |
| 5 | Windows Update | Paused or deferred updates, pinned old version, WSUS server, update services disabled, no recent updates |
| 6 | Password & login | Blank passwords, Guest/Administrator, autologon, password/lockout policy, audit policy, security options, UAC, screen lock |
| 7 | Firewall, Defender, system | Firewall profiles, suspicious allow rules, Defender settings and exclusions, SmartScreen, SMBv1, AutoPlay |
| 8 | Services & remote access | Risky services, RDP and NLA, Remote Assistance, shares, Windows features |
| 9 | Backdoors & permissions | Scheduled tasks, Run keys, Startup folders, services, sticky keys / IFEO, Winlogon, AppInit, WMI, PowerShell profiles, hosts, listeners, system folder permissions |
| 10 | Run all checks | Options 5–9 together |
| 11 | View log | Last 40 lines of the log |

## Safety
- It never deletes the built-in accounts or the account you're running it from.
- FTP, remote access, server apps, services and shares get a "check the README" warning.
- It warns before disabling the built-in Administrator and before changes that can break RDP or old shares.
- The blank-password test counts as one wrong password for each user.
- On a domain controller, Group Policy may undo some changes. User rights there are a to-do item, not changed automatically.
