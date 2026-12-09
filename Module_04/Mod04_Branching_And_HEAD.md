# Module 04 — Branching Fundamentals & HEAD Pointer

**Track:** Git Basics to Master (Part II: Branching & Collaboration)  
**Level:** Beginner / Intermediate  

---

## 1. Aim
To understand how Git branches work under the hood as lightweight commit pointers, manage the `HEAD` pointer, create and switch branches safely with `git switch`, and understand detached `HEAD` state.

## 2. Theory
Unlike older VCS tools that copy entire directories to create a branch, a **Git branch is simply a movable 41-byte file** containing the 40-character SHA-1 hash (plus newline) of a single commit. Creating a branch takes milliseconds and virtually zero disk space.

Key concepts:
- **`HEAD`**: A special pointer (stored in `.git/HEAD`) that indicates *where you currently are*. Normally, `HEAD` points symbolically to a branch name (e.g., `ref: refs/heads/main`), and that branch points to the latest commit.
- **Switching Branches (`git switch`)**: Modern Git (2.23+) introduced `git switch` to replace the overloaded `git checkout` for branch operations:
  - `git switch <branch>`: Switches to an existing branch.
  - `git switch -c <new-branch>`: Creates and immediately switches to a new branch.
- **Detached `HEAD`**: Occurs when you check out a specific commit hash directly (`git switch --detach <hash>` or `git checkout <hash>`). Commits made in detached `HEAD` are not attached to any branch and will become unreachable unless you save them with `git switch -c <branch-name>`.
- **Deleting Branches**:
  - `git branch -d <branch>`: Safe delete (blocks if unmerged changes exist).
  - `git branch -D <branch>`: Force delete (discards unmerged branch pointer).

---

## 3. Hands-On Implementation

```bash
# 1. Create a fresh sandbox or continue in your practice repository
mkdir git-lab-04 && cd git-lab-04
git init
echo "v1 core" > app.txt
git add app.txt && git commit -m "chore: initial commit"

# 2. List branches and inspect where HEAD points
git branch
cat .git/HEAD

# 3. Create and switch to a new feature branch
git switch -c feature/login
echo "login module" > login.txt
git add login.txt && git commit -m "feat: add login module"

# 4. Switch back to main and notice login.txt disappears from Working Directory
git switch main
ls -la

# 5. Create another branch from main and commit work there
git switch -c feature/signup
echo "signup module" > signup.txt
git add signup.txt && git commit -m "feat: add signup module"

# 6. Visualize the diverged branch graph
git log --oneline --graph --decorate --all

# 7. Rename a branch and delete an unused branch
git branch -m feature/signup feature/user-signup
git switch main
git branch -D feature/user-signup
```

---

## 4. Expected Output

```text
$ git branch
* main

$ cat .git/HEAD
ref: refs/heads/main

$ git switch -c feature/login
Switched to a new branch 'feature/login'

$ git log --oneline --graph --decorate --all
* d4e5f6a (HEAD -> feature/signup) feat: add signup module
| * b2c3d4e (feature/login) feat: add login module
|/
* a1b2c3d (main) chore: initial commit
```

---

[Back to Main Index](../README.md)
