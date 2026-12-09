# Module 10 — Recovery & Debugging: Reflog & Bisect

**Track:** Git Basics to Master (Part IV: Git Master)  
**Level:** Advanced  

---

## 1. Aim
To recover "lost" commits and deleted branches using `git reflog`, and to pinpoint the exact commit that introduced a bug in $O(\log N)$ steps using `git bisect` (both manually and automatically with `git bisect run`).

## 2. Theory
### 1. The Safety Net: `git reflog`
Every time `HEAD` or a branch pointer moves locally (commit, checkout, switch, reset, rebase, merge), Git appends an entry to the **Reference Log (Reflog)** in `.git/logs/`.
- Unlike `git log` (which traces commit parent links), `git reflog` records *your personal timeline of pointer movements*.
- Entries look like `HEAD@{0}`, `HEAD@{1}`, `HEAD@{2}`.
- Even if you run `git reset --hard` or `git branch -D`, the commits still live in `.git/objects` until garbage collection expires them (default 30 days for unreachable objects, 90 days for reachable reflog entries).

### 2. Binary Search Debugging: `git bisect`
When a test passes on `v1.0` (`good`) and fails today on `HEAD` (`bad`) across 1,000 commits, testing sequentially takes up to 1,000 checks. **`git bisect`** performs a **binary search**, checking out the midpoint commit repeatedly and finding the exact culprit commit in at most $\lceil \log_2(1000) \rceil = 10$ steps!
- Manual mode: `git bisect start` → `git bisect bad` → `git bisect good <hash>` → mark each midpoint `good` or `bad` → `git bisect reset`.
- Automated mode: `git bisect run <test-script>` runs a test command automatically at every midpoint (exit code `0` = good, non-zero = bad).

---

## 3. Hands-On Implementation

```bash
# PART A: Recovering a "lost" commit with git reflog
mkdir git-lab-10 && cd git-lab-10
git init
echo "step 1" > app.sh && git add app.sh && git commit -m "chore: step 1"
echo "important work" >> app.sh && git add app.sh && git commit -m "feat: important work"

# Accidentally wipe the commit with reset --hard!
git reset --hard HEAD~1
git log --oneline

# Inspect reflog and rescue the wiped commit
git reflog
# Restore branch or create rescue branch from HEAD@{1}
git reset --hard HEAD@{1}
git log --oneline

# PART B: Automated regression hunting with git bisect
# Create 6 commits where commit #4 introduces a bug ("BROKEN")
for i in 1 2 3 4 5 6; do
  if [ "$i" -eq 4 ]; then
    echo "BROKEN" > status.txt
  else
    echo "OK_$i" > status.txt
  fi
  git add status.txt && git commit -m "chore: iteration $i"
done

# Let git bisect automatically find which iteration introduced BROKEN
git bisect start HEAD HEAD~5
git bisect run sh -c '! grep -q BROKEN status.txt'

# Always exit bisect mode afterward!
git bisect reset
```

---

## 4. Expected Output

```text
$ git reflog
1a2b3c4 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
8f9e0d1 HEAD@{1}: commit: feat: important work
1a2b3c4 (HEAD -> main) HEAD@{2}: commit (initial): chore: initial step 1

$ git bisect run sh -c '! grep -q BROKEN status.txt'
running 'sh' '-c' '! grep -q BROKEN status.txt'
Bisecting: 2 revisions left to test after this (roughly 1 step)
...
c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3 is the first bad commit
commit c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3
Date:   Wed Dec 9 10:00:00 2026 +0530

    chore: iteration 4

bisect found first bad commit
```

---

[Back to Main Index](../README.md)
