# Module 01 — Introduction, Installation & Configuration

**Track:** Git Basics to Master (Part I: Fundamentals)  
**Level:** Beginner  

---

## 1. Aim
To understand Version Control Systems (VCS), verify a working Git installation, and configure Git identity, default branch naming, editor preferences, and helpful aliases across configuration scopes.

## 2. Theory
**Version Control** is a system that records changes to files over time so you can recall specific versions later, track who changed what, and collaborate safely with others.

There are three generations of version control:
- **Local VCS**: Stores file diffs in a local database (e.g., RCS). No team collaboration.
- **Centralized VCS (CVCS)**: A single central server holds the history (e.g., SVN, Perforce). Single point of failure; requires network access to commit.
- **Distributed VCS (DVCS)**: Every developer clones the **full repository**, including its entire commit history (e.g., **Git**, Mercurial). Commits, diffs, and branching happen locally at high speed.

Git stores configuration at three hierarchical levels (most specific wins):
1. **System (`--system`)**: `/etc/gitconfig` — applies to every user on the machine.
2. **Global (`--global`)**: `~/.gitconfig` or `~/.config/git/config` — applies to the current OS user.
3. **Local (`--local`)**: `.git/config` inside a repository — applies only to that repository.

Key initial settings:
- `user.name` and `user.email`: Embedded into every commit you create.
- `init.defaultBranch`: Sets the initial branch name (modern standard is `main`).
- `core.editor`: Sets the editor Git opens for commit messages and interactive rebase.
- `core.autocrlf`: Handles Windows (`CRLF`) vs Unix (`LF`) line endings cleanly.

---

## 3. Hands-On Implementation

Run the following commands in your terminal to verify Git and configure your environment:

```bash
# 1. Check Git installation and version
git --version

# 2. Configure your global identity (required before making commits)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 3. Set default branch name to 'main'
git config --global init.defaultBranch main

# 4. Set preferred text editor (e.g., nano, vim, or VS Code with --wait)
git config --global core.editor "nano"
# For VS Code: git config --global core.editor "code --wait"

# 5. Configure line endings
# On Linux / macOS:
git config --global core.autocrlf input
# On Windows (Git Bash):
# git config --global core.autocrlf true

# 6. Enable colorful CLI output and create useful shortcuts (aliases)
git config --global color.ui auto
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate --all"

# 7. Inspect all active settings and where each setting is defined
git config --list --show-origin
```

---

## 4. Expected Output

```text
$ git --version
git version 2.43.0

$ git config --list --show-origin
file:/home/user/.gitconfig	user.name=Your Name
file:/home/user/.gitconfig	user.email=you@example.com
file:/home/user/.gitconfig	init.defaultbranch=main
file:/home/user/.gitconfig	core.editor=nano
file:/home/user/.gitconfig	core.autocrlf=input
file:/home/user/.gitconfig	color.ui=auto
file:/home/user/.gitconfig	alias.st=status
file:/home/user/.gitconfig	alias.co=checkout
file:/home/user/.gitconfig	alias.br=branch
file:/home/user/.gitconfig	alias.lg=log --oneline --graph --decorate --all
```

---

[Back to Main Index](../README.md)
