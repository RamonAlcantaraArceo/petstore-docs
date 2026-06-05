# Git Reset & Clean

# 🧩 What Are `git reset` and `git clean`?

Git provides two powerful tools for restoring your working directory to a known state:

- **`git reset`** moves your branch pointer `(HEAD)` to another commit and optionally updates your staging area and working directory.
- **`git clean`** removes untracked and ignored files from your working directory.

Together, they allow you to:
- Undo commits  
- Re-stage or unstage changes  
- Remove build artifacts  
- Return your repo to a “fresh clone” state  
- Recover from messy working directories  

# 🔄 Reset

`git reset` has three modes, each affecting different parts of your working directory.

Some of its modes are:

- `--soft` keeps everything staged
- `--mixed` unstages but keeps edits
- `--hard` deletes uncommitted work

## 🟦 `--soft` Undo commits, keep changes staged

Moves HEAD to another commit but **keeps all changes staged**.

```bash
git reset --soft HEAD~1
```

Useful for:

- Fixing commit messages
- Squashing multiple commits
- Moving commits to another branch

## 🟧 `--mixed` Undo commits, keep changes unstaged

This is the default reset mode.
Moves HEAD and updates the index (staging area), but keeps your working directory unchanged.

```bash
git reset HEAD~1
```

Useful for:

- Unstaging changes
- Reworking commits without losing edits

## 🔥 `--hard` Undo commits AND delete changes

Moves HEAD and resets both the index and working directory to match the target commit.

```bash
git reset --hard abc1234
```

Useful for:

- Throwing away local changes
- Returning to a clean commit state
- Recovering from broken experiments
- ⚠️ This deletes uncommitted work.

# 🧹 Clean

`git clean` removes files Git is not tracking.

Some of its options include:

- `-f` = force
- `-d` = remove directories
- `-x` = remove ignored files too
- `-n` = Don’t actually remove anything, just show what would be done

## 🧽 Remove untracked files

```bash
git clean -fd
```

## 💣 Remove untracked + ignored files (full wipe)
Equivalent to a “fresh clone” cleanup.

```bash
git clean -fdx
```

## 🧪 Dry run (preview only)

```bash
git clean -fdxn
```

# 🧼 Full Cleanup Workflow

To completely reset your repo to the last commit and remove everything else:

```bash
git reset --hard
git clean -fdx
```
This restores your repo to the exact state of the most recent commit.

# 🧨 Troubleshooting

## `“fatal: You must specify a commit to reset to”`

You ran git reset --soft without a commit.

Correct usage:

    git reset --soft HEAD~1


## `“nothing to clean”`

Your repo has no untracked files.

    “would remove …” (dry run)

You used -n — remove n to actually delete:

    git clean -fdx


# 📚 Official Documentation
These links always contain the most up-to-date details:

- Git Reset: https://git-scm.com/docs/git-reset
- Git Clean: https://git-scm.com/docs/git-clean
- Git Status: https://git-scm.com/docs/git-status
- Git CLI Reference: https://git-scm.com/docs
