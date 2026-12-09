# Module 04 — Branching Fundamentals & HEAD Pointer | Notes

---

## Branches as Lightweight Pointers

Think of commits as **linked pearls on a chain**, where each commit points *backward* to its parent. Branches are simply **sticky-note labels** attached to specific pearls, and `HEAD` is a **You Are Here** arrow pointing to one sticky note.

```text
Normal State (HEAD attached to feature/login):

  [Commit C1] <── [Commit C2] <── [Commit C3]
                       ▲               ▲
                     main        feature/login
                                       ▲
                                      HEAD
```

When you run `git switch main`, Git simply moves the `HEAD` arrow to `main` and updates your Working Directory files to match `C2`.

---

## Detached HEAD Visualized

```text
Detached HEAD State (after: git switch --detach C2):

  [Commit C1] <── [Commit C2] <── [Commit C3]
                       ▲               ▲
                      HEAD        feature/login
```

If you make a new commit `C4` while detached, no branch points to `C4`:
```text
  [Commit C1] <── [Commit C2] <── [Commit C3] (feature/login)
                       ▲
                  [Commit C4] <-- HEAD (Orphaned if you switch away!)
```

> [!WARNING]
> If you switch back to `main` from a detached `HEAD` without creating a branch, `C4` becomes unreachable in normal logs and will eventually be garbage-collected (though `git reflog` keeps it recoverable for ~30–90 days). Always run `git switch -c <new-branch>` to keep detached work!

---

## Branch Naming Conventions (Industry Best Practices)

| Prefix | Use Case | Example |
|--------|----------|---------|
| `feat/` or `feature/` | New features | `feat/oauth-login` |
| `fix/` or `bugfix/` | Bug fixes | `fix/null-pointer-cart` |
| `hotfix/` | Urgent production fixes | `hotfix/payment-timeout` |
| `docs/` | Documentation updates | `docs/api-readme` |
| `chore/` | Build, dependencies, tooling | `chore/upgrade-deps` |

---

## Quick Reference Table

| Command | Action |
|---------|--------|
| `git branch` | Lists local branches (`-a` includes remotes) |
| `git branch <name>` | Creates a branch without switching to it |
| `git switch <name>` | Switches to an existing branch |
| `git switch -c <name>` | Creates and switches to a new branch |
| `git switch -` | Toggles back to the previously checked-out branch |
| `git branch -m <new>` | Renames the current branch |
| `git branch -d / -D <name>` | Safe delete / Force delete branch |
