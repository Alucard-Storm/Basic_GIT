# Module 12 — Workflows, Hooks, Submodules & Mastery | Notes

---

## Choosing the Right Branching Workflow

| Criteria | GitHub Flow | Trunk-Based Development | GitFlow |
|----------|-------------|-------------------------|---------|
| **Long-lived branches** | `main` only | `main` (`trunk`) only | `main` + `develop` |
| **Release cadence** | Continuous / Daily | Continuous / Hourly | Scheduled versions |
| **Complexity** | Low | Low (requires CI + feature flags) | High |
| **Best for** | Web apps, SaaS, APIs | High-velocity CI/CD teams | Mobile apps, SDKs, On-prem |

---

## Hook Execution Lifecycle on `git commit` & `git push`

```text
git commit ──> [pre-commit] ──> [prepare-commit-msg] ──> [commit-msg] ──> [post-commit]
                    │                                          │
             (Lint/Format)                             (Check format)

git push   ──> [pre-push] ──> Network Transfer ──> Server: [pre-receive] ──> [post-receive]
                    │                                            │
             (Run unit tests)                           (Enforce server policy)
```

> [!TIP]
> Need to bypass a local hook in an emergency (e.g., committing WIP on a personal branch)? Pass `--no-verify` (`git commit -n` or `git push --no-verify`). Never bypass CI checks on protected `main` branches!

---

## Cloning a Repo That Contains Submodules

If you clone a repo with submodules, the submodule folders start empty unless you run:
```bash
git clone --recurse-submodules <repo-url>
# Or, if already cloned:
git submodule update --init --recursive
```

> [!IMPORTANT]
> Enable **SSH commit signing** (Git 2.34+) easily without managing GPG keyrings:
> ```bash
> git config --global gpg.format ssh
> git config --global user.signingkey ~/.ssh/id_ed25519.pub
> git config --global commit.gpgsign true
> ```

---

## Quick Reference Table

| Tool / Command | Purpose |
|----------------|---------|
| `git config core.hooksPath .githooks` | Activates version-controlled hooks folder |
| `git commit --no-verify` | Skips `pre-commit` and `commit-msg` hooks |
| `git submodule add <url> <path>` | Embeds an external repo at a pinned commit |
| `git submodule update --init --recursive` | Initializes and clones nested submodules |
| `git lfs track "*.psd"` | Tracks large binaries via Git LFS pointers |
| `git commit -S -m "feat: ..."` | Creates a cryptographically signed commit |
| `git archive --format=zip HEAD -o rel.zip` | Exports clean release archive without `.git/` |
