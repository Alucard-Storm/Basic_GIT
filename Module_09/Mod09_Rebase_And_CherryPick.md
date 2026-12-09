# Module 09 — Rebasing, Cherry-Pick & Interactive Cleanup

**Track:** Git Basics to Master (Part IV: Git Master)  
**Level:** Advanced  

---

## 1. Aim
To create clean, linear commit history using `git rebase`, polish messy feature branches with Interactive Rebase (`git rebase -i`), copy individual commits across branches with `git cherry-pick`, and safely update rewritten remote branches using `--force-with-lease`.

## 2. Theory
### 1. `git rebase`
Instead of tying two branches together with a merge commit, **`git rebase <base>`** takes the commits unique to your current branch and **replays** them one by one on top of `<base>`. Because each replayed commit gets a new parent, it receives a **brand-new SHA-1 hash**—meaning rebase **rewrites history**.

> **The Golden Rule of Rebasing:** Never rebase commits that have already been pushed to a public/shared branch that others base their work on!

### 2. Interactive Rebase (`git rebase -i <base>`)
Opens a todo list in your editor allowing you to sculpt your local commits before opening a Pull Request:
- `pick` (`p`): Keep commit as-is.
- `reword` (`r`): Keep changes, edit commit message.
- `edit` (`e`): Pause during replay to amend files or split commits.
- `squash` (`s`): Meld commit into previous commit and combine messages.
- `fixup` (`f`): Meld commit into previous commit and discard its message (great for `"fix typo"` commits!).
- `drop` (`d`): Delete the commit completely.

### 3. `git cherry-pick <commit>`
Copies a single specific commit from anywhere in the repository and applies it as a new commit on your current branch (ideal for backporting a hotfix to a release branch).

### 4. `--force-with-lease`
After rebasing your personal feature branch that was already pushed to `origin`, a plain `git push` is rejected. Use `git push --force-with-lease` instead of `--force` so Git refuses to overwrite the remote if a teammate pushed new commits you haven't fetched yet.

---

## 3. Hands-On Implementation

```bash
# 1. Setup a repo with diverged main and feature branches
mkdir git-lab-09 && cd git-lab-09
git init
echo "v1" > core.txt && git add core.txt && git commit -m "chore: initial commit"

git switch -c feat/search
echo "search v1" > search.txt && git add search.txt && git commit -m "feat: add search"
echo "typo fix" >> search.txt && git add search.txt && git commit -m "fixup typo"
echo "search docs" >> search.txt && git add search.txt && git commit -m "docs: document search"

# 2. Meanwhile, main advances
git switch main
echo "v2 core" >> core.txt && git add core.txt && git commit -m "feat: update core"

# 3. Rebase feat/search cleanly onto main
git switch feat/search
git rebase main
git log --oneline --graph --decorate --all

# 4. Interactive Rebase to squash 'fixup typo' into 'feat: add search'
# (Automated non-interactive demonstration using GIT_SEQUENCE_EDITOR)
GIT_SEQUENCE_EDITOR="sed -i '2s/^pick/fixup/'" git rebase -i main
git log --oneline --graph --decorate --all

# 5. Cherry-pick a single commit onto main (e.g., docs commit)
git switch main
DOCS_HASH=$(git log feat/search -n 1 --format=%H)
git cherry-pick "$DOCS_HASH"
git log --oneline --graph --decorate --all
```

---

## 4. Expected Output

```text
$ git log --oneline --graph --decorate --all   # After rebase & fixup
* 7c8d9e0 (HEAD -> feat/search) docs: document search
* 4a5b6c7 feat: add search
* 2f3e4d5 (main) feat: update core
* 1a2b3c4 chore: initial commit

$ git cherry-pick "$DOCS_HASH"
[main 9e0f1a2] docs: document search
 Date: Wed Dec 9 09:55:00 2026 +0530
 1 file changed, 1 insertion(+)
```

---

[Back to Main Index](../README.md)
