# Git Worktrees

This document expands on the quick reference and explains how worktrees behave, why they’re useful, and how to use them effectively in real projects.

---

# 🧩 What Is a Worktree?

A **worktree** is an additional working directory attached to the same Git repository.  
Each worktree:
- Has its own folder  
- Has its own checked-out branch  
- Shares the same `.git` object database  

This allows you to work on multiple branches **simultaneously** without stashing, committing half-done work, or constantly switching.

---

# 🚀 Creating Worktrees

## Create a worktree for an existing branch

git worktree add ../myrepo-gh-pages gh-pages

Create a worktree and a new branch
git worktree add ../feature-login -b login-page

Create a detached HEAD worktree
Useful for experiments:
git worktree add ../experiment --detach

---
📂 Listing Worktrees
git worktree list

Output includes:
Path
Branch
HEAD commit
Status (locked, prunable, etc.)
---
🧹 Removing Worktrees
Safe remove
git worktree remove ../myrepo-gh-pages

Force remove
git worktree remove ../myrepo-gh-pages --force

Clean up stale entries
(If you deleted the folder manually)
git worktree prune

---
🔄 Keeping Worktrees in Sync
Worktrees share the same repo, but branches still need updates.
Update main repo
git pull

Merge main into a worktree branch
cd ../myrepo-gh-pages
git merge main

Or rebase for a clean history
git rebase main

---
🧠 Worktree Rules You Must Remember
A branch can only be checked out in one worktree at a time
Worktrees share the same .git directory
Deleting a worktree folder manually leaves behind stale metadata
Worktrees are perfect for:
gh-pages deployments
Documentation builds
Parallel feature development
Hotfixes without interrupting your main work
Experiments in isolated folders
---
🛠 Common Workflows
📦 Documentation / gh-pages Workflow
Create the worktree
git worktree add ../myrepo-gh-pages gh-pages

Build docs into the worktree
npm run build
cp -r dist/* ../myrepo-gh-pages/
cd ../myrepo-gh-pages
git add .
git commit -m "Update docs"
git push

---
🧨 Troubleshooting
“fatal: ‘gh-pages’ is already checked out”
You already have a worktree for that branch:
git worktree list

“worktree is locked”
git worktree unlock ../myrepo-gh-pages

“not a valid worktree”
You deleted the folder manually:
git worktree prune

---
📚 Official Documentation
These links always contain the most up-to-date details:
Git Worktrees: https://git-scm.com/docs/git-worktree (git-scm.com in Bing)
Git Branching: https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell (git-scm.com in Bing)
Git Internals: https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain (git-scm.com in Bing)
Git CLI Reference: https://git-scm.com/docs
