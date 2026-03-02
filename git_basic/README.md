# Git Commands Cheat Sheet

## Initializing Git
- `git init` – Initialize a new Git repository.
- `git status` – Check the status of your working directory and staging area.

## Configuring User Information
- `git config --global user.name "Your Name"` – Set your name for Git commits.
- `git config --global user.email "your.email@example.com"` – Set your email for Git commits.

## Adding Files to Staging Area
- `git add <filename>` – Stage a specific file for the next commit.
- `git add .` – Stage all changes in the working directory for the next commit.
- `git add <file1> <file2>` – Stage multiple specific files for the next commit.

## Committing Changes
- `git commit -m "commit message"` – Commit staged changes with a descriptive message.

## Viewing History and Changes
- `git log` – View the commit history (press `q` to exit).
- `git diff` – View changes between the working directory and staging area.
- `git diff --staged` – View changes between the staging area and the last commit.

## Undoing Changes
- `git checkout -- <filename>` – Discard changes in the working directory for a specific file.
- `git checkout <last_commit_hash>` – Switch to a specific commit. The working directory will reflect the state at that commit.

## Branching and Merging
- `git branch` – List all branches in the repository; `*` indicates the current branch.
- `git branch <branch_name>` – Create a new branch with the specified name.
- `git checkout <branch_name>` – Switch to the specified branch.
- `git checkout -b <branch_name>` – Create and switch to a new branch in one command.
- `git switch <branch_name>` – Switch to the specified branch (alternative to `git checkout`).
- `git switch -c <branch_name>` – Create and switch to a new branch (alternative to `git checkout -b`).
- `git merge <branch_name>` – Merge the specified branch into the current branch.
- `git log` – View the commit history with details like commit hash, author, date, and message.

### HEAD and Detached HEAD
- `HEAD` – Points to the latest commit on the current branch.
- **Detached HEAD** – Occurs when you checkout a specific commit. Commits made in this state are not associated with any branch.

## Removing Files from the Repository
- `git rm <filename>` – Remove a file from the working directory and stage the removal for the next commit.
- `git rm --cached <filename>` – Unstage a file but keep it in the working directory.

## Undoing Unstaged Changes
- `git checkout -- <filename>` – Discard changes in the working directory for a specific file.
- `git restore <filename>` – Discard changes in the working directory for a specific file (alternative to `git checkout -- <filename>`).
- `git restore .` – Discard all changes in the working directory (alternative to `git checkout -- .`).
- `git clean -f` – Remove untracked files from the working directory.
- `git clean -fd` – Remove untracked files and directories from the working directory.
- `git clean -d -n` – Preview which untracked files and directories would be removed without actually deleting them.

## Undoing Staged Changes
- `git reset <filename>` – Unstage a specific file, keeping the changes in the working directory.
- `git reset` – Unstage all files, keeping the changes in the working directory.
- `git reset --hard` – Discard all changes in the working directory and staging area, reverting to the last commit.
- `git restore --staged <filename>` – Unstage a specific file (alternative to `git reset <filename>`).
- `git restore --staged .` – Unstage all files (alternative to `git reset`).

## Viewing Differences
- `git diff` – View changes between the working directory and staging area.
- `git diff --staged` – View changes between the staging area and the last commit.

## Merging Branches
- `git merge <branch_name>` – Merge the specified branch into the current branch.

## Viewing Commit History
- `git log` – View the commit history.
- `git log --oneline` – View a condensed version of the commit history.
- `git log --graph --oneline --all` – View a graphical representation of the commit history for all branches.

## Deleting Branches
- `git branch -d <branch_name>` – Delete a local branch that has been merged.
- `git branch -D <branch_name>` – Force delete a local branch, even if it hasn't been merged.
- `git branch -D <branch1> <branch2>` – Force delete multiple local branches.

## Renaming Branches
- `git branch -m <old_branch_name> <new_branch_name>` – Rename a local branch.
- `git branch -m <new_branch_name>` – Rename the current local branch.

## Committing Detached HEAD Changes
- `git switch -c <new_branch_name>` – Create a new branch from the detached HEAD state and switch to it.
- `git checkout -b <new_branch_name>` – Create a new branch from the detached HEAD state and switch to it (alternative to `git switch -c`).

## .gitignore File
A `.gitignore` file tells Git which files or directories to ignore in a project. This helps prevent certain files from being tracked by Git, such as temporary files, build artifacts, or sensitive information.

### Common Patterns
- `*.log` – Ignore all `.log` files.
- `build/` – Ignore the `build` directory.
- `secret.txt` – Ignore a specific file named `secret.txt`.
- `!node_modules/` – Do not ignore the `node_modules` directory.

After creating or modifying the `.gitignore` file, you need to stage and commit it to apply the changes to the repository.