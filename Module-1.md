# Git
## SCM practices
* Comit often:- Frequent commits give many opportunities to revert or undo work. A group of commits can be combined into a single commit using a rebase to clarify the development log.
* Ensure you're working from latest version:- Make sure to git pull or fetch the latest code before making updates. This will help avoid conflicts at merge time.
* Make detailed Notes:- It is important to leave descriptive explanatory commit log messages.
* Review Changes before commiting:- The staging area can be used to collect a group of edits before writing them to a commit.
* use branches.
## Set your user name (user. name) and email address (user.email) using terminal
```
$ git config --global user.name "Dhruv Singh"
$ git config --global user.email "singhdhruv861@gmail.com"
```
here, --global means Git will always use that information for anything you do on that system. Remove --global If you want to override this with a different name or email address for specific projects.
## Getting a Git Repository
two ways:-
1. take a local directory that is currently not under version control, and turn it into a Git repository.
2. You can clone an existing Git repository from elsewhere.
### Initializing a Repository in an Existing Directory
* go to that directory in command promt and then write ```git init```.This creates a new subdirectory named .git that contains all of your necessary repository files
* to start version-controlling existing files (as opposed to an empty directory), you should probably begin tracking those files and do an initial commit.
```
$ git add *.c
$ git add LICENSE
$ git commit -m 'Initial project version'
```
### Cloning an Existing Repository
If you want to get a copy of an existing Git repository use ```git clone``` followed by git url of that repository.
```
git clone https://github.com/libgit2/libgit2
```
if you ant to create differnt name than libgit2 then use,
```
git clone https://github.com/libgit2/libgit2 myname
```
## Recording Changes to the Repository
two states of a file in a directory:-
1. **tracked**:- files that were in the last snapshot, as well as any newly staged files; they can be unmodified, modified, or staged. In short, tracked files are files that Git knows about.
2. **untracked**:- any files in your working directory that were not in your last snapshot and are not in your staging area.  

**Note:-When you first clone a repository, all of your files will be tracked and unmodified because Git just checked them out and you haven’t edited anything.**  

![lifecycle](https://user-images.githubusercontent.com/79684954/213125219-4246da60-f219-4fca-8bd3-fdd9558182ca.png)  

### Checking the Status of Your Files
```$ git status``` is used to check the status of files.
```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean
```
* if you add a new file in directory then state shon that file untracked.
* if you modified already tracked file then it will show "Changes not staged for commit". Which means that a file that is tracked has been modified in the working directory but not yet staged. 
* to stage it, you run the ```git add```` command.
* suppose we performed some other changes and not staged it (ie ```git add``` is not applied), then ```git status``` ill sho both staged and unstaged. It is because Git stages a file exactly as it is when you run the git add command. If you commit now, the version of CONTRIBUTING.md as it was when you last ran the git add command is how it will go into the commit, not the version of the file as it looks in your working directory when you run git commit. If you modify a file after you run git add, you have to run git add again to stage the latest version of the file  
```
$ git add CONTRIBUTING.md
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    new file:   README
    modified:   CONTRIBUTING.md
```
* To show status in short we use it ```status -s``` or ```git status --short```
```
$ git status -s
 M README
MM Rakefile
A  lib/git.rb
M  lib/simplegit.rb
?? LICENSE.txt
```
* M-> modified files
* MM-> The Rakefile was modified, staged and then modified again, so there are changes to it that are both staged and unstaged.
* A-> new files that have been added to the staging area
* ??-> not tracked

## Ignoring Files:-
Often, you’ll have a class of files that you don’t want Git to automatically add or even show you as being untracked. These are generally automatically generated files such as log files or files produced by your build system. In such cases, you can create a file listing patterns to match them named ```.gitignore```.
```
$ cat .gitignore
*.[oa]
*~
```
it will ignore any file that end with .a or .o

***The rules for the patterns you can put in the .gitignore file are as follows:***
* Blank lines or lines starting with # are ignored.
* Standard glob patterns work, and will be applied recursively throughout the entire working tree.
* You can start patterns with a forward slash (/) to avoid recursivity.
* You can end patterns with a forward slash (/) to specify a directory.
* You can negate a pattern by starting it with an exclamation point (!).

```
# ignore all .a files
*.a

# but do track lib.a, even though you're ignoring .a files above
!lib.a

# only ignore the TODO file in the current directory, not subdir/TODO
/TODO

# ignore all files in any directory named build
build/

# ignore doc/notes.txt, but not doc/server/arch.txt
doc/*.txt

# ignore all .pdf files in the doc/ directory and any of its subdirectories
doc/**/*.pdf
```
## git diff (view staged and unstaged changes)
* To view Your Staged and Unstaged Changes, more prefered command as ```git diff```. It shows you the exact lines added and removed — the patch, as it were. it answers to questions.
* What have you changed but not yet staged?
* And what have you staged that you are about to commit?  

* To see what you’ve changed but not yet staged, type git diff with no other arguments:
```
$ git diff
diff --git a/CONTRIBUTING.md b/CONTRIBUTING.md
index 8ebb991..643e24f 100644
--- a/CONTRIBUTING.md
+++ b/CONTRIBUTING.md
@@ -65,7 +65,8 @@ branch directly, things can get messy.
 Please include a nice description of your changes when you submit your PR;
 if we have to read the whole diff to figure out why you're contributing
 in the first place, you're less likely to get feedback and have your change
-merged in.
+merged in. Also, split your changes into comprehensive chunks if your patch is
+longer than a dozen lines.

 If you are starting to work on a particular area, feel free to submit a PR
 that highlights your work in progress (and note in the PR title that it's
```
* If you want to see what you’ve staged that will go into your next commit, you can use git diff --staged. This command compares your staged changes to your last commit:
```
$ git diff --staged
diff --git a/README b/README
new file mode 100644
index 0000000..03902a1
--- /dev/null
+++ b/README
@@ -0,0 +1 @@
+My Project
```
## Committing Your Changes
Now that your staging area is set up the way you want it, you can commit your changes using.
```
$ git commit
```
```
$ git commit -m "your message"
```
## Skipping the Staging Area
Adding the -a option to the git commit command makes Git automatically stage every file that is already tracked before doing the commit, letting you skip the git add part.
```
$ git commit -a -m 'Add new benchmarks'
[master 83e38c7] Add new benchmarks
 1 file changed, 5 insertions(+), 0 deletions(-)
```
## Removing Files
To remove a file from Git, you have to remove it from your tracked files (more accurately, remove it from your staging area) and then commit. The git rm command does that, and also removes the file from your working directory so you don’t see it as an untracked file the next time around.

* directly deletion using ```rm```
```
$ rm PROJECTS.md
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        deleted:    PROJECTS.md

no changes added to commit (use "git add" and/or "git commit -a")
```
* using ```git rm```, it will stages the file’s removal. The next time you commit, the file will be gone and no longer tracked.
```
$ git rm PROJECTS.md
rm 'PROJECTS.md'
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    deleted:    PROJECTS.md
```
* If you modified the file or had already added it to the staging area, you must force the removal with the **-f option.** This is a safety feature to prevent accidental removal of data that hasn’t yet been recorded in a snapshot and that can’t be recovered from Git.
* ```$ git rm --cached README``` -> used to keep the file in your working tree but remove it from your staging area. In other words, you may want to keep the file on your hard drive but not have Git track it anymore.
## Moving Files
* Git doesn’t explicitly track file movement.
* if you want to rename a file in Git, you can run something like:
```
$ git mv file_from file_to
```
However, this is equivalent to running something like this:
```
$ mv README.md README
$ git rm README.md
$ git add README
```
The only real difference is that git mv is one command instead of three.

## Viewing the Commit History (```git log```)
* By default, with no arguments, git log lists the commits made in that repository in reverse chronological order.
* ```--patch```:- which shows the difference (the patch output) introduced in each commit.
```
$ git log -p -2
here 2 denote output limit
```
* The most interesting option value is format, which allows you to specify your own log output format. This is especially useful when you’re generating output for machine parsing — because you specify the format explicitly, you know it won’t change with updates to Git:
```
$ git log --pretty=format:"%h - %an, %ar : %s"
ca82a6d - Scott Chacon, 6 years ago : Change version number
085bb3b - Scott Chacon, 6 years ago : Remove unnecessary test
a11bef0 - Scott Chacon, 6 years ago : Initial commit
```
### Common options to git log:-
<html>
<body>
<!--StartFragment-->

Option | Description
-- | --
-p | Show the patch introduced with each commit.
--stat | Show statistics for files modified in each commit.
--shortstat | Display only the changed/insertions/deletions line from the --stat command.
--name-only | Show the list of files modified after the commit information.
--name-status | Show the list of files affected with added/modified/deleted information as well.
--abbrev-commit | Show only the first few characters of the SHA-1 checksum instead of all 40.
--relative-date | Display the date in a relative format (for example, “2 weeks ago”) instead of using the full date format.
--graph | Display an ASCII graph of the branch and merge history beside the log output.
--pretty | Show commits in an alternate format. Option values include oneline, short, full, fuller, and format (where you specify your own format).
--oneline | Shorthand for --pretty=oneline --abbrev-commit used together.

<!--EndFragment-->
</body>
</html>  


### Limiting Log Output:-
 the time-limiting options are ```--since``` and ```--until```.
```
$ git log --since=2.weeks
```
* some limiting options
<html>
<body>
<!--StartFragment-->

Option | Description
-- | --
-<n> | Show only the last n commits
--since, --after | Limit the commits to those made after the specified date.
--until, --before | Limit the commits to those made before the specified date.
--author | Only show commits in which the author entry matches the specified string.
--committer | Only show commits in which the committer entry matches the specified string.
--grep | Only show commits with a commit message containing the string
-S | Only show commits adding or removing code matching the string

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Undoing Things :-
* One of the common undos takes place when you commit too early and possibly forget to add some files, or you mess up your commit message. If you want to redo that commit, make the additional changes you forgot, stage them, and commit again using the --amend option:
```
$ git commit --amend
```
eg:- below, You end up with a single commit — the second commit replaces the results of the first.
```
$ git commit -m 'Initial commit'
$ git add forgotten_file
$ git commit --amend
```
### Unstaging a Staged File
it is useful hen you’ve changed two files and want to commit them as two separate changes, but you accidentally type git ```add *``` and stage them both. Now you want to unstage one of the two.  
**NOTE:-Git version 2.23.0 introduced a new command: git restore. It’s basically an alternative to git reset**
```
$ git restore --staged filename
```
or
```
$ git reset HEAD CONTRIBUTING.md
```
### Unmodifying a Modified File (```$ git checkout```)
What if you realize that you don’t want to keep your changes to the CONTRIBUTING.md file? How can you easily unmodify it — revert it back to what it looked like when you last committed (or initially cloned, or however you got it into your working directory)? Luckily, git status tells you how to do that, too. In the last example output, the unstaged area looks like this:
```
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

    modified:   CONTRIBUTING.md
```
```
$ git checkout -- CONTRIBUTING.md
$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    renamed:    README.md -> README
```
or
```
$ git restore CONTRIBUTING.md
```  

**Note:- It’s important to understand that git restore <file> is a dangerous command. Any local changes you made to that file are gone — Git just replaced that file with the last staged or committed version. Don’t ever use this command unless you absolutely know that you don’t want those unsaved local changes.**
## Branching
The way Git branches is incredibly lightweight, making branching operations nearly instantaneous, and switching back and forth between branches generally just as fast.
* One beanch that is active all time is head branch.
* 99 % time, we work with local branched in our repository.
* Git doesn’t store data as a series of changesets or differences, but instead as a series of snapshots.
* When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes.
* A branch represents an independent line of development. Branches serve as an abstraction for the edit/stage/commit process. You can think of them as a way to request a brand new working directory, staging area, and project history. New commits are recorded in the history for the current branch, which results in a fork in the history of the project.
* The local branch exists on the local machine and can be seen only by the local user.
* The remote branch is a branch on a remote location (in most cases origin). 

* ```git branch``` :-List all branchs in your repository. This is synonymous with ```git branch --list```.
* ```git branch <branch>``` :- Create a new branch called ＜branch＞. This does not check out the new branch.
* ```git branch -d <branch>``` :- Delete the specified branch. This is a “safe” operation in that Git prevents you from deleting the branch if it has unmerged changes.
* ```git checkout <branch-name>``` :- switch to branch <branch-name>. (it has other lots of uses, it is not specific to switching).
* ```git switch <branch-name>``` :- specifically used for switching branched unambiguously.
* Renaming :-  ```git branch -m old-name new-name```.
* Tracking :- Connecting branches with each other.
```
$ git branch --track <new-branch> origin/<base-branch>
```
or
```
$ git checkout --track origin/<base-branch>
```
* ```git branch -D <branch>``` :- Force delete the specified branch, even if it has unmerged changes. This is the command to use if you want to permanently throw away all of the commits associated with a particular line of development.
* ```git branch -m <branch>``` :- Rename the current branch to ＜branch＞.
* ```git branch -a``` :- List all remote branches. 
* ```git log --graph``` :- shows the graph of commits and branches can also be visualised.
![git_graph](https://user-images.githubusercontent.com/79684954/214027383-81de6987-bb70-4ff4-b52d-9c3622d16c28.JPG)  

### Creating remote branches
The git branch command also works on remote branches. In order to operate on remote branches, a remote repo must first be configured and added to the local repo config.
```
$ git remote add new-remote-repo 
# Add remote repo to local repo config
$ git push <new-remote-repo>
# pushes the crazy-experiment branch to new-remote-repo
```
This command will push a copy of the local branch crazy-experiment to the remote repo ＜remote＞.

* Deleting Branches :- Once you’ve finished working on a branch and have merged it into the main code base, you’re free to delete the branch without losing any history:
```
git branch -d crazy-experiment
```
However, if the branch hasn’t been merged, the above command will output an error message:
```
error: The branch 'crazy-experiment' is not fully merged. If you are sure you want to delete it, run 'git branch -D crazy-experiment'.
```
This protects you from losing access to that entire line of development. If you really want to delete the branch (e.g., it’s a failed experiment), you can use the capital -D flag:
```
git branch -D crazy-experiment
```
This deletes the branch regardless of its status and without warnings, so use it judiciously.

The previous commands will delete a local copy of a branch. The branch may still exist in remote repos. To delete a remote branch execute the following.
```
git push origin --delete crazy-experiment
```
Or
```
git push origin :crazy-experiment
```
**Note :- while pushing branch we can use -u option with push like ```git push -u <remote> <branch name>```.  **
**The -u flag creates a tracking reference for every branch that you successfully push onto the remote repository. The local branch you push is automatically linked with the remote branch. This allows you to use commands such as git pull.  **
**Since the -u flag is used, your local branch is automatically linked to the master branch. Therefore, whenever you need to pull changes from the master branch, you can use the command git pull without any arguments. **

## Merging Branches
bringing ne commits from another branch to your current head branch.
* Check out the branch that should receive the changes.
```
git switch main
```
* execute the merge command with the name of the branch that contains the desired changes.
```
git merge feature/uploader
```

## Cherry Picking:-
* Cherry picking is the act of picking a commit from a branch and applying it to another.
* git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working HEAD.
* git cherry-pick can be useful for undoing changes.  

To demonstrate how to use git cherry-pick let us assume we have a repository with the following branch state:
```
    a - b - c - d   Main
         \
           e - f - g Feature
```
git cherry-pick usage is straight forward and can be executed like:

git cherry-pick commitSha
In this example commitSha is a commit reference. You can find a commit reference by using git log. In this example we have constructed lets say we wanted to use commit `f` in main. First we ensure that we are working on the main branch.

git checkout main
Then we execute the cherry-pick with the following command:

git cherry-pick f
Once executed our Git history will look like:
```
    a - b - c - d - f   Main
         \
           e - f - g Feature
```
The f commit has been successfully picked into the main branch.
# Merge conflicts
* Sometimes multiple developers may try to edit the same content. If Developer A tries to edit code that Developer B is editing a conflict may occur. To alleviate the occurrence of conflicts developers will work in separate isolated branches. The git merge command's primary responsibility is to combine separate branches and resolve any conflicting edits.
* Conflicts generally arise when two people have changed the same lines in a file, or if one developer deleted a file while another developer was modifying it. In these cases, Git cannot automatically determine what is correct. Conflicts only affect the developer conducting the merge, the rest of the team is unaware of the conflict. Git will mark the file as being conflicted and halt the merging process. It is then the developers' responsibility to resolve the conflict.
## Types of merge conflicts
1. Git fails to start the merge :- A merge will fail to start when Git sees there are changes in either the working directory or staging area of the current project. Git fails to start the merge because these pending changes could be written over by the commits that are being merged in. When this happens, it is not because of conflicts with other developer's, but conflicts with pending local changes. The local state will need to be stabilized using git stash, git checkout, git commit or git reset. A merge failure on start will output the following error message:
```
error: Entry '<fileName>' not uptodate. Cannot merge. (Changes in working directory)
```
2. Git fails during the merge
A failure DURING a merge indicates a conflict between the current local branch and the branch being merged. This indicates a conflict with another developers code. Git will do its best to merge the files but will leave things for you to resolve manually in the conflicted files. A mid-merge failure will output the following error message:
```
error: Entry '<fileName>' would be overwritten by merge. Cannot merge. (Changes in staging area)
```  

## How to identify merge conflicts
As we have experienced from the proceeding example, Git will produce some descriptive output letting us know that a CONFLICT has occcured. We can gain further insight by running the git status command
```
$ git status
On branch main
You have unmerged paths.
(fix conflicts and run "git commit")
(use "git merge --abort" to abort the merge)

Unmerged paths:
(use "git add <file>..." to mark resolution)

both modified:   merge.txt
``` 

The output from git status indicates that there are unmerged paths due to a conflict. The merge.text file now appears in a modified state. Let's examine the file and see whats modified.
```
$ cat merge.txt
<<<<<<< HEAD
this is some content to mess with
content to append
=======
totally different content to merge later
>>>>>>> new_branch_to_merge_later
```
Here we have used the cat command to put out the contents of the merge.txt file. We can see some strange new additions

<<<<<<< HEAD
=======
>>>>>>> new_branch_to_merge_later
Think of these new lines as "conflict dividers". The ======= line is the "center" of the conflict. All the content between the center and the <<<<<<< HEAD line is content that exists in the current branch main which the HEAD ref is pointing to. Alternatively all content between the center and >>>>>>> new_branch_to_merge_later is content that is present in our merging branch.  

## How to resolve merge conflicts using the command line
The most direct way to resolve a merge conflict is to edit the conflicted file. Open the merge.txt file in your favorite editor. For our example lets simply remove all the conflict dividers. The modified merge.txt content should then look like:

this is some content to mess with
content to append
totally different content to merge later
Once the file has been edited use git add merge.txt to stage the new merged content. To finalize the merge create a new commit by executing:
```
git commit -m "merged and resolved the conflict in merge.txt"
```
Git will see that the conflict has been resolved and creates a new merge commit to finalize the merge.

### Git commands that can help resolve merge conflicts

* git status :- The status command is in frequent use when a working with Git and during a merge it will help identify conflicted files.

* git log --merge :- Passing the --merge argument to the git log command will produce a log with a list of commits that conflict between the merging branches.

* git diff :- diff helps find differences between states of a repository/files. This is useful in predicting and preventing merge conflicts.

### Tools for when git fails to start a merge
* git checkout :- checkout can be used for undoing changes to files, or for changing branches
* git reset --mixed :- reset can be used to undo changes to the working directory and staging area.

### Tools for when git conflicts arise during a merge
* git merge --abort :-Executing git merge with the --abort option will exit from the merge process and return the branch to the state before the merge began.
* git reset :- Git reset can be used during a merge conflict to reset conflicted files to a know good state.  

# Remote
* The git remote command lets you create, view, and delete connections to other repositories. Remote connections are more like bookmarks rather than direct links into other repositories.
* The git remote command is one piece of the broader system which is responsible for syncing changes. Records registered through the git remote command are used in conjunction with the git fetch, git push, and git pull commands.
![01](https://user-images.githubusercontent.com/79684954/213685342-bea9e82c-5508-4d4e-8adb-885f12b5b608.svg)
* The git remote command is essentially an interface for managing a list of remote entries that are stored in the repository's ./.git/config file.
* git remote :- List the remote connections you have to other repositories.
* git remote -v :- Same as the above command, but include the URL of each connection.
* ADD <NAME> <URL> :- Adds a record to ./.git/config for remote named ＜name＞ at the repository url ＜url＞.
Accepts a -f option, that will git fetch immediately after the remote record is created.  
Accepts a --tags option, that will git fetch immediately and import every tag from the remote repository.  
* RENAME <OLD> <NEW> :- Updates ./.git/config to rename the record ＜OLD＞ to ＜NEW＞. All remote-tracking branches and configuration settings for the remote are updated.


# Pull
The git pull command first runs git fetch which downloads content from the specified remote repository. Then a git merge is executed to merge the remote content refs and heads into a new local merge commit. To better demonstrate the pull and merging process let us consider the following example. Assume we have a repository with a main branch and a remote origin.
* git pull <remote> :- Fetch the specified remote’s copy of the current branch and immediately merge it into the local copy. This is the same as
```
git fetch ＜remote>
```
followed by 
```
git merge origin/＜current-branch＞.
```
```
git pull --no-commit <remote>
```
Similar to the default invocation, fetches the remote content but does not create a new merge commit.
```
git pull --rebase <remote>
```
Same as the previous pull Instead of using git merge to integrate the remote branch with the local one, use git rebase.
```
git pull --verbose
```
Gives verbose output during a pull which displays the content being downloaded and the merge details.  

# Push
The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. It's the counterpart to git fetch, but whereas fetching imports commits to local branches, pushing exports commits to remote branches. Remote branches are configured using the git remote command. Pushing has the potential to overwrite changes, caution should be taken when pushing.
## Default git push
The following example describes one of the standard methods for publishing local contributions to the central repository. First, it makes sure your local main is up-to-date by fetching the central repository’s copy and rebasing your changes on top of them. The interactive rebase is also a good opportunity to clean up your commits before sharing them. Then, the git push command sends all of the commits on your local main to the central repository.
```
git checkout main
git fetch origin main
git rebase -i origin/main
# Squash commits, fix up commit messages etc.
git push origin main
```
Since we already made sure the local main was up-to-date, this should result in a fast-forward merge, and git push should not complain about any of the non-fast-forward issues discussed above.

## Amended force push
The git commit command accepts a --amend option which will update the previous commit. A commit is often amended to update the commit message or add new changes. Once a commit is amended a git push will fail because Git will see the amended commit and the remote commit as diverged content. The --force option must be used to push an amended commit.
```
# make changes to a repo and git add
git commit --amend
# update the existing commit message
git push --force origin main
````
The above example assumes it is being executed on an existing repository with a commit history. git commit --amend is used to update the previous commit. The amended commit is then force pushed using the --force option.  

## Deleting a remote branch or tag
Sometimes branches need to be cleaned up for book keeping or organizational purposes. The fully delete a branch, it must be deleted locally and also remotely.
```
git branch -D branch_name
git push origin :branch_name
The above will delete the remote branch named branch_name passing a branch name prefixed with a colon to git push will delete the remote branch.
```

# GitHub & GitLab
<html>
<body>
<!--StartFragment--><figure class="table" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: block; text-align: justify; color: rgb(39, 50, 57); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Parameters | GitLab | GitHub
-- | -- | --
Developed by | GitLab was developed by Dmitriy Zaporozhets and Valery Sizov. | GitHub was developed by Chris Wanstrath, Tom Preston-Werner, P. J. Hyett, and Scott Chacon.
Open-sourced | GitLab is open-source for community edition. | GitHub is not open source.
Public Repository | It allows users to make public repository. | It allows users to have unlimited free repository.
Private Repository | GitLab also provides free private repository. | GitHub allows users to have free private repository but with a maximum of three collaborators.
Navigation | GitLab provides the feature of navigation into the repository. | GitHub allows users to navigate usability.
Project Analysis | GitLab provides user to see project development charts. | GitHub doesn’t have this feature yet but they can check the commit history.
Advantages | GitLab is freely available and open is source for community editionIt is a cloud-native application and is highly secure. | It helps us create an organized document for the project.It is used for sharing the work in front of the public.
Disadvantages | GitLab is available with many bugs and it makes the user experience sloppy.It is difficult to manage code reviews for first-timers. | There is a limited private repository.It supports only Git version control.
Company | It is owned by GitLab Inc. | It is owned by Microsoft Corporation.
Security | More secure than Github. | It is less secure as security Dashboard, License Compliance is missing in GitHub.
Attachments | Gitlab supports adding other types of attachments. | GitHub does not allow adding other types of attachments.

</figure><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

# Merge Request
**GitHub uses the Git pull request, and GitLab uses the Git merge request.** (BOTH ARE SAME)
You can create a merge request from the list of merge requests.  
1. On the top bar, select Main menu > Projects and find your project.
2. On the left menu, select Merge requests.
3. In the top right, select New merge request.
4. Select a source and target branch and then Compare branches and continue.
5. Fill out the fields and select Create merge request.  

When you use Git commands locally
You can create a merge request by running Git commands on your local machine.
* Create a branch:
```
git checkout -b my-new-branch
```
* Create, edit, or delete files. The stage and commit them:
```
git add .
git commit -m "My commit message"
```
* Push your branch to GitLab
```
git push origin my-new-branch
```
GitLab prompts you with a direct link for creating a merge request:
```
remote: To create a merge request for my-new-branch, visit:
remote:   https://gitlab.example.com/my-group/my-project/merge_requests/new?merge_request%5Bsource_branch%5D=my-new-branch
```  

# Pull Request
Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.  

# Forking
A fork in Git is simply a copy of an existing repository in which the new owner disconnects the codebase from previous committers. A fork often occurs when a developer becomes dissatisfied or disillusioned with the direction of a project and wants to detach their work from that of the original project.  

You might fork a project to propose changes to the upstream repository. In this case, it's good practice to regularly sync your fork with the upstream repository. To do this, you'll need to use Git on the command line. You can practice setting the upstream repository using the same [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife) repository you just forked.

You might fork a project to propose changes to the upstream repository. In this case, it's good practice to regularly sync your fork with the upstream repository. To do this, you'll need to use Git on the command line. You can practice setting the upstream repository using the same [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife) repository you just forked.

On GitHub.com, navigate to the [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife) repository.
In the top-right corner of the page, click Fork.
Fork button
* Select an owner for the forked repository.
* Create a new fork page with owner dropdown emphasized
* By default, forks are named the same as their upstream repositories. You can change the name of the fork to distinguish it further.
* Create a new fork page with repository name field emphasized
Optionally, add a description of your fork.
Create a new fork page with description field emphasized
* Choose whether to copy only the default branch or all branches to the new fork. For many forking scenarios, such as contributing to open-source projects, you only need to copy the default branch. By default, only the default branch is copied.
* Option to copy only the default branch
* Click Create fork.