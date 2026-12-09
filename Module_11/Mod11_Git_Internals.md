# Module 11 — Git Internals & Plumbing Commands

**Track:** Git Basics to Master (Part IV: Git Master)  
**Level:** Master  

---

## 1. Aim
To explore the internal architecture of the `.git/` directory, understand Git's content-addressable object database (`blob`, `tree`, `commit`, and `tag` objects), and inspect raw objects directly using low-level plumbing commands (`hash-object`, `cat-file`, `ls-tree`, `rev-parse`).

## 2. Theory
At its core, Git is not just a diff tracker—it is a **content-addressable filesystem** with a version-control interface built on top. Every file and snapshot is hashed using SHA-1 (40 hex characters) or SHA-256, compressed with `zlib`, and stored in `.git/objects/XX/YYYY...` (where `XX` are the first 2 characters).

Git uses **4 fundamental object types**:
1. **`blob`** (Binary Large Object): Stores the exact raw contents of a single file (no filename, no permissions—pure content!). Identical files across 1,000 commits share **one** single `blob`.
2. **`tree`**: Represents a directory snapshot. Maps filenames, file modes (`100644`), and subdirectories to `blob` hashes and child `tree` hashes.
3. **`commit`**: Points to **one root `tree`**, zero or more parent commit hashes, author/committer timestamps, and the commit message.
4. **`tag`** (annotated): Points to a commit (or other object), storing tagger metadata and message.

Git commands are split into:
- **Porcelain commands** (user-facing): `add`, `commit`, `status`, `switch`, `log`.
- **Plumbing commands** (low-level building blocks): `git hash-object`, `git cat-file`, `git update-index`, `git write-tree`, `git commit-tree`, `git rev-parse`.

---

## 3. Hands-On Implementation

```bash
# 1. Create a fresh repository and inspect .git directory layout
mkdir git-lab-11 && cd git-lab-11
git init
ls -la .git

# 2. Hash raw content directly into the object database using plumbing
echo "Hello Git Internals" | git hash-object -w --stdin
# (Suppose this outputs hash: e.g. 5b8f... — let's capture it)
BLOB_HASH=$(echo "Hello Git Internals" | git hash-object -w --stdin)

# 3. Inspect the compressed object file on disk and read it via cat-file
ls .git/objects/${BLOB_HASH:0:2}/
git cat-file -t "$BLOB_HASH"   # Prints object type: blob
git cat-file -p "$BLOB_HASH"   # Pretty-prints object content

# 4. Now create a real commit via porcelain and inspect its object graph
mkdir src
echo "print('core')" > src/main.py
echo "# Internals" > README.md
git add . && git commit -m "chore: build object graph"

# 5. Resolve HEAD to its commit hash and inspect Commit -> Tree -> Blob
COMMIT_HASH=$(git rev-parse HEAD)
echo "Commit Hash: $COMMIT_HASH"
git cat-file -t "$COMMIT_HASH"
git cat-file -p "$COMMIT_HASH"

# 6. List the root tree and recursively list all blobs (-r)
git ls-tree -r "$COMMIT_HASH"
```

---

## 4. Expected Output

```text
$ git cat-file -t "$BLOB_HASH"
blob

$ git cat-file -p "$BLOB_HASH"
Hello Git Internals

$ git cat-file -p "$COMMIT_HASH"
tree 8f3d2a1c4b5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a
author Your Name <you@example.com> 1796790300 +0530
committer Your Name <you@example.com> 1796790300 +0530

chore: build object graph

$ git ls-tree -r "$COMMIT_HASH"
100644 blob 9a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b	README.md
100644 blob 4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d	src/main.py
```

---

[Back to Main Index](../README.md)
