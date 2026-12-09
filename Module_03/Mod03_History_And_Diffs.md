# Module 03 — Inspecting History & Comparing Changes

**Track:** Git Basics to Master (Part I: Fundamentals)  
**Level:** Beginner  

---

## 1. Aim
To inspect repository commit history with `git log`, compare differences across the Three Trees using `git diff`, inspect individual commits with `git show`, and audit line-level authorship using `git blame`.

## 2. Theory
Recording commits is only half of version control; **reading history and diffs** is how developers review code, debug regressions, and understand why code exists.

Key inspection tools:
- **`git log`**: Displays commit history starting from `HEAD` backwards. Supports compact views (`--oneline`), branch trees (`--graph --decorate --all`), patch diffs (`-p`), file statistics (`--stat`), and filters (`--author`, `--since`, `--grep`).
- **`git diff`**: Compares snapshots line by line:
  - `git diff` (no args): Working Directory vs Staging Area (unstaged changes).
  - `git diff --staged` (or `--cached`): Staging Area vs `HEAD` (what will be committed next).
  - `git diff <commit1> <commit2>`: Compares any two commits or branches.
- **`git show <commit>`**: Prints commit metadata plus the exact diff introduced by that commit.
- **`git blame <file>`**: Annotates every line of a file with the commit hash, author, and timestamp of the last commit that modified it.

---

## 3. Hands-On Implementation

Continue inside `git-lab-02` (or create a fresh repository with 3 commits):

```bash
# 1. Create a file and make a couple of edits for rich history
cat << 'EOF' > calculator.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
EOF
git add calculator.py
git commit -m "feat: add basic add and subtract functions"

# 2. Modify calculator.py (leave unstaged) and stage another file
cat << 'EOF' >> calculator.py

def multiply(a, b):
    return a * b
EOF
echo "Calculator v1.0" >> README.md
git add README.md

# 3. Compare Working Directory vs Staging Area (shows calculator.py changes)
git diff

# 4. Compare Staging Area vs HEAD (shows README.md changes)
git diff --staged

# 5. Stage and commit calculator.py
git add calculator.py
git commit -m "feat: add multiply function"

# 6. Inspect commit history in various formats
git log --oneline --graph --decorate
git log --stat -n 2
git log -p -n 1

# 7. Inspect a specific commit and compare two commits
git show HEAD
git diff HEAD~1 HEAD

# 8. Annotate line-by-line authorship
git blame calculator.py
```

---

## 4. Expected Output

```text
$ git diff --staged
diff --git a/README.md b/README.md
index 3b18e51..94a2b7c 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
 # Git Lab 02
+Calculator v1.0

$ git log --oneline --graph --decorate
* 9f4e21a (HEAD -> main) feat: add multiply function
* 4c8d10b feat: add basic add and subtract functions
* 7e2a091 feat: add version 2 output message
* a1b2c3d feat: initialize project with README, app, and gitignore

$ git blame calculator.py
4c8d10b2 (Your Name 2026-12-09 09:45:10 +0530 1) def add(a, b):
4c8d10b2 (Your Name 2026-12-09 09:45:10 +0530 2)     return a + b
4c8d10b2 (Your Name 2026-12-09 09:45:10 +0530 3) 
4c8d10b2 (Your Name 2026-12-09 09:45:10 +0530 4) def subtract(a, b):
4c8d10b2 (Your Name 2026-12-09 09:45:10 +0530 5)     return a - b
9f4e21a0 (Your Name 2026-12-09 09:46:02 +0530 6) 
9f4e21a0 (Your Name 2026-12-09 09:46:02 +0530 7) def multiply(a, b):
9f4e21a0 (Your Name 2026-12-09 09:46:02 +0530 8)     return a * b
```

---

[Back to Main Index](../README.md)
