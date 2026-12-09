# Module 07 — Undoing Mistakes: Restore, Reset & Revert

**Track:** Git Basics to Master (Part III: Undoing, Stashing & Releases)  
**Level:** Intermediate  

---

## 1. Aim
To safely undo uncommitted edits (`git restore`), move branch pointers (`git reset` in `--soft`, `--mixed`, and `--hard` modes), safely undo published commits (`git revert`), and remove untracked clutter (`git clean`).

## 2. Theory
Git provides different "undo" commands depending on **where** the mistake lives in the Three Trees and whether it has been **pushed to a shared branch**:

1. **`git restore` (Uncommitted changes)**:
   - `git restore <file>`: Discards Working Directory modifications (restores from Staging Area / `HEAD`).
   - `git restore --staged <file>`: Unstages a file back to the Working Directory without losing edits.
2. **`git reset <commit>` (Local history rewriting)**: Moves the current branch pointer backward and optionally updates the Staging Area and Working Directory:
   - `--soft`: Moves `HEAD`/branch only; keeps changes **staged**. (Great for combining the last 2 commits.)
   - `--mixed` (default): Moves `HEAD`/branch and **resets Staging Area**, keeping edits in the Working Directory.
   - `--hard`: Moves `HEAD`/branch, resets Staging Area, **AND wipes Working Directory edits**. (Destructive for uncommitted work!)
3. **`git revert <commit>` (Safe undo on shared branches)**: Creates a **brand-new commit** that applies the exact inverse of `<commit>`. It preserves history and never requires a force-push.
4. **`git clean`**: Removes **untracked** files from the Working Directory (`-n` dry-run first, `-fd` to delete untracked files and directories).

---

## 3. Hands-On Implementation

```bash
# 1. Setup repository with 3 commits
mkdir git-lab-07 && cd git-lab-07
git init
echo "line 1" > notes.txt && git add notes.txt && git commit -m "chore: commit 1"
echo "line 2" >> notes.txt && git add notes.txt && git commit -m "feat: commit 2"
echo "buggy line 3" >> notes.txt && git add notes.txt && git commit -m "feat: commit 3 (buggy)"

# 2. Undo Working Directory & Staging mistakes with git restore
echo "accidental edit" >> notes.txt
git add notes.txt
git status -s
git restore --staged notes.txt   # Unstages, keeps edit in Working Dir
git restore notes.txt            # Discards Working Dir edit

# 3. Undo Commit 3 safely with git revert (leaves history intact)
git revert --no-edit HEAD
git log --oneline

# 4. Practice git reset --soft (keeps changes staged)
echo "draft feature" >> notes.txt
git add notes.txt && git commit -m "wip: temporary commit"
git reset --soft HEAD~1
git status   # Notice notes.txt is still staged!
git commit -m "feat: finalized feature"

# 5. Practice git reset --mixed (default) and git clean
echo "temp_file" > junk.tmp
git clean -n   # Dry run: preview what will be deleted
git clean -f   # Actually delete untracked junk.tmp

# 6. Practice git reset --hard (resets all three trees to an earlier commit)
git reset --hard HEAD~1
git log --oneline
```

---

## 4. Expected Output

```text
$ git revert --no-edit HEAD
[main e4f5a6b] Revert "feat: commit 3 (buggy)"
 1 file changed, 1 deletion(-)

$ git log --oneline
e4f5a6b (HEAD -> main) Revert "feat: commit 3 (buggy)"
9c8d7e6 feat: commit 3 (buggy)
4b3a2c1 feat: commit 2
1a0f9e8 chore: commit 1

$ git clean -n
Would remove junk.tmp
```

---

[Back to Main Index](../README.md)
