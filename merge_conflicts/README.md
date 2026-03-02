# Advanced Git Commands & Concepts

---

## Stashing
Stashing temporarily saves changes that are not ready to be committed, allowing you to switch branches or work on other tasks without losing your work.

> The latest stash is always at the top of the stash list (`stash@{0}`).

### Common Stash Commands
- `git stash`  
  Save current changes to a new stash and revert the working directory to the last commit.

- `git stash push -m "message"`  
  Save current changes with a descriptive message.

- `git stash list`  
  List all created stashes.

- `git stash apply stash@{n}`  
  Apply changes from the nth stash without removing it from the stash list.

- `git stash pop stash@{n}`  
  Apply changes from the nth stash and remove it from the stash list.

- `git stash drop stash@{n}`  
  Delete the nth stash from the stash list.

---

## Bringing Lost Data Back
Git provides tools to recover lost commits or changes.

- `git reflog`  
  Show a log of all actions (commits, checkouts, resets, etc.) along with their commit hashes.

- `git reset --hard <commit_hash>`  
  Reset the current branch to a specific commit, discarding all changes made after it.

- `git reset --hard HEAD@{n}`  
  Reset the branch to the state it was in `n` actions ago.  
  ⚠️ The latest commits will be lost and the `HEAD` pointer will move back.

---

## Fast-Forward Merge
A fast-forward merge happens when the current branch has no new commits and can simply move forward to the latest commit of the merged branch.

```bash
git checkout main
git merge feature-branch
```
## Merge Options

### Fast-Forward Merge
```bash
git merge feature-branch
```
- Performs a fast-forward merge if possible.
- The branch pointer simply moves forward.
- No merge commit is created.

### Squash Merge
```bash
git merge --squash feature-branch
```
- Combines all changes from the feature branch into a single commit.
- A commit must be created manually after the squash.

### No Fast-Forward Merge
```bash
git merge --no-ff feature-branch
```
- Forces Git to create a merge commit.
- Preserves branch history even if fast-forward is possible.

### Recursive Merge
The default merge strategy used when two branches have diverged from a common ancestor.
```bash
git checkout main
git merge feature-branch
```
How It Works
- Git performs a three-way merge.
- Changes from both branches are compared against their common ancestor.
- Conflicts must be resolved manually if they occur.

### Undoing a Merge
Reset to Pre-Merge State
```bash
git reset --hard HEAD~1
```
- Resets the branch to the commit before the merge attempt.
- Discards all merge-related changes.

### Alternative: Squash Merge
```bash
git merge --squash feature-branch
```
- Combines all feature branch changes into a single commit.
- No merge commit is created.

## Rebasing

Rebasing replays commits from one branch onto another, resulting in a linear commit history.
```bash
git checkout feature-branch
git rebase main
```
### Rebase Behavior
- Commits from feature-branch are replayed on top of main.
- Conflicts must be resolved manually if prompted.
- Continue the rebase after resolving conflicts.

### Finish After Rebase
```bash
git checkout main
git merge feature-branch
```
- This merge is usually a fast-forward merge.
- Keeps history clean and linear.

### Useful Logs
```bash
git log --oneline
```
- View a condensed commit history.
```bash
git log --graph --oneline --all
```
- View a graphical representation of all branches.

## Merge Conflicts

A merge conflict occurs when Git cannot automatically resolve changes made to the same lines in multiple branches.

### Conflict Resolution Steps
- Git marks conflicted files with conflict markers.
- Manually edit the files to resolve conflicts.
- Stage the resolved files.
- Complete the merge with a commit.

### Conflict Commands
```bash
git merge <branch_name>
```
- Attempt to merge a branch.
- Git reports conflicts if any exist.
```bash
git merge --abort
```
- Abort the merge and restore the branch to its previous state.
```bash
git log --merge
```
- Show commit history related to the merge.
```bash
git status
```
- Display unmerged paths and conflicted files.

## Cherry-Pick

Cherry-picking applies specific commits from one branch to another.
    
```bash
git checkout target-branch
git cherry-pick <commit_hash>
```
- Applies individual commits without merging entire branches.
- Can be repeated for multiple commits.
```bash
git log
```
- View commit hashes and messages.

## Tags

Tags mark specific points in commit history, commonly used for releases.

### Creating Tags
```bash
git tag v1.0 <commit_hash>
```
- Create a lightweight tag.
```bash 
git tag -a v1.0 -m "Version 1.0" <commit_hash>
```
- Create an annotated tag with a message.

### Managing Tags
```bash
git tag
```
- List all tags.
```bash
git show v1.0
```
- Show details of a specific tag.
```bash
git checkout v1.0
```
- Switch to the repository state at the tag (detached HEAD).
```bash
git checkout master
```
- Switch back to the main branch.
```bash
git tag -d v1.0
```
- Delete a local tag.
```bash
git push origin --tags
```
- Push all local tags to the remote repository.