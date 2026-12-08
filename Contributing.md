# Contributing

The real docs live in the [repo](https://github.com/NotReallyMeButKinda/cp/tree/main), and the wiki only points to them. Edit the repo files, not copies here.

## Where things go
| Path | Contents |
|---|---|
| [`README.md`](https://github.com/NotReallyMeButKinda/cp/blob/main/README.md) | Overview and where to start |
| [`INFO.md`](https://github.com/NotReallyMeButKinda/cp/blob/main/INFO.md) | Resource index per OS and the AI-ban warning. Add new resources here |
| [`Windows/`](https://github.com/NotReallyMeButKinda/cp/tree/main/Windows) | Windows 10/11 scripts and notes |
| [`artificiale/`](https://github.com/NotReallyMeButKinda/cp/tree/main/artificiale) | Study docs: `general/`, `cisco/`, `windows/`, `windows-server/`, `linux/`, `scripts/` |

## Rules
- New docs go in the matching folder under `artificiale/` and get a row in
  [`artificiale/README.md`](https://github.com/NotReallyMeButKinda/cp/blob/main/artificiale/README.md).
- Commands must be accurate and safe on a competition image. Warn before anything that can lock
  someone out (PAM, lockout policy, RDP/SSH) or break a service the README might need.
- Linux commands target Ubuntu / Mint / Debian. PowerShell targets Windows PowerShell 5.1 as Administrator.
- Keep it plain and short: it's read under time pressure.
- Mark anything made with AI, and keep the AI-ban warning in the docs.
- If you add a wiki page, also add it to `_Sidebar`.
