**This is not an actual developer repo - it's used to combine different feature branches for testing instead**
This wiki will contain information about git for non-developers to get started.

(Written by JayFoxRox / Jannik Vogel)

**This is still very WIP. The commands listed here might not be ideal but they get the job done and should be easy to follow. Even for beginners**

# Git notes

## Getting Started

Read this if you want your own repo for testing various features.

### Creating your own repo for testing (Done once)

1. Make sure you have git and some C toolchain such as gcc or clang installed.
1. Create your own fork from the original xqemu repo [github.com/espes/xqemu] using githubs "Fork" button.
1. Now clone your newly create repo to your local machine using `git@github.com:<your-github-username>/xqemu.git`
1. Add the repo by espes as a remote repo: `git remote add espes git@github.com:espes/xqemu.git` (Optionally add more repos. For example: `git remote add JayFoxRox git@github.com:JayFoxRox/xqemu.git`)

Now you have a working repo to compile and test the original xqemu.

### Create a branch for testing (Done sometimes)

First let git download a list of what each repo has to offer using `git fetch --all`
Now you can create your test branch:

1. Find out which branches exist with `git branch -a`. You'll only be interested in those branches starting with "remotes/" (Your own branches will be called "remotes/origin/<branch-name>". The offical version of xqemu should be listed as "remotes/espes/xbox")
1. First you should switch to the state of the offical branch using 'git checkout espes/xbox'.
1. Now you create (and switch to) the actual test branch using 'git checkout -b <name-of-your-test-branch>'
1. Upload your newly created branch to github using `git push --set-upstream origin <name-of-your-test-branch>` so git knows where to upload to in the future

### Mix different branches into one (Done sometimes)

FIXME

### Updating your test branch locally (Done often)

To update your test branch you will have to `git fetch --all` again (Git needs to know about recent changes by other people).
Make sure you are in your test branch now: Use `git branch` to see the current branch (Marked with '*') and switch to your branch using `git checkout <name-of-your-test-branch>` (without "-b" this time!).
Now you can apply your changes on the new offical version using `git rebase espes/xbox`.
Should there be any errors you can use `git rebase --abort`.
(Unless you understand the code it will be hard to fix those errors. It usually means that some new changes are not compatible with your test-branch and need manual intervention. You can still try to contact me on IRC to ask for help)

### Updating the github version of your branch (Done often)

Switch to the branch you want to upload to github (Again: `git checkout <name-of-branch>`). Now use `git push --force` to replace the online version with your local version of the current branch.

### Deleting old branches you don't need anymore (Done sometimes)

To delete a local branch you can use `git branch -D <name-of-branch>`
To delete a branch from github you can use `git push origin :<name-of-branch>`

# XQEMU notes

FIXME