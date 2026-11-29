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
<img width="571" height="76" alt="image" src="https://github.com/user-attachments/assets/48cfbda8-b44b-4ed3-a2bd-baad2fcc2c71" />
7.Run git status. What state is the file in?
<img width="559" height="119" alt="image" src="https://github.com/user-attachments/assets/5636df55-834b-4a32-a164-317a6cc938c5" />
8.Stage it with git add README.md, then run git status again.
<img width="570" height="147" alt="image" src="https://github.com/user-attachments/assets/5927943c-77e5-4906-a125-ccba9be12c51" />
9.Commit with the message "Add README".
<img width="561" height="67" alt="image" src="https://github.com/user-attachments/assets/e1a8109b-edff-40b8-89fe-85f7eae8d1a6" />
10.Create two more files, devops-notes.txt and git-notes.txt, with a few lines each.
<img width="572" height="144" alt="image" src="https://github.com/user-attachments/assets/dc2a0a33-098e-4483-aa63-7f19f100b367" />
11.Stage both using a single git add . and commit with the message "Add devops and git notes".
<img width="612" height="122" alt="image" src="https://github.com/user-attachments/assets/868f8c0a-11ae-4a40-85cf-29fa28dcfadd" />
12.Run git log and then git log --oneline. Note the difference in output.
<img width="573" height="189" alt="image" src="https://github.com/user-attachments/assets/fca83305-1368-480a-b387-270cbbb1d320" />
Part 3: Understanding Diffs
13.Edit git-notes.txt and add 3 new lines. Don't stage yet.
<img width="563" height="155" alt="image" src="https://github.com/user-attachments/assets/e799c848-a5e4-4c77-9270-1aacc71574f6" />
14.Run git diff. What do you see?
<img width="585" height="143" alt="image" src="https://github.com/user-attachments/assets/9f4ebdc2-74a9-4adc-92d5-b0a6d40114e0" />
15.Run git diff HEAD. Compare it with the previous output.
<img width="592" height="369" alt="image" src="https://github.com/user-attachments/assets/f73b6ec0-ee9e-4896-a37c-578a02e36fe3" />
16.Stage the file with git add git-notes.txt.
<img width="587" height="122" alt="image" src="https://github.com/user-attachments/assets/8ee75016-2402-4e62-a2e9-bb72f4124ff8" />
17.Run git diff. Is anything shown now? Why or why not?
<img width="582" height="273" alt="image" src="https://github.com/user-attachments/assets/fc065dcb-2f5c-4522-bf64-d9d0a83b7320" />
18.Run git diff --staged and git diff HEAD. What do you see?
<img width="589" height="295" alt="image" src="https://github.com/user-attachments/assets/ff36e5c9-4948-4cce-bfea-a449f6cd4e24" />
19.Now edit git-notes.txt again (add 1 more line) without staging it.
<img width="569" height="154" alt="image" src="https://github.com/user-attachments/assets/de0f6b5d-c26b-469f-b45a-dbff61b85f11" />
20.Run git diff, git diff --staged and git diff HEAD. Explain what each one shows, since this is the important step.
<img width="634" height="470" alt="image" src="https://github.com/user-attachments/assets/4bbb3581-adf1-456a-a54d-469568b0bc3b" />
21.Stage and commit with the message "Update git notes".
<img width="623" height="141" alt="image" src="https://github.com/user-attachments/assets/794d2f79-4bb9-43d0-9408-0f70100a0585" />
Part 4: Undoing Changes with git restore
22.Edit devops-notes.txt and write some wrong content, such as "This is a mistake".
<img width="567" height="101" alt="image" src="https://github.com/user-attachments/assets/5c58adcb-4f17-4f51-a83d-e5253fb2ca67" />
23.Run git status, then discard the change with git restore devops-notes.txt.
<img width="578" height="172" alt="image" src="https://github.com/user-attachments/assets/2e39285e-3f23-463f-8d4c-f990b751572b" />
24.Open the file and confirm the change is gone.
<img width="578" height="172" alt="image" src="https://github.com/user-attachments/assets/7231f067-f59e-4bfd-b345-36b698c55ba1" />
25.Edit README.md and stage it with git add README.md.
<img width="564" height="183" alt="image" src="https://github.com/user-attachments/assets/580e81ab-2943-4e35-aa61-eb87a23c7bcb" />
26.Unstage it using git restore --staged README.md. Run git status to confirm the file is modified but no longer staged.
<img width="568" height="172" alt="image" src="https://github.com/user-attachments/assets/7a63ded7-3742-4abf-b655-490c7a05bcdc" />
27.Discard the edit as well with git restore README.md.
<img width="566" height="89" alt="image" src="https://github.com/user-attachments/assets/79061aea-535a-4862-b9da-a1b0e3740f7a" />
Part 5: Undoing Commits with git reset
28.Add a new line to README.md, then stage and commit it as "Update README".
<img width="566" height="264" alt="image" src="https://github.com/user-attachments/assets/dd524309-9938-49b3-bc4a-376141df89d9" />
29.Add a new line to devops-notes.txt, then stage and commit it as "Update devops notes".
<img width="567" height="329" alt="image" src="https://github.com/user-attachments/assets/6540dbe1-a5c8-449a-9191-287473d0065f" />
30.Add one more line to devops-notes.txt, then stage and commit it as "Update devops notes again".
<img width="568" height="301" alt="image" src="https://github.com/user-attachments/assets/5edc9d64-ef5d-47ca-bc2a-0057ade96049" />
31.Run git log --oneline. You should see 3 new commits.
<img width="559" height="90" alt="image" src="https://github.com/user-attachments/assets/e7fb2009-97e9-4632-a39e-763380d0e2bb" />
32.Soft reset: run git reset --soft HEAD~1. Check git status and git log --oneline. Where did the last change to devops-notes.txt go?
<img width="591" height="215" alt="image" src="https://github.com/user-attachments/assets/646efe5f-2177-4c8a-9080-e502c6875c5f" /> "Your last change to devops-notes.txt is not lost. It is still present in the staging area (index)."
33.Commit it again as "Redo devops notes update".
<img width="569" height="59" alt="image" src="https://github.com/user-attachments/assets/fcce3519-599f-424e-a4f7-dd31c5c12b06" />
34.Mixed reset: run git reset HEAD~1. Check git status. Where is the change to devops-notes.txt now?
<img width="573" height="155" alt="image" src="https://github.com/user-attachments/assets/69855c3e-0462-4b61-9a95-77be0fde0639" /> "Your change to devops-notes.txt is now in the Working Directory (unstaged area). It has not been deleted."
35.Stage and commit it again.
<img width="571" height="141" alt="image" src="https://github.com/user-attachments/assets/4e98603d-a49a-4789-881e-d76e94ed16d4" />
36.Hard reset: run git reset --hard HEAD~1. Check git status, git log --oneline, and open devops-notes.txt to see whether the last line you added is still there.
<img width="571" height="257" alt="image" src="https://github.com/user-attachments/assets/c5dc698d-c522-48d3-85a8-bb58fecef3ff" />
Questions to Answer
1.What is the difference between the working directory, the staging area, and the repository?
Working Directory
The working directory is where you create, edit, and delete files. 
mkdir my-notes
cd my-notes
git init
Staging Area (Index)
The staging area is where you prepare changes before committing them.
git add devops-notes.txt
Local Repository
The local repository stores your committed changes and Git history.
git commit -m "Added devops notes"

2.What is the difference between git diff, git diff --staged, and git diff HEAD?
git diff 
Compares Working Directory with Staging Area.
Displays modifications that you haven't added using git add.
Does not show staged change
git diff --staged
Compares Staging Area with the latest commit (HEAD).
Displays changes after executing git add.
Does not show unstaged changes.
git diff HEAD
Shows all tracked changes since the latest commit.
- Compares Working Directory with the latest commit.
- Includes staged changes.
- Includes unstaged changes.
- Does not display untracked files.

3.What is the difference between git restore <file> and git restore --staged <file>?
git restore <file>
Discards unstaged changes from the working directory.
- Restores the file content from the staging area by default.
- Removes modifications that you haven't staged.
- Does not affect staged changes.
  git restore --staged <file>
  Purpose: Removes changes from the staging area without deleting your actual modifications.
- Unstages the file.
- Keeps modifications in the working directory.
- By default, restores the staging version from HEAD.
4.Explain the difference between git reset --soft, --mixed and --hard. Which one is dangerous, and why?
  git reset --soft
  Moves HEAD back by one commit.
Changes remain in the staging area.
Working directory changes are preserved.
Nothing is lost from your file contents.
git reset --mixed
Moves HEAD back by one commit.
Changes are removed from the staging area.
Changes remain in the working directory as unstaged modifications.
File contents are preserved.
git reset --hard
Moves HEAD back by one commit.
Resets the staging area.
Resets the working directory.
Discards tracked-file changes that are not preserved elsewhere
  
5.Why do we run git status so often?
We run git status frequently because it tells us the current state of our Git repository and helps us understand what changes are happening before executing the next Git command.
Untracked files – New files Git is not tracking.
Modified files – Existing files that have been changed.
Staged files – Files ready to be committed.
Unstaged changes – Modified files not yet added using git add.
Branch information – Current branch and whether it is ahead or behind its upstream branch.

Bonus Challenge
•Create a file called secret.txt, commit it by mistake, and then remove that commit completely using git reset --hard.
<img width="604" height="129" alt="image" src="https://github.com/user-attachments/assets/72daaaac-be82-4198-99a1-722af9cfa6cb" />

•Make 5 commits with meaningful messages and show them with git log --oneline.
<img width="626" height="437" alt="image" src="https://github.com/user-attachments/assets/49a8d644-12c5-4344-83ca-bf65dd4fc85a" />

Grading Suggestion
•Parts 1 and 2: 20%
•Part 3: 25%
•Parts 4 and 5: 35%
•Questions: 15%
•Bonus: 5%
