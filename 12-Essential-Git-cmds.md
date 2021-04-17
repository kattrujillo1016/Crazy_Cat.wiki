1) git init This is probably the first command you will use when creating a new project. ...
2) git clone
3) git status
4) git add .
5) git commit
6) git branch
7) git checkout
8) git merge
9) git pull this is done prior to any push ( help to avoid that merge conflict)
10) git push

[12 essential Git  commands for beginners](https://initialcommit.com/blog/Git-Cheat-Sheet-Beginner)

#  12 essential Git  commands for beginners                                           

1) Git Init
This is probably the first command you will use when creating a new project. It is used to initialize a new, empty, Git repository. The syntax to use this command is really simple:

 ##  **git init**


2) Git Clone
Oftentimes, you already have an existing Git repository (sometimes hosted on a site like GitHub or Bitbucket) and you want to copy it to your local machine. In this case, the git clone command is what you'll need. In simple terms, this command is used to create a copy or clone of an existing repository:

## **git clone [url-to-existing-git-repo]**

3) Git Status
Git is always watching for changes in the working directory of your project. This includes changes like creating a new file, adding a file for tracking, deleting a file, changing file permissions, modifying a file name or content, etc. You can list the changes that Git sees at a particular time by using the git status command:

## **git status**

4) Git Add
Once you make some changes to a file in your working directory and confirm they are correct with the git status command, it's time to add those changes to Git's staging area.

You can use the git add command to add a single file to the staging area at a time:

## **git add <your-file-name>**

Or, if you have more than one changed file, you can add them all with the -A option:

## **git add -A**

Alternatively, you can use a single dot instead of the -A option:

## **git add .**

5) Git Commit
Once your changes are staged, you can use the git commit command to save those changes into the Git repository. A Git commit is a set of file changes that are stored in Git as one unit.

As a part of the this process, you should provide a clear and concise commit message, so other developers can easily understand its purpose:

## **git commit -m "some useful comment about your change"**

A popular rule of thumb is to write commit messages in the imperative mood.

6) Git Branch
You can think of a Git branch as a chain commits or a line of development. The git branch command is like a swiss-army knife. It will show all Git branches in the current Git repository. The branch marked with an asterisk is your current branch:

## **git branch**

To create a new branch, simply use the above command and specify your new branch name:

## **git branch <new-branch-name>**

7) Git Checkout
The git checkout command allows you to jump (switch) between different branches:

## **git checkout <name-of-branch>**

In addition, the git checkout command can be used to create a new branch and check it out at the same time:

## **git checkout -b <name-of-branch>**

8) Git Merge
So, now you have completed your work by making several commits on your new branch. What next?
Usually, these changes should be merged back into the main code branch, (usually called master by default). We do this using the git merge command:

## **git merge <branch-to-merge-from>**

Note that the git merge command merges commits from the specified branch into the currently active branch. So before running the command, you need to check-out the branch that you want to merge into.

9) Git Push
So far, all of the commands we've run have only affected the local environment. Now it's time to share your newly committed changes with other developers by pushing them to the remote repository (often hosted on sites like GitHub and Bitbucket):

## git push <remote> <name-of-branch>  

Once you push your changes, other team members can see them, review them, and pull them into their own local copies of the Git repository.

10) Git Pull
The git pull command is just the opposite of git push. You can use it to download changes made by other developers into your local repository:

## **git pull <remote> <name-of-branch>**

The above command will download new commits in the specified branch of the remote repository and try to merge them into your local copy of that branch.

11) Git Log
If you want to view the history of all commits on a Git branch, git log is the solution. The git log command displays an ordered list of all the commits, along with their authors, dates, and commit messages, from newest to oldest:

## **git log**

To list commits from oldest to newest, use the --reverse option:

## **git log --reverse**

12) Git Stash
Sometimes, you make some changes to files in your working directory, but then realize you need to work on something else. However, you don't want to lose the work you did so far. In the situation, the git stash command can be used to save all uncommitted changes in the working directory so we can retrieve them later:

## **git stash**

After using git stash, your working copy will be cleaned (all your changes will disappear). But don't worry they aren't lost, git stash simply places those changes in temporary storage which you can retrieve using the git stash pop command:

## **git stash pop**

Here the pop subcommand will reapply the last saved state in the stash so you can continue working where you left off.

Conclusion
In this article, I discussed 12 essential Git commands for beginners, which you can use as a reference - your Git cheat sheet.
 Rajeev Bera  Jul 17, 2020