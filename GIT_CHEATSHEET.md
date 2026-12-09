# GIT MASTER CHEAT SHEET
## Quick Command Reference (Basics to Master)

---

## 1. Setup & Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global fetch.prune true
git config --global rerere.enabled true
git config --list --show-origin
```

---

## 2. Daily Basics (Three-Tree Workflow)
```bash
git init                             # Create new local repo
git clone <url>                      # Clone remote repo
git status -s                        # Compact status view
git add <file>                       # Stage file
git add -p                           # Stage specific hunks interactively
git commit -m "feat: summary"        # Commit staged snapshot
git commit --amend                   # Update last local commit
```

---

## 3. History & Diff Inspection
```bash
git log --oneline --graph --decorate --all
git log -p -n 3                      # Last 3 commits with full patches
git log -S "functionName"            # Find commits adding/removing text
git show <commit>                    # Inspect commit details + diff
git diff                             # Working Dir vs Staging Area
git diff --staged                    # Staging Area vs HEAD
git diff <branch1>..<branch2>        # Compare two branches
git blame -w <file>                  # Line authorship (ignore whitespace)
```

---

## 4. Branching, Merging & Remotes
```bash
git branch -a                        # List local & remote branches
git switch -c <branch>               # Create & switch to branch
git switch <branch>                  # Switch branches
git merge <branch>                   # Merge into current branch
git merge --no-ff <branch>           # Force explicit merge commit
git merge --abort                    # Abort conflicted merge
git remote -v                        # List remote URLs
git fetch --prune                    # Download remote updates safely
git pull --rebase                    # Fetch & rebase local commits
git push -u origin <branch>          # Push & set upstream tracking
```

---

## 5. Undoing, Stashing & Releases
```bash
git restore <file>                   # Discard unstaged Working Dir edits
git restore --staged <file>          # Unstage file (keep edits)
git reset --soft HEAD~1              # Undo last commit, keep staged
git reset --mixed HEAD~1             # Undo last commit, keep unstaged
git reset --hard HEAD~1              # Discard last commit & local edits
git revert <commit>                  # Safe inverse commit on shared branch
git clean -n / git clean -fd         # Preview / delete untracked files
git stash push -u -m "wip"           # Stash tracked + untracked edits
git stash pop / apply                # Restore stash (drop / keep)
git worktree add ../hotfix -b fix/1  # Open another branch in parallel dir
git tag -a v1.0.0 -m "Release 1.0"   # Create annotated release tag
```

---

## 6. Git Master (Rebase, Recovery, Debugging & Internals)
```bash
git rebase main                      # Replay current branch onto main
git rebase -i HEAD~5                 # Squash, reword, reorder, drop commits
git cherry-pick <commit>             # Copy specific commit onto current branch
git push --force-with-lease          # Safe force-push after local rebase
git reflog                           # View local HEAD history for recovery
git bisect start HEAD <good-commit>  # Binary search for bug-inducing commit
git bisect run <test-script>         # Automated bisect
git bisect reset                     # Exit bisect mode
git cat-file -t / -p <hash>          # Inspect raw Git object type / content
git ls-tree -r HEAD                  # List tree & blob hashes at HEAD
```

---

[Back to Main Index](README.md)
