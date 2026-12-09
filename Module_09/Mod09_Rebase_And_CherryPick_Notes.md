# Module 09 — Rebasing, Cherry-Pick & Interactive Cleanup | Notes

---

## Merge vs Rebase Topology

```text
BEFORE (Both branches diverged from C1):
        C1 <── C2 (main)
         ^
         └──── C3 <── C4 (feat)

MERGE (Preserves exact branching history):
        C1 <── C2 <─────── C5 (Merge Commit, main)
         ^                 │
         └──── C3 <── C4 ──┘

REBASE (Linear history — C3' and C4' have NEW hashes!):
        C1 <── C2 (main) <── C3' <── C4' (feat)
```

---

## Interactive Rebase Cheat Sheet (`git rebase -i HEAD~4`)

```text
pick   a1b2c3d feat: initial parser
fixup  d4e5f6a fix typo in parser        <-- Melds into a1b2c3d, drops message
reword 7g8h9i0 feat: add CLI flags       <-- Pauses to let you rewrite message
drop   0j1k2l3 debug: temp print logs    <-- Deletes commit completely
```

> [!TIP]
> Enable **autosquash**! If you make a quick fix commit while working, commit it with:
> ```bash
> git commit --fixup <target-commit-hash>
> ```
> Then run `git rebase -i --autosquash main`—Git automatically reorders and marks it as `fixup` right under the target commit!

> [!IMPORTANT]
> If a rebase hits conflicts across multiple commits, resolve each step carefully (`git add <file>` then `git rebase --continue`), or bail out safely back to the exact pre-rebase state at any moment with `git rebase --abort`.

---

## Quick Reference Table

| Command | Purpose |
|---------|---------|
| `git rebase <base>` | Replays current branch commits onto `<base>` |
| `git rebase -i HEAD~N` | Opens interactive editor for the last `N` commits |
| `git rebase --continue / --abort` | Continues after conflict fix / cancels rebase |
| `git rebase --onto main old_base feat` | Moves `feat` commits (after `old_base`) onto `main` |
| `git cherry-pick <hash>` | Copies a single commit onto current branch |
| `git push --force-with-lease` | Safely force-pushes a rebased feature branch |
