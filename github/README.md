# Github

Github is a web-based platform that uses Git for version control and collaboration. It allows developers to host, review, and manage code repositories. Key features of GitHub include:
- control and tracking of code changes over time
- manage code history
- facilitate collaboration among multiple developers
- cloud hosting and collaboration provider
- git repository hosting service
- pull requests for code reviews and discussions

### From Local to Remote Repository

![alt text](image-1.png)
```bash
- git remote add origin <repository_url> - Link local repository to remote GitHub repository
```
origin is the default name for the remote repository
```bash
git branch -M main - Rename the default branch name to main
git push -u origin main - Push local commits to the remote repository on GitHub
```
-u sets the upstream tracking for the main branch to origin/main. This allows future git push and git pull commands to default to this remote branch.

from now on, you can simply use git push and git pull without specifying the remote and branch names.

If you use 'git push origin main' in the future, you need to use the full command without -u for every push.

git brach - List all branches in the repository; * indicates the current branch.

git branch -a - List all branches, including remote-tracking branches.

git branch -r - List only remote-tracking branches.

### Branches
Local Branches: exist only in your local repository.

Remote Branches: exist on the remote repository (e.g., GitHub) and are prefixed with 'origin/'.

Remote-tracking Branches: references to the state of branches in the remote repository.

![alt text](image.png)

git branch -a - List all branches, including remote-tracking branches.

git ls-remote - List references in a remote repository, showing all branches and tags.

git fetch origin - Fetch updates from the remote repository without merging.

git pull origin branch_name - Fetch and merge changes from the specified remote branch into the current local branch.

git push origin branch_name - Push local branch changes to the specified remote branch.

git branch --track branch_name origin/branch_name - Create a new local branch that tracks the specified remote branch.

git remote - List all configured remote repositories.

git remote show origin - Show details about the specified remote repository.

git branch -vv - Show local branches with their upstream tracking branches and last commit info.

### From remote to Local Repository
![alt text](image-2.png)
git clone <repository_url> - Clone a remote repository to your local machine.

This command creates a local copy of the repository, including all branches and commit history.

git clone -b branch_name <repository_url> - Clone a specific branch from the remote repository.

This command creates a local copy of the specified branch only.

git checkout -b branch_name origin/branch_name - Create and switch to a new local branch that tracks the specified remote branch.

This is useful when you want to work on a branch that exists in the remote repository but not yet in your local repository.

git fetch origin - Fetch updates from the remote repository without merging.

This command updates your local copy of the remote-tracking branches.

git pull origin branch_name - Fetch and merge changes from the specified remote branch into the current local branch.

This command combines fetching and merging in one step.

git push origin branch_name - Push local branch changes to the specified remote branch.

This command uploads your local commits to the remote repository.

git remote - List all configured remote repositories.

This command shows the names of the remote repositories you have set up.

git remote show origin - Show details about the specified remote repository.

This command provides information about the remote repository, including its URL and branches.

git branch -vv - Show local branches with their upstream tracking branches and last commit info.

This command helps you see which local branches are tracking which remote branches and their latest commit details.

### Deleting Remote Branches & Public commits
git branch -d branch_name - Delete a local branch that has been merged.

This command removes the specified branch from your local repository.

git branch --delete origin/branch_name - Delete a remote-tracking branch from your local repository.

This command removes the reference to the specified remote branch in your local repository.

git push origin --delete branch_name - Delete a remote branch from the remote repository.

This command removes the specified branch from the remote repository.

git revert commit_hash - Create a new commit that undoes the changes made in the specified commit.

This command is used to undo changes without altering the commit history.

git reset --hard commit_hash - Reset the current branch to the specified commit, discarding all changes after that commit.

This command is used to completely remove commits from the branch history. Use with caution, especially for public commits.
git push origin branch_name --force - Force push changes to the remote branch, overwriting its history.
This command is used after a hard reset to update the remote branch. Use with caution, as it can overwrite changes made by others.
