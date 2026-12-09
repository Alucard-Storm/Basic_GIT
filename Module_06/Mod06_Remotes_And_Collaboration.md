# Module 06 — Remote Repositories & Team Collaboration

**Track:** Git Basics to Master (Part II: Branching & Collaboration)  
**Level:** Intermediate  

---

## 1. Aim
To connect local repositories to remote repositories (such as GitHub/GitLab or a local bare remote), synchronize changes with `fetch`, `pull`, and `push`, understand remote-tracking branches, and practice the Pull Request workflow.

## 2. Theory
A **remote** is a hosted copy of your repository stored on another server (or even another directory on disk). By convention, the primary remote is named **`origin`**.

Key remote operations:
- **`git clone <url>`**: Downloads a complete remote repository, sets `origin` automatically, and checks out the default branch.
- **`git remote -v`**: Lists configured remote names and their fetch/push URLs.
- **`git fetch <remote>`**: Safely downloads new commits and remote branch pointers (`origin/main`) **without** touching your Working Directory or local branches.
- **`git pull <remote> <branch>`**: Equivalent to `git fetch` followed by `git merge` (or `git rebase` with `--rebase`).
- **`git push -u <remote> <branch>`**: Uploads local commits to the remote and sets the upstream tracking link (`-u` / `--set-upstream`) so future `git push` and `git pull` require no arguments.

**Authentication**: Modern Git hosts reject plain account passwords over HTTPS; use **SSH keys** (`git@github.com:user/repo.git`) or **Personal Access Tokens (PATs)** over HTTPS.

---

## 3. Hands-On Implementation

You can test the full multi-developer remote workflow **100% locally** using a `--bare` repository as your simulated GitHub server:

```bash
# 1. Create a simulated remote server repository (--bare has no working directory)
mkdir -p ~/git-remote-lab && cd ~/git-remote-lab
git init --bare team-repo.git

# 2. Developer A clones the bare remote
git clone ~/git-remote-lab/team-repo.git dev-a
cd dev-a
echo "# Team Project" > README.md
git add README.md && git commit -m "chore: initial readme"
git push -u origin main

# 3. Developer B clones the same remote in another folder
cd ~/git-remote-lab
git clone ~/git-remote-lab/team-repo.git dev-b
cd dev-b
git remote -v

# 4. Developer B creates a feature branch, commits, and pushes
git switch -c feat/api
echo "API_VERSION = 1" > api.py
git add api.py && git commit -m "feat: add API v1 constant"
git push -u origin feat/api

# 5. Developer A fetches updates safely and inspects remote-tracking branches
cd ~/git-remote-lab/dev-a
git fetch origin
git branch -a
git log --oneline --graph --decorate --all

# 6. Developer A merges or pulls changes from origin/feat/api
git merge origin/feat/api
git push origin main
```

---

## 4. Expected Output

```text
$ git remote -v
origin	/home/user/git-remote-lab/team-repo.git (fetch)
origin	/home/user/git-remote-lab/team-repo.git (push)

$ git push -u origin feat/api
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Writing objects: 100% (3/3), 295 bytes | 295.00 KiB/s, done.
To /home/user/git-remote-lab/team-repo.git
 * [new branch]      feat/api -> feat/api
branch 'feat/api' set up to track 'origin/feat/api'.

$ git branch -a
* main
  remotes/origin/feat/api
  remotes/origin/main
```

---

[Back to Main Index](../README.md)
