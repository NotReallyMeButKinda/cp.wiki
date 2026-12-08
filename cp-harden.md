# cp-harden.sh

A menu-driven practice script for **Debian / Linux Mint** VMs: [artificiale/scripts/cp-harden.sh](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/scripts/cp-harden.sh).
For Windows, see [[cp-harden.ps1|cp-harden-ps1]].

> ⚠️ **Practice only.** The script was made with an AI assistant, so CP19 rule 3010.4 bans it
> during competition rounds. Use it on practice images to learn what to look for, then do the
> same things by hand with the [Linux checklist](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/linux/checklist.md).

## Run it
```bash
chmod +x cp-harden.sh
sudo ./cp-harden.sh --dry-run    # finds problems, changes nothing
sudo ./cp-harden.sh              # for real
```
Run the dry run with `sudo` too, otherwise most checks can't read what they need.

## Swipe controls
| Key | Action |
|---|---|
| ← / `a` / `h` | remove / fix (swipe left) |
| → / `d` / `l` | keep / skip (swipe right) |
| `u` | undo the last swipe |
| `q` | finish and go to the review screen |

Nothing changes until you type `yes` on the review screen. Edited files are backed up to
`/root/cp-backups/<time>/`, and removed files are moved there instead of deleted.
Everything is logged to `/var/log/cp-harden.log`.

## Menu
| # | Option | What it does |
|---|---|---|
| 1 | Swipe users | Unauthorized users, hidden UID 0 accounts, system accounts that can log in |
| 2 | Swipe admins | Removes unauthorized admins, adds the README's admins, checks sudoers for `NOPASSWD` |
| 3 | Swipe apps | FTP, remote access, torrents, games, servers, hacking tools, snaps, flatpaks |
| 4 | Swipe files | Music/video, password lists, card/SSN data, pictures |
| 5 | APT repos | Repos locked to an old release, snapshot mirrors, pins, held packages |
| 6 | Password & login | login.defs, password aging, nullok, complexity, history, lockout, guest login, autologin |
| 7 | Firewall, updates, kernel | ufw, auto-updates, pending updates, sysctl, AppArmor, auditd, Ctrl+Alt+Del |
| 8 | Services & SSH | Risky running services, SSH settings, authorized_keys |
| 9 | Backdoors & permissions | Cron, unknown services, rc.local, ld.so.preload, aliases, hosts, SUID, listeners, file permissions |
| 10 | Run all checks | Options 6–9 together |
| 11 | View log | Last 40 lines of the log |

## Safety
- It never deletes `root` or the account you're running it from.
- FTP, remote access, file sharing and server apps get a "check the README" warning.
- Account lockout (faillock) is **not** changed automatically: a PAM typo can lock everyone out.
  The card points you to the checklist instead.
- SSH changes are checked with `sshd -t` and rolled back if they'd break SSH.
- Sudoers changes are checked with `visudo` first.
