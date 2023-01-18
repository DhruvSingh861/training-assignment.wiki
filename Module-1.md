# Git
## SCM practices
* Comit often:- Frequent commits give many opportunities to revert or undo work. A group of commits can be combined into a single commit using a rebase to clarify the development log.
* Ensure you're working from latest version:- Make sure to git pull or fetch the latest code before making updates. This will help avoid conflicts at merge time.
* Make detailed Notes:- It is important to leave descriptive explanatory commit log messages.
* Review Changes before commiting:- The staging area can be used to collect a group of edits before writing them to a commit.
* use branches.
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

