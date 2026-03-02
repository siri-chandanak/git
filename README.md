# Git
- control and tracking of code changes over time
- manage code history

## Windows Command Prompt
- open cmd.exe
- navigate to project folder using `cd` command
- Three core directories:
  - `C:\Users\YourUsername` - User home directory
  - `C:\Windows\System32` - System files directory
  - `C:\` - Root directory of the C drive
Absolute Path: full path from root directory (e.g., C:\Users\YourUsername\Documents\Project)
Relative Path: path relative to current directory (e.g., Documents\Project)
dir - list files and folders in current directory
cd .. - move up one directory
cd foldername - move into specified folder
C: - switch to C drive
D: - switch to D drive
mkdir foldername - create new folder
echo Hello World > file.txt - create new text file with content
type file.txt - display content of text file
cls - clear the command prompt screen
del file.txt - delete specified file
rmdir foldername - delete specified folder
copy source.txt destination.txt - copy file
copy foldername destinationfolder /E - copy folder and its contents
copy foldername\* destinationfolder /E - copy only contents of folder
move source.txt destination.txt - move/rename file
move foldername destinationfolder - move/rename folder
move foldername\* destinationfolder - move contents of folder

## Version Management with git

![alt text](image.png)
- By default, git stores all commits in the so-called master/main branch. 
- .git folder is called the git repository and contains all the information about the project’s history.
- The working directory is the folder where you have your project files.
- All the versions of your files are stored in the git repository.
- To perform these version management actions, the repository contains two main areas:
  - Staging area (also called index) is a file, also inside the .git folder, that stores information about what will go into your next commit.
  - Commits(Objects Folder) are like snapshots of your project at a given point in time.
- Git tracks changes to files and folders in your working directory.
- When you make changes to files, git sees them as modified but not yet saved in the repository.
- To save changes to the repository, you need to stage them first using the git add command.
- After staging, you can commit the changes using the git commit command, which creates a new commit in the repository.
- Each commit has a unique identifier (SHA-1 hash) and contains information about the changes made, the author, and a commit message.
- You can view the history of commits using the git log command.

## Braches & Commits
- Branches are separate lines of development in a git repository.
- With branches, we can create a completely seperate working directory for new features or bug fixes without affecting the main codebase.
- The default branch in git is called master or main.
- You can create new branches using the git branch command and switch between branches using the git checkout command.
- Initially, the created branch will have same content as the branch it was created from and also the same commit history.
- Merging branches is done using the git merge command, which combines changes from one branch into another.
- Conflicts may arise during merging if changes in different branches affect the same lines of code. These conflicts need to be resolved manually.
- Tags are used to mark specific points in the commit history, often for releases.
- You can create tags using the git tag command.

## GitHub
- largest development platform
- cloud hosting and collaboration provider
- git repository hosting service
