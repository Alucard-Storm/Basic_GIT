# Module 01 — Introduction, Installation & Configuration | Notes

---

## What is Version Control?

Think of Git like **save points (checkpoints) in a video game**:
- Without version control, you save files as `report_final.docx`, `report_final_v2.docx`, `report_REALLY_FINAL.docx`.
- With Git, you edit **one** clean project folder and create named **snapshots** (commits) whenever you reach a working milestone.
- If a new experiment breaks everything, you load an earlier save point—or create an alternate timeline (**branch**) to test ideas safely.

---

## Centralized vs Distributed Version Control

```text
CENTRALIZED (SVN)                        DISTRIBUTED (Git)
  ┌────────────────┐                       ┌────────────────┐
  │ Central Server │                       │ Remote Server  │
  │ [Full History] │                       │ [Full History] │
  └───────┬────────┘                       └───────┬────────┘
          │                                        │
    ┌─────┴─────┐                            ┌─────┴─────┐
    ▼           ▼                            ▼           ▼
┌───────┐   ┌───────┐                  ┌──────────┐ ┌──────────┐
│ Dev A │   │ Dev B │                  │  Dev A   │ │  Dev B   │
│(Files)│   │(Files)│                  │[Full Repo│ │[Full Repo│
└───────┘   └───────┘                  │+ History]│ │+ History]│
                                       └──────────┘ └──────────┘
```

---

## Configuration Hierarchy (Precedence)

```text
  System Config  (/etc/gitconfig)          Lowest priority
        │
        ▼  overridden by
  Global Config  (~/.gitconfig)            User-wide defaults
        │
        ▼  overridden by
  Local Config   (.git/config)             Repository-specific
        │
        ▼  overridden by
  CLI Flag       (git -c key=value ...)    Single-command override
```

> [!TIP]
> Use `includeIf` in `~/.gitconfig` to automatically switch `user.email` based on folder path (e.g., personal projects in `~/Personal/` vs work projects in `~/Work/`).

```ini
# ~/.gitconfig
[user]
    name = Your Name
    email = personal@example.com

[includeIf "gitdir:~/Work/"]
    path = ~/.gitconfig-work
```

> [!IMPORTANT]
> Never leave `core.autocrlf` unconfigured on mixed Windows/Linux teams—otherwise entire files will show false diffs where every line appears changed solely due to `\r\n` vs `\n`.

---

## Quick Reference Table

| Command | Scope / Purpose |
|---------|-----------------|
| `git --version` | Displays installed Git version |
| `git config --global user.name "..."` | Sets author name globally |
| `git config --global user.email "..."` | Sets author email globally |
| `git config --local user.email "..."` | Overrides email for current repo only |
| `git config --list --show-origin` | Shows all settings and their file paths |
| `git config --global --unset key` | Removes a global configuration key |
| `git help <command>` | Opens manual page for any Git command |
