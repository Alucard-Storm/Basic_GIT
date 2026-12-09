# GIT & VERSION CONTROL MASTER MANUAL
## From Fundamentals to Git Internals & Mastery
### Practical Teaching & Self-Learning Curriculum

---

# 1. INTRODUCTION
This manual is a progressive, hands-on teaching and self-learning curriculum for **Git**, designed to take learners from zero prior version control experience all the way to **Git mastery**.

Following a structured lab-manual format, the modules progress step by step — starting from installing and configuring Git, understanding the Three-Tree architecture, and inspecting commit history, to branching, resolving merge conflicts, collaborating via remotes, rewriting history cleanly with interactive rebase, recovering lost work with reflog, debugging with bisect, exploring Git's internal object model, and adopting industry workflows and hooks.

Every module includes a **Core Lab Guide** (Aim, Theory, Hands-On Terminal Walkthrough, and Expected Output) paired with a dedicated **Concept Notes** file featuring real-world analogies, ASCII architecture diagrams, common pitfalls, and quick-reference tables.

---

# 2. COURSE OBJECTIVES
- To understand Distributed Version Control Systems (DVCS) and configure Git across system, global, and local scopes.
- To master the **Three-Tree Workflow** (Working Directory, Staging Area, Local Repository) and craft clean, atomic commits.
- To navigate and audit repository history using `git log`, `git diff`, `git show`, and `git blame`.
- To develop features safely using lightweight **Branches**, **Merging**, and structured **Conflict Resolution**.
- To collaborate on team projects using **Remote Repositories** (`fetch`, `pull`, `push`, Fork & Pull Request workflows).
- To safely undo mistakes using `git restore`, `git reset`, `git revert`, `git stash`, and `git worktree`.
- To maintain linear, readable history via **Interactive Rebasing**, **Squashing**, and **Cherry-Picking**.
- To recover lost commits with **Reflog** and pinpoint regressions automatically using **Git Bisect**.
- To understand **Git Internals** (blobs, trees, commits, refs, and the `.git` directory) and automate standards with **Git Hooks** and **Workflows**.

---

# 3. SOFTWARE REQUIREMENTS
- **Git**: Git 2.30+ (2.40+ recommended for modern `switch`, `restore`, and `--update-refs` support)
- **Terminal / Shell**: Bash, Zsh, Git Bash (Windows), or PowerShell
- **Text Editor / IDE**: VS Code, Vim, Nano, Neovim, or JetBrains IDEs
- **Remote Hosting (for Module 06+)**: GitHub, GitLab, or Gitea account (optional for local-only modules)
- **OS**: Linux, macOS, or Windows 10 / 11

---

# 4. CURRICULUM MODULES

## Part I — Git Fundamentals (Basics)
| No. | Topic | Lab Guide | Notes |
|-----|-------|-----------|-------|
| 01 | Introduction, Installation & Configuration | [**Mod01_Setup_And_Config.md**](Module_01/Mod01_Setup_And_Config.md) | [Notes](Module_01/Mod01_Setup_And_Config_Notes.md) |
| 02 | Initializing Repos & Three-Tree Workflow | [**Mod02_Repo_And_Three_Trees.md**](Module_02/Mod02_Repo_And_Three_Trees.md) | [Notes](Module_02/Mod02_Repo_And_Three_Trees_Notes.md) |
| 03 | Inspecting History & Comparing Changes | [**Mod03_History_And_Diffs.md**](Module_03/Mod03_History_And_Diffs.md) | [Notes](Module_03/Mod03_History_And_Diffs_Notes.md) |

## Part II — Branching, Merging & Collaboration
| No. | Topic | Lab Guide | Notes |
|-----|-------|-----------|-------|
| 04 | Branching Fundamentals & HEAD Pointer | [**Mod04_Branching_And_HEAD.md**](Module_04/Mod04_Branching_And_HEAD.md) | [Notes](Module_04/Mod04_Branching_And_HEAD_Notes.md) |
| 05 | Merging & Resolving Merge Conflicts | [**Mod05_Merging_And_Conflicts.md**](Module_05/Mod05_Merging_And_Conflicts.md) | [Notes](Module_05/Mod05_Merging_And_Conflicts_Notes.md) |
| 06 | Remote Repositories & Team Collaboration | [**Mod06_Remotes_And_Collaboration.md**](Module_06/Mod06_Remotes_And_Collaboration.md) | [Notes](Module_06/Mod06_Remotes_And_Collaboration_Notes.md) |

## Part III — Undoing, Stashing & Releases
| No. | Topic | Lab Guide | Notes |
|-----|-------|-----------|-------|
| 07 | Undoing Mistakes: Restore, Reset & Revert | [**Mod07_Undoing_Changes.md**](Module_07/Mod07_Undoing_Changes.md) | [Notes](Module_07/Mod07_Undoing_Changes_Notes.md) |
| 08 | Stashing, Worktrees & Tagging Releases | [**Mod08_Stash_Worktrees_Tags.md**](Module_08/Mod08_Stash_Worktrees_Tags.md) | [Notes](Module_08/Mod08_Stash_Worktrees_Tags_Notes.md) |

## Part IV — Git Master (Rewriting, Debugging & Internals)
| No. | Topic | Lab Guide | Notes |
|-----|-------|-----------|-------|
| 09 | Rebasing, Cherry-Pick & Interactive Cleanup | [**Mod09_Rebase_And_CherryPick.md**](Module_09/Mod09_Rebase_And_CherryPick.md) | [Notes](Module_09/Mod09_Rebase_And_CherryPick_Notes.md) |
| 10 | Recovery & Debugging: Reflog & Bisect | [**Mod10_Reflog_And_Bisect.md**](Module_10/Mod10_Reflog_And_Bisect.md) | [Notes](Module_10/Mod10_Reflog_And_Bisect_Notes.md) |
| 11 | Git Internals & Plumbing Commands | [**Mod11_Git_Internals.md**](Module_11/Mod11_Git_Internals.md) | [Notes](Module_11/Mod11_Git_Internals_Notes.md) |
| 12 | Workflows, Hooks, Submodules & Mastery | [**Mod12_Workflows_Hooks_Mastery.md**](Module_12/Mod12_Workflows_Hooks_Mastery.md) | [Notes](Module_12/Mod12_Workflows_Hooks_Mastery_Notes.md) |

## Quick Reference
- [**GIT_CHEATSHEET.md**](GIT_CHEATSHEET.md) — Condensed command reference organized by daily task and mastery level.

---

# 5. GENERAL INSTRUCTIONS
- Each module in this manual follows a consistent 4-part structure:
  - **Aim** — Defines the learning objective and practical outcome of the lab.
  - **Theory** — Explains the core commands, architecture, and conceptual foundations clearly.
  - **Hands-On Implementation** — Provides a complete, reproducible sequence of terminal commands to run in a practice directory.
  - **Expected Output** — Displays realistic terminal outputs for verification.
- Each module is accompanied by a **`_Notes.md`** companion guide containing visual mental models, ASCII diagrams, common pitfalls, and comparison tables.
- Practice in an isolated sandbox folder (e.g., `~/git-practice/`) before running history-rewriting commands (`reset --hard`, `rebase`, `filter`) on real production repositories.
- Verify your installed Git version with `git --version`; modern commands like `git switch` and `git restore` require Git 2.23+.

---

# 6. LEARNING & ASSESSMENT RUBRIC
- **Hands-On Lab Completion**: Executing each walkthrough cleanly in a local sandbox repository.
- **Conflict & Recovery Drills**: Demonstrating conflict resolution (Module 05) and reflog recovery (Module 10) without data loss.
- **Clean Commit Hygiene**: Writing atomic commits with meaningful messages (Module 02 & Module 09).
- **Concept Mastery**: Explaining the "why" behind Git's snapshot model, pointers, and internals.

---

# 7. CONCLUSION
Mastering Git transforms how developers build, debug, and collaborate on software. By progressing from basic staging and committing to internals, interactive rebasing, and automated debugging, learners gain complete confidence in navigating any repository state and recovering from any mistake.

---

**Computer Science & Software Engineering — Git Mastery Track**
