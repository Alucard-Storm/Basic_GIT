# Module 06 — Remote Repositories & Team Collaboration | Notes

---

## Local vs Remote-Tracking vs Remote Server

```text
YOUR MACHINE                                        GITHUB / SERVER
┌──────────────────────────────┐                    ┌──────────────────┐
│ Working Dir & Local Branches │                    │  Remote Repo     │
│        main                  │                    │    main          │
│         │                    │                    │     ▲            │
│    (git merge)               │                    │     │ (git push) │
│         ▲                    │                    │     │            │
│  Remote-Tracking Branch      │ <──(git fetch)───  │  Remote Branches │
│     origin/main              │                    │                  │
└──────────────────────────────┘                    └──────────────────┘
```

- **`git fetch`** updates `origin/main` only.
- **`git pull`** = `git fetch` + `git merge origin/main` (or `git rebase` if configured).

---

## The Open-Source Fork & Pull Request Workflow

```text
Original Repo (upstream)  ──(fork on GitHub)──>  Your Fork (origin)
        │                                                ▲
        │ (git fetch upstream)                           │ (git push origin feat/x)
        ▼                                                │
  Local Clone <─────────(Open Pull Request)──────────────┘
```

1. Fork the project on GitHub/GitLab.
2. Clone your fork (`git clone ...` → sets `origin`).
3. Add original repo as upstream: `git remote add upstream <original-url>`.
4. Branch from updated `main`, commit, push to `origin`, and open a Pull Request.

> [!TIP]
> Configure `git config --global pull.rebase true` (or use `git pull --rebase`) to avoid cluttered "Merge branch 'main' of ..." commits every time you pull teammate changes before pushing.

> [!IMPORTANT]
> Set `git config --global fetch.prune true` so deleted branches on GitHub don't linger forever as stale `origin/old-branch` refs locally.

---

## Quick Reference Table

| Command | Purpose |
|---------|---------|
| `git clone <url>` | Downloads repository and sets `origin` |
| `git remote add <name> <url>` | Registers a new remote connection |
| `git remote -v` | Displays fetch/push URLs for all remotes |
| `git fetch --prune` | Fetches updates and removes deleted remote refs |
| `git pull --rebase` | Fetches and replays local commits on top of remote |
| `git push -u origin <branch>` | Pushes branch and sets upstream tracking link |
| `git push origin --delete <branch>` | Deletes a branch from the remote server |
