# Module 08 — Stashing, Worktrees & Tagging Releases | Notes

---

## Stash Stack Model

Think of `git stash` like a **clipboard stack** for work-in-progress changes:

```text
Working Dir (dirty) ──(git stash push -u -m "wip")──> Stash Stack:
                                                      ┌───────────────────────────┐
                                                      │ stash@{0}: wip            │ <── Top (pop/apply)
                                                      │ stash@{1}: older experiment│
                                                      └───────────────────────────┘
```

> [!TIP]
> If restoring a stash causes conflicts with newer commits on your branch, run `git stash branch <new-branch-name>`! It creates a fresh branch at the exact commit where the stash was created, applies your stash cleanly, and drops the stash entry.

---

## Worktree Architecture

```text
~/projects/
 ├── my-app/             (main branch — .git lives here)
 └── my-app-hotfix/      (hotfix branch — .git is a link file pointing to ../my-app/.git)
```

> [!IMPORTANT]
> Git forbids checking out the **same branch** in two different worktrees simultaneously to prevent index/HEAD corruption. Each worktree must be on its own branch (or detached HEAD).

---

## Semantic Versioning (`vMAJOR.MINOR.PATCH`)

| Version Part | When to Increment | Example |
|--------------|-------------------|---------|
| **MAJOR** (`1.x.x` → `2.0.0`) | Breaking API/behavior changes | `v2.0.0` |
| **MINOR** (`x.1.x` → `x.2.0`) | Backward-compatible new features | `v1.4.0` |
| **PATCH** (`x.x.1` → `x.x.2`) | Backward-compatible bug fixes | `v1.4.2` |

---

## Quick Reference Table

| Command | Purpose |
|---------|---------|
| `git stash push -u -m "msg"` | Stashes tracked + untracked changes with a label |
| `git stash list` | Lists all saved stashes |
| `git stash show -p stash@{0}` | Previews full diff inside a stash |
| `git stash pop` / `apply` | Restores top stash (with / without removing it) |
| `git stash drop stash@{0}` | Deletes a specific stash |
| `git worktree add <path> -b <br>` | Opens a new branch in a linked directory |
| `git worktree remove <path>` | Removes a linked worktree cleanly |
| `git tag -a v1.0.0 -m "msg"` | Creates an annotated release tag |
| `git push origin --tags` | Pushes local tags to remote |
