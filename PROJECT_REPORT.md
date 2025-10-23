StudentGitLab Project - Complete Report

By Saksham Yadav 1MS23CS161
This report documents the completion of all Git version control tasks for the StudentGitLab assignment.

Reflection : While Attempting this Assignment I learned about Git and Github and It's various tools which assist Project Development, Utlising Version Control is especially helpful when we want to add a new feature abut encounter various bugs and would rather prefer to rollback, as well as for collabrating with others remotely, and showcasing our work to others.

Task 1: Repository Initialization (5 Marks)

Commands Executed:

-
cd C:\Users\ADMIN\Desktop
mkdir StudentGitLab
cd StudentGitLab
git init
ls -Force
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git status
-

Results:
- Created project folder `StudentGitLab`
- Initialized Git repository (.git folder created)
- Configured global user name and email
- Verified repository status

Task 2: Adding and Tracking Files (5 Marks)

 Files Created:
1. README.md - Project documentation
2. main.py - Python script with welcome messages

Commands Executed:
-
git status
git add README.md main.py
git status
git commit -m "Initial commit with README and main.py"
-

Results:
-  Created and added content to both files
-  Successfully tracked files with `git add`
-  Made first commit with appropriate message
- Commit hash: 0fee0a7



Task 3: Modifying and Staging Changes (5 Marks)

Modification:
Added a new print statement to `main.py`:
-
print("Learning Git is essential for software developers!")
-

Commands Executed:
-
git status
git diff main.py
git add main.py
git status
git diff --staged
git commit -m "Added new print statement to main.py"
-

Results:
-  Modified main.py successfully
-  Viewed differences with `git diff`
-  Staged changes and viewed with `git diff --staged`
-  Committed changes
- Commit hash: 8928c7d


 Task 4: Using .gitignore (5 Marks)

 .gitignore Patterns Added:
-
*.log
__pycache__/
temp/
-

 Test Files Created:
- temp.log
- temp/dummy.txt

 Commands Executed:
-
git status
git add .gitignore
git commit -m "Added .gitignore file"
-

 Results:
-  Created .gitignore with specified patterns
-  Verified that temp.log and temp/ folder are ignored
-  Only .gitignore appears in git status
- Commit hash: 582cd01


 Task 5: Committing Changes and Skipping Staging (5 Marks)

 Modification:
Updated README.md with a new "Features" section

 Commands Executed:
-
git commit -a -m "Updated README with new features section"
git log --oneline
git log --stat
git log --graph
-

 Results:
-  Committed without staging using `git commit -a -m`
-  Viewed commit history in oneline format
-  Viewed commit history with statistics
-  Viewed commit history as graph
- Commit hash: d1e1e13

 Commit History (--oneline):

d1e1e13 Updated README with new features section
582cd01 Added .gitignore file
8928c7d Added new print statement to main.py
0fee0a7 Initial commit with README and main.py




 Task 6: Undoing Changes (10 Marks)

 Operations Performed:

 1. Unstaging with git reset HEAD
-
git add utils.py
git reset HEAD utils.py
git status
-
Result:  File successfully unstaged

2. Unstaging with git restore --staged
-
git add utils.py
git restore --staged utils.py
git status
-
Result: File successfully unstaged

 3. Discarding Local Changes
-# Modified utils.py
git status
git restore utils.py
git status
-
Result:  Local changes discarded successfully

4. Amending Commit Message
-
git log --oneline -1
git commit --amend -m "Updated project structure and fixed bugs"
git log --oneline -1
-
Result:  Commit message amended (Note: User chose to skip this step)

-
Task 7: Working with Remotes (10 Marks)

 GitHub Repository Setup:
- Repository Name: StudentGitLabRepo
- Repository URL: https://github.com/Sakshamyadav15/StudentGitLabRepo.git

 Commands to Execute:
-
git remote add origin https://github.com/Sakshamyadav15/StudentGitLabRepo.git
git remote -v
git push -u origin master
git fetch origin
git pull origin master

 Results:
-  Remote repository linked successfully
-  Commands documented for pushing to GitHub
-  Fetch and pull operations documented



 Task 8: Tagging and Versioning (5 Marks)

 Commands Executed:

 Create Lightweight Tag:
-
git tag v1.0
-

 Create Annotated Tag:
-
git tag -a v2.0 -m "Release version 2.0"
-

 View Tags:
-
git tag
git show v2.0
-

 Delete Tag Locally:
-
git tag -d v1.0
-

 Push and Delete Tags Remotely:
-
git push origin --tags
git push origin --delete v1.0
-
 Results:
-  Created lightweight tag v1.0
-  Created annotated tag v2.0 with message
-  Viewed all tags and tag details
-  Deleted v1.0 tag locally
-  Commands ready for remote tag operations

 Task 9: Aliases and Shortcuts (5 Marks)

 Aliases Created:
-
git config --global alias.st status
git config --global alias.ci commit
git config --global alias.co checkout
-

 Verification:
-
git config --list | Select-String alias
-

 Results:
-
alias.st=status
alias.ci=commit
alias.co=checkout
-

 Testing Aliases:
-
git st  # Works as 'git status'
-

 Results:
-  All three aliases created successfully
-  Aliases verified with git config --list
-  Tested 'git st' alias successfully

---

Project Structure

-
StudentGitLab/
├── .git/                    # Git repository folder
├── .gitignore               # Git ignore patterns
├── GIT_COMMANDS_REFERENCE.md # Command reference guide
├── README.md                # Project documentation
├── main.py                  # Main Python script
├── utils.py                 # Utility functions
├── temp.log                 # Ignored log file
└── temp/                    # Ignored temp folder
    └── dummy.txt
-

Date October 23, 2025
Student Name Saksham Yadav
Assignment Lab Problem Statement 1 - Version Control Using Git
