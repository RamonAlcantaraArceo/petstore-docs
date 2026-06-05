# Git Quick Reference


## Git Worktrees

Git worktrees let you check out multiple branches of the same repository **at the same time**, each in its own folder.  
They’re perfect for `gh-pages`, documentation builds, experiments, a pull request or parallel feature development.

Once a worktree is created, just cd into that folder and use Git normally. A worktree behaves like a standalone checkout of the branch it represents, so anything you do inside it — commits, merges, rebases, pushes, builds — applies directly to that branch.

For the more details, see: **[Git Worktrees](worktrees.md)**.

### 🛠 Common Commands

| Task                   | Command                               |
|------------------------|---------------------------------------|
| 🚀 Create worktree     | `git worktree add <path> <branch>`    |
| 🌱 Create + new branch | `git worktree add <path> -b <branch>` |
| 🧹 Remove worktree     | `git worktree remove <path>`          |
| 💥 Force remove        | `git worktree remove <path> --force`  |
| 📂 List worktrees      | `git worktree list`                   |
| 🧽 Prune stale         | `git worktree prune`                  |
| 🔓 Unlock              | `git worktree unlock <path>`          |

## 🧹 Git Reset & Clean — Quick Reference

Git reset and clean commands let you return your working directory to a known, committed state.
They’re perfect for undoing commits, cleaning up untracked files, removing build artifacts, or restoring the repo to a “fresh clone” state.

For more details, see: **[Git Reset & Clean](reset_clean.md)**.

### 🛠 Common Commands

| Task                                   | Command Example                                   |
|----------------------------------------|----------------------------------------------------|
| 🔄 Reset tracked files to last commit  | `git reset --hard HEAD`                            |
| 💥 Reset to a specific commit (HARD)   | `git reset --hard abc1234`                         |
| 🟦 Reset to a specific commit (SOFT)   | `git reset --soft HEAD~1`                          |
| 🧽 Clean untracked files               | `git clean -fd`                                    |
| 💣 Clean *everything* (incl. ignored)  | `git clean -fdx`                                   |
| 🧪 Dry‑run clean (preview only)        | `git clean -fdxn`                                  |
| 🧼 Full cleanup (reset + clean)        | `git reset --hard && git clean -fdx`               |

