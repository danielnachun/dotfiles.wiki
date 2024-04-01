## Why use git and GitHub?
Git is the most popular version control system (VCS) - a tool for tracking and managing changes to source code.  Originally developed for managing the source code of the Linux kernel, it has since become the de facto standard for source code management.  Git is a type of decentralized VCS, meaning it that each copy of the code is treated as its own repository than can be managed independently, as opposed to centralized VCS where a central server is the only full repository to which users push changes.

GitHub is the most popular web interface for git.  It provides a free public repository for your code to which you and other contributors can sync your code.  However, it provides much more than this.  Among its most important features are a system for easy management of pull requests, wikis for repositories (such as the one you are reading right now) and GitHub Actions, a continuous integration system that can automate many actions triggered by pull requests or manual user dispatches.  

## git
### Terminology and concepts
Git and VCS in general has a very specific terminology used to describe the concepts underlying its usage and features.  These are some of the key concepts that are most important to understanding git:

* Repository - a repository refers to a copy of the source that also includes the metadata git uses to track changes.  This data is stored in the `.git` folder that you will always see in the root of a repository.  
* Branch - a branch represents a "version" of the code with a specific set of commits that diverges from a parent branch (usually the default branch).  The default branch in `git` is `master`, although many projects now to choose to use the name `main` instead, due to the the association of the word master with slavery.
* Commit - a commit represents a set of changes to the code that has been recorded by `git`.  One commit can record changes for multiple files, and a single file can be changed by many different commits.
* Remote - a remote is another copy of the same repository accessed over the Internet.  For most uses this will be GitHub or another Git web service (such as GitLab or BitBucket).
* Push and pull - users can push a set of commits to a remote branch from a local branch, or pull commits from a remote branch to a local branch.
* Merge - a branch is merged into another branch (usually its parent) when its commits are added to that other branch.  If some of the commits in the branches to be merged conflict, the user must resolve this before a merge will succeed.
* Rebase - a rebase changes the base commit from which a branch diverges from its parent branch.  This is often used to incorporate changes to a branch that were merged into the parent branch after diverging from it.

### Cloning a git repo
If you wish to contribute to an existing `git` repository, you will need to "clone" it to a local copy:
```
git clone REPOSITORY_URL
```
This will only clone the default branch in the remote repository. Although you can check out other branches from the remote later, you can specify a branch to checkout when cloning:
```
git clone -b BRANCH REPOSITORY_URL
```
**Special note**: If you are cloning a remote repository from GitHub and wish to make pushes to the remote, you should clone it with an SSH remote instead of an HTTP remote.  The HTTP remote for this repository would be cloned as:
```
git clone https://github.com/danielnachun/dotfiles
```
The SSH remote would be cloned as:
```
git clone git@github.com:danielnachun/dotfiles
```
### Initializing a new repository
To initialize a new repository, you will need to tell `git` where to create the repository:
```
git init DIRECTORY
```
If you are already in the directory you want to initialize as your repository root, you can use the `.` placeholder for the current directory:
```
git init .
```