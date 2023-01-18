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
