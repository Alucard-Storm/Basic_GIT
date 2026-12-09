# Module 10 — Recovery & Debugging: Reflog & Bisect | Notes

---

## How Reflog Rescues "Deleted" Commits

Think of `git reflog` as a **dashcam recording every turn you made**, even if you erased the map markers:

```text
1. Normal commit C2:     main ──> C2
2. git reset --hard C1:  main ──> C1     (C2 seems gone in git log!)

Inside git reflog:
  HEAD@{0}: reset: moving to HEAD~1  --> C1
  HEAD@{1}: commit: important work   --> C2  <-- STILL ALIVE HERE!

3. Recovery:
  git switch -c rescued HEAD@{1}     (or git reset --hard HEAD@{1})
```

> [!NOTE]
> You can even use relative time syntax with reflog! Try `git show main@{yesterday}` or `git show HEAD@{"2 hours ago"}` to see where your branch pointed at a specific time.

---

## Binary Search with `git bisect`

```text
Commits:  [1:good] ── [2] ── [3] ── [4] ── [5] ── [6] ── [7] ── [8:bad]
                                      ▲
Step 1: Git tests midpoint [4] ───────┘ (say: good)
Step 2: Git tests midpoint [6] ──────────────> (say: bad)
Step 3: Git tests midpoint [5] ─────────> (say: good)
Result: Commit [6] is the FIRST bad commit!
```

> [!TIP]
> If a commit during `git bisect` fails to compile for an unrelated reason, run `git bisect skip` (or exit `125` in an automated script) so Git picks a nearby commit instead of mislabeling it.

---

## Quick Reference Table

| Command | Purpose |
|---------|---------|
| `git reflog` | Shows chronological `HEAD` movement history |
| `git reflog <branch>` | Shows movement history for a specific branch |
| `git switch -c rescue HEAD@{N}` | Creates a new branch at a past reflog entry |
| `git bisect start <bad> <good>` | Starts binary search between known bad and good commits |
| `git bisect good` / `bad` / `skip` | Marks the currently checked-out midpoint |
| `git bisect run <script>` | Automates binary search using a test script |
| `git bisect reset` | Exits bisect mode and returns to original branch |
