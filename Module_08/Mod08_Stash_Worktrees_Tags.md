# Module 08 — Stashing, Worktrees & Tagging Releases

**Track:** Git Basics to Master (Part III: Undoing, Stashing & Releases)  
**Level:** Intermediate  

---

## 1. Aim
To temporarily shelve unfinished work using `git stash`, work on multiple branches simultaneously in separate directories using `git worktree`, and mark software releases cleanly using lightweight and annotated `git tag`s.

## 2. Theory
### 1. Stashing (`git stash`)
When you are mid-way through a messy change and urgently need to switch branches (e.g., for a hotfix), **`git stash`** saves your tracked Working Directory and Staging Area modifications onto a stack (`refs/stash`) and leaves your workspace clean.
- `git stash push -m "description"` (or `git stash -u` to include untracked files).
- `git stash list`: Shows all saved stashes (`stash@{0}`, `stash@{1}`, ...).
- `git stash apply` vs `git stash pop`: `apply` restores the stash and **keeps** it on the stack; `pop` restores and **deletes** it (if no conflicts).

### 2. Worktrees (`git worktree`)
Instead of stashing and switching branches in one directory, **`git worktree`** lets you check out **another branch into a separate folder** linked to the same `.git` repository—so you can run tests or fix a bug in parallel without interrupting your current workspace!

### 3. Tagging (`git tag`)
Tags mark specific commits as permanent milestones (usually Semantic Versioning releases like `v1.0.0`, `v2.1.3`):
- **Lightweight Tag**: Just a static pointer to a commit (`git tag v1.0.0`).
- **Annotated Tag** (recommended for releases): A full Git object storing tagger name, email, date, message, and optional GPG signature (`git tag -a v1.0.0 -m "Release 1.0.0"`).

---

## 3. Hands-On Implementation

```bash
# 1. Setup repository
mkdir -p ~/git-lab-08/project && cd ~/git-lab-08/project
git init
echo "v1.0 base" > app.py
git add app.py && git commit -m "chore: initial release base"

# 2. Tag the initial release with an Annotated Tag
git tag -a v1.0.0 -m "Release v1.0.0: initial stable base"
git tag
git show v1.0.0

# 3. Start unfinished work and stash it (including an untracked file with -u)
echo "half-finished feature" >> app.py
echo "temp notes" > scratch.txt
git stash push -u -m "wip: new dashboard layout"
git status
git stash list

# 4. Use a Worktree to fix an urgent issue on a hotfix branch in parallel
git worktree add ../project-hotfix -b hotfix/v1.0.1
ls ../project-hotfix
cd ../project-hotfix
echo "hotfix patch" >> app.py
git add app.py && git commit -m "fix: urgent security patch"
git tag -a v1.0.1 -m "Hotfix v1.0.1"

# 5. Return to primary folder, clean up worktree, and restore stash
cd ~/git-lab-08/project
git worktree list
git worktree remove ../project-hotfix
git stash pop
git status
```

---

## 4. Expected Output

```text
$ git show v1.0.0
tag v1.0.0
Tagger: Your Name <you@example.com>
Date:   Wed Dec 9 09:50:00 2026 +0530

Release v1.0.0: initial stable base

commit 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b (HEAD -> main, tag: v1.0.0)
Author: Your Name <you@example.com>
...

$ git stash list
stash@{0}: On main: wip: new dashboard layout

$ git worktree list
/home/user/git-lab-08/project         1a2b3c4 [main]
/home/user/git-lab-08/project-hotfix  7f8e9d0 [hotfix/v1.0.1]
```

---

[Back to Main Index](../README.md)
