# Module 07 — Undoing Mistakes: Restore, Reset & Revert | Notes

---

## The Three Reset Modes Across the Three Trees

Imagine moving `HEAD` backward by 1 commit (`git reset <mode> HEAD~1`):

```text
Mode       HEAD / Branch   Staging Area (Index)   Working Directory
────────────────────────────────────────────────────────────────────
--soft     Moved back      Unchanged (Staged)     Unchanged
--mixed    Moved back      Reset to HEAD~1        Unchanged (Modified)
--hard     Moved back      Reset to HEAD~1        Reset to HEAD~1 (WIPED!)
```

---

## `reset` vs `revert` Decision Flowchart

```text
Has the commit already been pushed to a shared branch?
   │
   ├── YES ──> Use: git revert <hash>
   │           (Creates a NEW inverse commit; safe for teammates!)
   │
   └── NO  ──> Use: git reset --soft / --mixed / --hard <hash>
               (Rewrites local history cleanly before pushing)
```

> [!CAUTION]
> **Uncommitted changes** discarded with `git restore <file>`, `git reset --hard`, or `git clean -fd` were **never stored in `.git/objects`**—Git cannot recover them! Think twice (or `git stash`) before running destructive resets or cleans.

> [!TIP]
> Need to undo just the *last* commit message typo or forgot to include one small file? Run:
> ```bash
> git add forgotten_file.py
> git commit --amend
> ```
> This replaces the previous local commit in place without creating a noisy "oops forgot file" commit.

---

## Quick Reference Table

| Goal | Command |
|------|---------|
| Discard edits in a tracked file | `git restore <file>` |
| Unstage a file (keep edits) | `git restore --staged <file>` |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commit, keep changes unstaged | `git reset HEAD~1` |
| Completely discard last commit & edits | `git reset --hard HEAD~1` |
| Safely undo a pushed commit | `git revert <commit-hash>` |
| Preview / delete untracked files | `git clean -n` / `git clean -fd` |
