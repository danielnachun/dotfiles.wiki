## Why use git and GitHub?
Git is the most popular version control system (VCS) - a tool for tracking and managing changes to source code.  Originally developed for managing the source code of the Linux kernel, it has since become the de facto standard for source code management.  Git is a type of decentralized VCS, meaning it that each copy of the code is treated as its own repository than can be managed independently, as opposed to centralized VCS where a central server is the only full repository to which users push changes.

GitHub is the most popular web interface for git.  It provides a free public repository for your code to which you and other contributors can sync your code.  However, it provides much more than this.  Among its most important features are a system for easy management of pull requests, wikis for repositories (such as the one you are reading right now) and GitHub Actions, a continuous integration system that can automate many actions triggered by pull requests or manual user dispatches.  

## git
### Terminology and concepts
Git and VCS in general has a very specific terminology used to describe the concepts underlying its usage and features.  These are some of the key concepts that are most important to understanding git:

* Repository - a repository refers to a copy of the source that also includes the metadata git uses to track changes.  This data is stored in the `.git` folder that you will always see in the root of a repository.  This folder is hidden on GitHub and is treated as a "hidden" folder on Unix file systems, meaning you can only see it with `ls`, for example, by including the `-a` parameter.
* Branch - a branch represents a "version" of the code with a specific set of changes.  The default branch in `git` is `master`, although many projects now to choose to use the name `main` instead, due to the the association of the work master with slavery.