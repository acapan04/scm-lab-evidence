\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?



A commit history is like a diary of the project. Every commit records what changed, who changed it and when, so I can look back instead of guessing. For instance, if the README suddenly lost my name and student ID, I could run git log and find the commit "Add student name to README" (9a3ba30) to see exactly when it was added and which later commit changed it. I could then use that commit to undo or fix the mistake. It also lets a team see why something was changed because each commit has a message explaining it. That's it.



\## Q2. What is the difference between Git and GitHub?



Git is the version control tool that runs on my own computer. I used it to create commits, branches and merges in my local scm-lab-evidence folder, even without internet. GitHub is an online service that stores Git repositories and adds features like pull requests and issues. In the exercise repository (skills-introduction-to-github), I used GitHub in the browser to open and merge a pull request. For scm-lab-evidence, I built the history with Git first, then used git push to publish it to GitHub so others can see and copy it.





\## Q3. Why use a branch and pull request instead of changing main directly?



Working on a branch means my changes are kept separate, so main always stays in a working state. If I made a mistake in PROFILE.md, it would only affect my-first-branch and nobody would get broken work. The pull request (#2) also gave a chance to review the change and let the automatic checks run before it was merged. This reduces the risk of untested or wrong changes going straight into the main version which could break the project for everyone using it.



\## Q4. Which commands changed only my computer, and which changed GitHub?



These commands changed only my computer: git init, git add, git commit, git switch -c, git merge, git branch -d, git restore, git remote add, git clone and git pull. Clone and pull only download from GitHub into my local folders. The commands that changed GitHub were git push -u origin main (my first push) and git push from the teammate folder, which uploaded "Add teammate file". In the browser, creating the repository, committing PROFILE.md, and opening and merging pull request #2 also changed GitHub.



\## Concept table



| Term | My definition |

|---|---|

| Repository | The project folder together with its full history, so Git remembers every saved version of every file. |

| Working tree (working directory) | The actual files I see and edit on my computer right now. |

| Staging area (index) | A waiting area where I put the changes I've picked for my next commit. |

| Commit | A saved snapshot of my project at one moment, with a message, my author name and the date. |

| Branch | A separate line of work that lets me try something new without touching the main version. |

| Merge | Joining the work from one branch into another so the changes end up together. |

| Remote | A copy of the repository kept on another server, like origin on GitHub. |

| Push / Pull / Clone | Push sends my commits up to GitHub, pull brings other people's new commits down to me, and clone makes the first full copy of a remote repository on my computer. |

