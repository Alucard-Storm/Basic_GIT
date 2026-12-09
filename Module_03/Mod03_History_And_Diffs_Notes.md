# Module 03 — Inspecting History & Comparing Changes | Notes

---

## Visual Guide to `git diff` Scopes

```text
┌───────────────────┐                  ┌───────────────────┐                  ┌───────────────────┐
│ Working Directory │                  │   Staging Area    │                  │    HEAD Commit    │
└─────────┬─────────┘                  └─────────┬─────────┘                  └─────────┬─────────┘
          │<─────────  git diff  ───────────────>│                                      │
          │                                      │<──── git diff --staged / --cached ──>│
          │<─────────────────────────────  git diff HEAD  ─────────────────────────────>│
```

---

## Anatomy of a Unified Diff

```diff
diff --git a/app.py b/app.py
index 83db48f..bf2c1a0 100644
--- a/app.py              <-- Old version (-)
+++ b/app.py              <-- New version (+)
@@ -1,3 +1,4 @@           <-- Line range: old (line 1, 3 lines) -> new (line 1, 4 lines)
 def greet():
-    print("Hi")          <-- Removed line
+    print("Hello")       <-- Added line
+    return True          <-- Added line
```

---

## Power Filters for `git log`

| Filter / Flag | What It Shows |
|---------------|---------------|
| `git log --oneline -n 10` | Last 10 commits, one line each |
| `git log --graph --all --oneline` | ASCII branch & merge topology across all branches |
| `git log --follow -p -- file.py` | Full patch history of a file even across renames |
| `git log --since="2 weeks ago" --author="Alice"` | Commits by Alice in the last 2 weeks |
| `git log -S "API_KEY"` | Commits that added or deleted `"API_KEY"` in code |
| `git shortlog -sn` | Ranked summary of commit counts per contributor |

> [!TIP]
> Use `git diff --word-diff` when reviewing prose, Markdown, or long configuration lines—it highlights only the changed words inline instead of entire lines.

> [!NOTE]
> For `git blame`, passing `-w` (`git blame -w file.py`) ignores whitespace-only edits so formatting changes don't hide the real author of the logic.
