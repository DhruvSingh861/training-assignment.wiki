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