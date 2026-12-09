# Module 02 — Initializing Repositories & Three-Tree Workflow | Notes

---

## The Three-Tree Architecture

Think of shipping a package from a workshop:
- **Working Directory** = Your **workbench** where tools and parts are scattered as you build.
- **Staging Area (Index)** = The **shipping box** where you carefully place only the finished items ready to ship.
- **Local Repository** = The **sealed, labeled archive** of shipped packages stored permanently.

```text
┌───────────────────┐     git add      ┌───────────────────┐    git commit    ┌───────────────────┐
│ Working Directory │ ───────────────> │   Staging Area    │ ───────────────> │ Local Repository  │
│  (Your disk files)│                  │   (.git/index)    │                  │  (.git/objects)   │
└───────────────────┘                  └───────────────────┘                  └───────────────────┘
         ▲                                                                             │
         └────────────────────────── git restore / checkout ───────────────────────────┘
```

---

## File Lifecycle States

```text
  Untracked ──(git add)──> Staged ──(git commit)──> Unmodified
                                                        │
                            ┌────────(edit file)────────┘
                            ▼
                         Modified ──(git add)──> Staged
```

---

## Staging Specific Hunks with `git add -p`

If you edited two unrelated things in the same file, you don't have to commit them together! Run:
```bash
git add -p app.py
```
Git prompts you for each chunk ("hunk"):
- `y` = stage this hunk
- `n` = do not stage this hunk
- `s` = split into smaller hunks
- `q` = quit

> [!WARNING]
> Never commit `.env`, API keys, private SSH keys, or large compiled binaries. Once committed, secrets remain in Git history even if deleted in a later commit! Always configure `.gitignore` *before* your first `git add .`.

> [!NOTE]
> Git tracks **content, not empty directories**. If you need an empty folder to exist in a repo, place an empty placeholder file inside it (commonly named `.gitkeep`).

---

## Quick Reference Table

| Command | Action |
|---------|--------|
| `git init` | Initializes a new `.git` repository in current folder |
| `git status` / `git status -s` | Shows working tree & staging status (full / compact) |
| `git add <file>` | Stages a file or directory |
| `git add -p` | Interactively stages individual hunks |
| `git rm --cached <file>` | Stops tracking a file while keeping it on disk |
| `git commit -m "msg"` | Records staged snapshot with inline message |
| `git commit --amend` | Updates the most recent commit (message or staged files) |
