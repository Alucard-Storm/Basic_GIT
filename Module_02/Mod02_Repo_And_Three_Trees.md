# Module 02 — Initializing Repositories & Three-Tree Workflow

**Track:** Git Basics to Master (Part I: Fundamentals)  
**Level:** Beginner  

---

## 1. Aim
To initialize a Git repository, understand the Three-Tree architecture (Working Directory, Staging Area, Local Repository), track files cleanly with `.gitignore`, and record atomic commits.

## 2. Theory
When you run `git init`, Git creates a hidden `.git/` directory containing all metadata, object storage, and history.

Git manages your project across **Three Trees** (logical areas):
1. **Working Directory (Working Tree)**: The actual files and folders visible on your disk where you edit code.
2. **Staging Area (Index)**: A preparation zone (`.git/index`) holding the exact snapshot of changes you want in your *next* commit.
3. **Local Repository (`HEAD` / `.git/objects`)**: The permanent database of committed snapshots.

Every file in your working directory exists in one of four states:
- **Untracked**: New file Git has never seen before.
- **Unmodified**: Tracked file matching the last commit.
- **Modified**: Tracked file edited since the last commit, not yet staged.
- **Staged**: Modified or new file added to the Staging Area via `git add`.

To prevent temporary files, build artifacts, logs, or secrets (`.env`) from being tracked, create a **`.gitignore`** file listing glob patterns to exclude.

---

## 3. Hands-On Implementation

```bash
# 1. Create and enter a practice project directory
mkdir git-lab-02 && cd git-lab-02

# 2. Initialize a new Git repository
git init

# 3. Check initial repository status
git status

# 4. Create application files and a .gitignore file
echo "# Git Lab 02" > README.md
echo "print('Hello, Git!')" > app.py
echo "SECRET_KEY=12345" > .env
mkdir -p build && echo "binary" > build/output.bin

cat << 'EOF' > .gitignore
# Secrets
.env

# Build outputs
build/
*.log
EOF

# 5. Check status — .env and build/ are ignored automatically
git status

# 6. Stage specific files into the Staging Area
git add README.md .gitignore app.py
git status

# 7. Create your first atomic commit
git commit -m "feat: initialize project with README, app, and gitignore"

# 8. Modify app.py and inspect the Two-Step (Stage -> Commit) cycle
echo "print('Version 2')" >> app.py
git status
git add app.py
git commit -m "feat: add version 2 output message"
```

---

## 4. Expected Output

```text
$ git init
Initialized empty Git repository in /home/user/git-lab-02/.git/

$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include what will be committed)
	.gitignore
	README.md
	app.py

nothing added to commit but untracked files present (use "git add" to track files)

$ git add README.md .gitignore app.py
$ git commit -m "feat: initialize project with README, app, and gitignore"
[main (root-commit) a1b2c3d] feat: initialize project with README, app, and gitignore
 3 files changed, 8 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 app.py
```

---

[Back to Main Index](../README.md)
