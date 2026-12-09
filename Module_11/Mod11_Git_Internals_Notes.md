# Module 11 — Git Internals & Plumbing Commands | Notes

---

## The `.git/` Directory Anatomy

```text
.git/
 ├── HEAD            ──> Points to current branch (e.g., "ref: refs/heads/main")
 ├── config          ──> Local repository configuration
 ├── index           ──> Binary Staging Area snapshot
 ├── hooks/          ──> Client/server event scripts (pre-commit, commit-msg, etc.)
 ├── logs/           ──> Reflog history (HEAD and branch pointer movements)
 ├── objects/        ──> Content-addressable database (blobs, trees, commits, tags)
 │    ├── 4c/5d6e... ──> Loose zlib-compressed objects
 │    └── pack/      ──> Delta-compressed packfiles (.pack + .idx)
 └── refs/
      ├── heads/     ──> Local branch pointers (main, feat/x)
      ├── remotes/   ──> Remote-tracking pointers (origin/main)
      └── tags/      ──> Release tag pointers (v1.0.0)
```

---

## How Commit, Tree, and Blob Objects Connect

```text
  HEAD ──> refs/heads/main ──> [ Commit: a1b2c3 ]
                                  │
                                  ├── parent: [ Commit: 001122 ]
                                  └── tree:   [ Tree: root ]
                                                 ├── "README.md" ──> [ Blob: 9a1b2c ]
                                                 └── "src/"      ──> [ Tree: src ]
                                                                        └── "main.py" ──> [ Blob: 4c5d6e ]
```

> [!IMPORTANT]
> Notice why **renaming a file without editing its content** barely increases repository size: Git creates a new `tree` with the updated filename pointing to the **exact same existing `blob` hash**!

> [!NOTE]
> Every Git object on disk begins with a header `<type> <byte-size>\0` before its content, and the SHA-1 hash is computed over `header + content` prior to `zlib` compression.

---

## Quick Reference Table (Plumbing Commands)

| Command | Purpose |
|---------|---------|
| `git hash-object -w <file>` | Computes hash and writes file as a `blob` in `.git/objects` |
| `git cat-file -t <hash>` | Prints object type (`blob`, `tree`, `commit`, `tag`) |
| `git cat-file -p <hash>` | Pretty-prints object contents |
| `git cat-file -s <hash>` | Prints uncompressed byte size of object |
| `git ls-tree -r <commit>` | Recursively lists mode, type, hash, and path of all files |
| `git rev-parse HEAD` | Resolves a branch/ref/expression to its full 40-char SHA |
| `git verify-pack -v .git/objects/pack/*.idx` | Inspects objects stored inside a packfile |
| `git gc` / `git count-objects -vH` | Compresses loose objects & reports object store disk usage |
