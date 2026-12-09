# Module 12 — Workflows, Hooks, Submodules & Mastery

**Track:** Git Basics to Master (Part IV: Git Master)  
**Level:** Master  

---

## 1. Aim
To compare industry branching workflows (GitHub Flow, Trunk-Based Development, GitFlow), automate code quality checks using Git Hooks, manage nested repositories with Submodules, and enforce Conventional Commits and commit signing.

## 2. Theory
### 1. Team Branching Workflows
- **GitHub Flow**: One permanent `main` branch (always deployable) + short-lived feature branches merged via Pull Requests. Ideal for continuous deployment web apps.
- **Trunk-Based Development (TBD)**: Developers integrate tiny commits directly into `main` (or 1-day branches) daily, using feature flags for incomplete features. Standard at high-velocity engineering orgs.
- **GitFlow**: Long-lived `main` + `develop` + `feature/*` + `release/*` + `hotfix/*`. Best suited for versioned, scheduled software releases (desktop/mobile/SDKs), overly heavy for SaaS.

### 2. Git Hooks (`.git/hooks/`)
Executable scripts triggered automatically on Git lifecycle events:
- `pre-commit`: Runs before commit creation (linting, formatting, secret scanning).
- `commit-msg`: Validates commit message format (e.g., Conventional Commits: `feat:`, `fix:`, `docs:`).
- `pre-push`: Runs full test suites before pushing to a remote.
*(Note: `.git/hooks/` is not tracked by Git; teams share hooks via `core.hooksPath` or tools like `pre-commit` / `husky`.)*

### 3. Submodules & Large Files
- **`git submodule`**: Embeds another external Git repository at a fixed commit inside your repo (e.g., shared C/C++ libraries or themes).
- **Git LFS (Large File Storage)**: Replaces huge binary assets (`.psd`, `.mp4`, `.weights`) with lightweight text pointers in Git while storing binaries on an LFS server.
- **Signed Commits (`git commit -S`)**: Cryptographically signs commits using GPG or SSH keys (`gpg.format = ssh`) to prove authorship (`Verified` badge on GitHub).

---

## 3. Hands-On Implementation

```bash
# 1. Create a repository with version-controlled shared hooks
mkdir git-lab-12 && cd git-lab-12
git init
mkdir -p .githooks

# 2. Write a commit-msg hook enforcing Conventional Commits
cat << 'EOF' > .githooks/commit-msg
#!/usr/bin/env bash
MSG_FILE="$1"
PATTERN="^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .{3,}"
if ! grep -qE "$PATTERN" "$MSG_FILE"; then
  echo "ERROR: Commit message must follow Conventional Commits!"
  echo "Example: feat(auth): add JWT validation"
  exit 1
fi
EOF
chmod +x .githooks/commit-msg

# 3. Point Git's hooksPath to our tracked .githooks directory
git config --local core.hooksPath .githooks
git add .githooks/commit-msg

# 4. Test invalid commit message (blocked by hook!)
git commit -m "wip stuff" || true

# 5. Test valid Conventional Commit message (succeeds!)
git commit -m "chore(hooks): enforce conventional commits via commit-msg hook"

# 6. Practice creating a local submodule dependency (using a local dummy repo)
mkdir -p ../shared-lib && cd ../shared-lib && git init
echo "LIB_VER=1.0" > lib.txt && git add lib.txt && git commit -m "feat: init lib"

cd ../git-lab-12
# (Allow local file transport strictly for local lab demo)
git -c protocol.file.allow=always submodule add ../shared-lib libs/shared-lib
git commit -m "feat(deps): add shared-lib submodule"
git status
```

---

## 4. Expected Output

```text
$ git commit -m "wip stuff"
ERROR: Commit message must follow Conventional Commits!
Example: feat(auth): add JWT validation

$ git commit -m "chore(hooks): enforce conventional commits via commit-msg hook"
[main 3f4e5a6] chore(hooks): enforce conventional commits via commit-msg hook
 1 file changed, 8 insertions(+)
 create mode 100755 .githooks/commit-msg

$ git commit -m "feat(deps): add shared-lib submodule"
[main 8b9c0d1] feat(deps): add shared-lib submodule
 2 files changed, 4 insertions(+)
 create mode 100644 .gitmodules
 create mode 160000 libs/shared-lib
```

---

[Back to Main Index](../README.md)
