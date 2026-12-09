# Module 05 — Merging & Resolving Merge Conflicts | Notes

---

## Fast-Forward vs 3-Way Merge

```text
1. FAST-FORWARD MERGE (main hasn't moved)
Before:  C1 <── C2 (main) <── C3 <── C4 (feature)
After:   C1 <── C2 <── C3 <── C4 (main, feature)   [Pointer just slides forward]

2. 3-WAY MERGE (both branches diverged from Base C2)
Before:        ┌── C3 (main)
         C1 <── C2 (Merge Base)
               └── C4 (feature)

After:         ┌── C3 ──────┐
         C1 <── C2          ├── C5 (Merge Commit, main)
               └── C4 ──────┘
```

---

## How 3-Way Merge Decides What Conflicts

Git compares **Base (`C2`)**, **Ours (`C3`)**, and **Theirs (`C4`)**:

| Base | Ours (`HEAD`) | Theirs (Incoming) | Result |
|------|---------------|-------------------|--------|
| `A` | `A` | `B` | Auto-picks `B` (only theirs changed) |
| `A` | `B` | `A` | Auto-picks `B` (only ours changed) |
| `A` | `B` | `B` | Auto-picks `B` (both made identical change) |
| `A` | `B` | `C` | **CONFLICT!** Both changed differently |

> [!TIP]
> Enable **diff3** conflict style globally (`git config --global merge.conflictstyle diff3` or `zdiff3` in Git 2.35+). It adds a `||||||| merged common ancestors` section showing the **original base code**, making complex conflicts dramatically easier to understand!

---

## Pro Tool: `git rerere` ("Reuse Recorded Resolution")

If you frequently resolve the same conflict (e.g., on long-lived branches), enable:
```bash
git config --global rerere.enabled true
```
Git remembers how you resolved a specific conflict hunk and automatically applies that resolution if the exact conflict happens again!

---

## Quick Reference Table

| Command | Action |
|---------|--------|
| `git merge <branch>` | Merges `<branch>` into current branch |
| `git merge --no-ff <branch>` | Always creates a merge commit |
| `git merge --squash <branch>` | Combines all branch commits into staged changes (no merge parent) |
| `git merge --abort` | Cancels an in-progress conflicted merge |
| `git checkout --ours <file>` | Accepts current branch's entire version of a conflicted file |
| `git checkout --theirs <file>` | Accepts incoming branch's entire version of a conflicted file |
| `git diff --check` | Scans for leftover conflict markers before committing |
