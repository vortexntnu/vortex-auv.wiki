# Workflow #

Pick a task from issues. Assign this task to yourself


* When starting to implement a new feature create a new branch:
(**If you chose to just use an old branch, be sure that it is up-to-date with master**)

`git checkout master` change branch to master

`git branch <branch-name>` creating a new branch locally

* Implement your additions/changes
* Merge request from branch to master
* Get someone to review your implementation.
* If merge request is approved, then someone can merge it


## Normal commands ##
* `git fetch` fetch changes from all remote branches
* `git pull <branch-name>` Update the branch you are in with changes from gitlab branch
* `git status` checking if your branch is up-to-date
* `git add <file_name>` adding/staging file to your commit
* `git commit -m "commit message"` commit locally
* `git push origin <branch-name>` update remote with your commit
* `git push -u origin <branch-name>` **Use this if the branch you want to push to is not already on remote**



## Merge ##
In some cases it is important to get the changes someone else has done in another branch merged into your branch.

* `git fetch` fetching changes to branches on gitlab
* `git checkout <your branch>` swap to your branch
* `git merge <other branch>` merge other branch into your branch.

When doing this you will may get a merge conflict. A fast google search will help you resolve the conflict or ask.
Basic to-do:
* Open the file/files where the merge conflict is located
* Chose the changes you want to keep in the and delete the lines that is not wanted.
* Git add changes
* Git commit the resolved merge conflict
* Push commit
