## Why use the conda ecosystem?
There are many options for package managers in the modern era, each of which has its own advantages and disadvantages.  This repository is centered around the notion of the Conda ecosystem as a "universal package manager" that can manage all of your packages.  It has several features that make it suitable for this role:
* It can build packages for any language, and has well-developed infrastructure for many popular languages.
* It is platform independent, supporting Linux, macOS and Windows.
* It can build both native and platform-independent packages.
* Native packages are build as relocatable binaries, so nothing needs to be built from source.
* It can manage both command line executables and libraries used by languages like R and Python.
* All packages can be installed in an unprivileged environment without administrative access (i.e. sudo).

## Package managers
There are several package managers that can install and manage Conda packages.  Four of them are in widespread use:
* conda - the original package manager written in Python.  The original dependency solver was written in Python and is quite slow, but it will soon default to using the same solver as mamba
* mamba - developed to improve the speed of dependency resolution in conda.  It passes most functions to conda, but replaces the slow Python-based dependency solver in conda with a much faster solver written in C++, derived from libsolv.
* micromamba - a full rewrite of mamba in C++ that is deployed as a single statically linked executable.  It can serve as a near complete replacement of conda in most use cases.
* pixi - a new Conda package manager written in rust as a single, statically linked binary like micromamba.  Although it can install Conda packages, its design is more inspired by Cargo and NPM, providing global packages and lockfiles that install environments in specific directories rather than a single folder

## Key concepts
There are several concepts that are important to understanding how the Conda ecosystem works.
* Package manager - the software that installs, uninstalls and upgrades packages.  In the context of this repository, this will be one of `pixi`, `micromamba`, `mamba` or `conda`.
* Package - a piece of software that can be installed by a package manager.
* Channel - a collection of Conda packages hosted on [anaconda.org](anaconda.org).  This repository uses the [dnachun](https://anaconda.org/dnachun), [conda-forge](https://anaconda.org/conda-forge), and [bioconda](https://anaconda.org/bioconda) channels.
* Environment - a locally installed collection of packages.
* Dependency - a package that another package needs to function.
* Dependency conflict - a scenario in which two or more packages need dependencies which cannot be installed in the same environment.  The risk of dependency conflicts can be reduced by keeping environments simple, but cannot always be avoided.

## Installation
Each of the package managers described above has one or more methods available to install them.  However, the configuration in this repository is only guaranteed to function properly if you use the instructions provided in the [README](https://github.com/danielnachun/dotfiles), which make sure that the proper Conda package manager is installed and configured correctly. 

## Basic usage
### pixi
Pixi is the future of the Conda ecosystem and will eventually be the sole package manager used by this repository.  There are two ways to use pixi: global packages and lockfiles.

Global packages are packages with at least one executable in their `bin` folder that can be run from the command line.  Each global packages lives in its own environment, and `pixi` will create special wrapper scripts that you call instead of the original executable which activate the environment seamlessly.  This allows you to use these global packages as though they were not installed in an environment at all, avoiding the need for a base environment or to have to activate a specific environment.

To install a global package, use this command
```
pixi global install PACKAGE_NAME
```
You can also install multiple packages at once by listing them
```
pixi global install PACKAGE1 PACKAGE2
```

By default, pixi will install global package environments to `$HOME/.pixi/envs` and the wrapper scripts to `$HOME/.pixi/bin` and uses `$XDG_CACHE_DIR/rattler` for the package cache.  `$XDG_CACHE_DIR` resolves to `$HOME/.cache` on Linux and `$HOME/Library/Caches` on macOS by default.  If you are operating in an environment such as an HPC cluster where home folder has limited space, you can install global packages in a different folder and also use a different cache by defining the `PIXI_HOME` and `RATTLER_CACHE_DIR` folders like so:
```
PIXI_HOME=SOME_FOLDER RATTER_CACHE_DIR=SOME_OTHER_FOLDER pixi global install PACKAGE_NAME
```