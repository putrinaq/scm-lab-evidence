# Session 1 reflection

Method: the local work in this session was done with the Git command line. The GitHub Skills exercise was done in the browser.

## Q1. Why is a commit history useful when maintaining software?

A commit history shows what changed, who changed it, when, and why. If a bug appears, a maintainer can look through the history to find the commit where the behaviour changed and read only that difference. In my repository, "Add .gitignore" and "Add Session 1 notes" are separate commits, so if ignored files started behaving wrongly I could check the first one without reading unrelated work. Small commits with clear messages also make it easier to undo one change safely.

## Q2. What is the difference between Git and GitHub?

Git is the version control program that runs on my computer and records commits and branches. GitHub is an online service that stores copies of Git repositories and adds features such as issues and pull requests. I used Git to make commits in my local scm-lab-evidence folder and then pushed them to GitHub. In the skills-introduction-to-github exercise repository, I worked on GitHub in the browser to create a branch, commit PROFILE.md and merge a pull request.

## Q3. What risk is reduced by using a branch and a pull request instead of changing main directly?

Working on a branch keeps unfinished or broken changes away from main, which should stay usable. The pull request shows exactly what will change before it is merged. This gives someone the chance to spot mistakes or secrets first. It also leaves a record of why the change was accepted.

## Q4. Which commands changed only my computer, and which changed GitHub?

git add, git commit, git switch, git merge, git branch -d and git restore changed only my local repository or working folder. git clone and git pull downloaded from GitHub and changed only my computer. git remote -v, git status, git diff and git log only displayed information. git push was the command that changed GitHub.

## Concept table

| Term | Definition |
|---|---|
| Repository | A project folder together with its full history. |
| Working tree (working directory) | The files I can see and edit right now. |
| Staging area (index) | The list of changes chosen to go into the next commit. |
| Commit | A saved snapshot with a message, an author and a date. |
| Branch | A movable pointer to a line of commits, used to work in parallel. |
| Merge | Combining the work of one branch into another. |
| Remote | A copy of the repository on another server, such as origin on GitHub. |
| Push / Pull / Clone | Upload commits / download and combine new commits / copy a remote repository for the first time. |
