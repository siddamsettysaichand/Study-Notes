# Study-Notes
git notes

Git Hands-On Assignment: Build a "Study Notes" Repository
DevOps Training: Git Basics
Objective: Practice configuration, init, staging, committing, inspecting changes, and undoing changes.
Time: 45 to 60 minutes
Submission: Paste your terminal output of git log --oneline and your answers to the questions at the end.
Part 1: Setup and Configuration
1.Configure your identity:
•git config --global user.name "Your Name"

<img width="465" height="68" alt="image" src="https://github.com/user-attachments/assets/a3422b5c-6f31-4495-bb30-96b7dae9594f" />
•git config --global user.email "you@example.com"

<img width="458" height="69" alt="image" src="https://github.com/user-attachments/assets/bd47363b-210a-43f2-b086-a872621f6dcf" />
2.Verify it with git config --list.
<img width="456" height="194" alt="image" src="https://github.com/user-attachments/assets/5d3b1fee-bd0f-42a1-b4c1-89b3820a3b59" />
3.Create a folder named my-notes and move into it.
<img width="515" height="91" alt="image" src="https://github.com/user-attachments/assets/9cd17422-b4c0-4921-8ead-73cdcd667664" />
4.Initialize a repository with git init.
<img width="596" height="46" alt="image" src="https://github.com/user-attachments/assets/e2dced17-35d1-40b9-8e5a-1d63d9429592" />
5.Run git status and note what it says.
<img width="569" height="75" alt="image" src="https://github.com/user-attachments/assets/8b5d29f3-b8e9-49cc-b3fa-f843e9d0a7d8" />

Part 2: First Commits
6.Create a file README.md with a one-line description of the repo.
7.Run git status. What state is the file in?
8.Stage it with git add README.md, then run git status again.
9.Commit with the message "Add README".
10.Create two more files, devops-notes.txt and git-notes.txt, with a few lines each.
11.Stage both using a single git add . and commit with the message "Add devops and git notes".
12.Run git log and then git log --oneline. Note the difference in output.
Part 3: Understanding Diffs
13.Edit git-notes.txt and add 3 new lines. Don't stage yet.
14.Run git diff. What do you see?
15.Run git diff HEAD. Compare it with the previous output.
16.Stage the file with git add git-notes.txt.
17.Run git diff. Is anything shown now? Why or why not?
18.Run git diff --staged and git diff HEAD. What do you see?
19.Now edit git-notes.txt again (add 1 more line) without staging it.
20.Run git diff, git diff --staged and git diff HEAD. Explain what each one shows, since this is the important step.
21.Stage and commit with the message "Update git notes".
Part 4: Undoing Changes with git restore
22.Edit devops-notes.txt and write some wrong content, such as "This is a mistake".
23.Run git status, then discard the change with git restore devops-notes.txt.
24.Open the file and confirm the change is gone.
25.Edit README.md and stage it with git add README.md.
26.Unstage it using git restore --staged README.md. Run git status to confirm the file is modified but no longer staged.
27.Discard the edit as well with git restore README.md.
Part 5: Undoing Commits with git reset
28.Add a new line to README.md, then stage and commit it as "Update README".
29.Add a new line to devops-notes.txt, then stage and commit it as "Update devops notes".
30.Add one more line to devops-notes.txt, then stage and commit it as "Update devops notes again".
31.Run git log --oneline. You should see 3 new commits.
32.Soft reset: run git reset --soft HEAD~1. Check git status and git log --oneline. Where did the last change to devops-notes.txt go?
33.Commit it again as "Redo devops notes update".
34.Mixed reset: run git reset HEAD~1. Check git status. Where is the change to devops-notes.txt now?
35.Stage and commit it again.
36.Hard reset: run git reset --hard HEAD~1. Check git status, git log --oneline, and open devops-notes.txt to see whether the last line you added is still there.
Questions to Answer
1.What is the difference between the working directory, the staging area, and the repository?
2.What is the difference between git diff, git diff --staged, and git diff HEAD?
3.What is the difference between git restore <file> and git restore --staged <file>?
4.Explain the difference between git reset --soft, --mixed and --hard. Which one is dangerous, and why?
5.Why do we run git status so often?
Bonus Challenge
•Create a file called secret.txt, commit it by mistake, and then remove that commit completely using git reset --hard.
•Make 5 commits with meaningful messages and show them with git log --oneline.
Grading Suggestion
•Parts 1 and 2: 20%
•Part 3: 25%
•Parts 4 and 5: 35%
•Questions: 15%
•Bonus: 5%
