# Module 05 — Merging & Resolving Merge Conflicts

**Track:** Git Basics to Master (Part II: Branching & Collaboration)  
**Level:** Intermediate  

---

## 1. Aim
To combine work from different branches using Fast-Forward and 3-Way merges, intentionally trigger and manually resolve a merge conflict, and understand conflict prevention tools like `git merge --abort` and `git rerere`.

## 2. Theory
**Merging** integrates the commit history of another branch into your current (`HEAD`) branch. Git uses two primary merge strategies automatically:

1. **Fast-Forward Merge**: Happens when the target branch has *not* diverged since the feature branch was created. Git simply moves the `main` pointer forward to match the feature branch tip—no extra merge commit is needed. (Use `--no-ff` if you want to preserve a merge commit explicitly.)
2. **3-Way Merge**: Happens when both branches have new commits since their **common ancestor (merge base)**. Git compares three snapshots—the common ancestor, `HEAD` ("ours"), and the incoming branch ("theirs")—and creates a new **merge commit** with **two parents**.

**Merge Conflicts** occur when both branches modify the **same lines** of the **same file** (or one modifies a file the other deleted). Git pauses the merge and writes conflict markers into the file:
```text
<<<<<<< HEAD
Current branch (ours) content
=======
Incoming branch (theirs) content
>>>>>>> feature-branch
```
To resolve: edit the file to keep the desired code, remove the marker lines, `git add <file>`, and `git commit` (or `git merge --continue`).

---

## 3. Hands-On Implementation

```bash
# 1. Setup a repository with a shared file
mkdir git-lab-05 && cd git-lab-05
git init
cat << 'EOF' > config.txt
app_name=GitMaster
port=8080
env=development
EOF
git add config.txt && git commit -m "chore: initial config"

# 2. Demonstrate a Fast-Forward merge
git switch -c feat/logging
echo "log_level=INFO" >> config.txt
git add config.txt && git commit -m "feat: enable info logging"

git switch main
git merge feat/logging   # Fast-forward!
git branch -d feat/logging

# 3. Now create a Merge Conflict intentionally
git switch -c feat/prod-port
sed -i 's/port=8080/port=443/' config.txt
git add config.txt && git commit -m "feat: set HTTPS port 443"

git switch main
sed -i 's/port=8080/port=9000/' config.txt
git add config.txt && git commit -m "chore: change dev port to 9000"

# 4. Merge feat/prod-port into main (triggers conflict on line 2)
git merge feat/prod-port || true

# 5. Inspect conflicted status and conflict markers
git status
cat config.txt

# 6. Resolve the conflict cleanly (choose port=443 and remove markers)
cat << 'EOF' > config.txt
app_name=GitMaster
port=443
env=development
log_level=INFO
EOF

# 7. Stage the resolved file and finalize the merge commit
git add config.txt
git commit --no-edit

# 8. Inspect the 3-way merge topology
git log --oneline --graph --decorate --all
```

---

## 4. Expected Output

```text
$ git merge feat/logging
Updating 1a2b3c4..5e6f7a8
Fast-forward
 config.txt | 1 +
 1 file changed, 1 insertion(+)

$ git merge feat/prod-port
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Automatic merge failed; fix conflicts and then commit the result.

$ cat config.txt
app_name=GitMaster
<<<<<<< HEAD
port=9000
=======
port=443
>>>>>>> feat/prod-port
env=development
log_level=INFO

$ git log --oneline --graph --decorate --all
*   8d9e0f1 (HEAD -> main) Merge branch 'feat/prod-port'
|\  
| * 3c4d5e6 (feat/prod-port) feat: set HTTPS port 443
* | 7a8b9c0 chore: change dev port to 9000
|/  
* 5e6f7a8 feat: enable info logging
* 1a2b3c4 chore: initial config
```

---

[Back to Main Index](../README.md)
