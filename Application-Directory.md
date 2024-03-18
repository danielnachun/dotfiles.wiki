### Overview
This configuration installs a large number of useful programs to provide a complete development environment with minimal effort.  This page will provide an overview of the programs installed by default to make it easier to know what each program is for.

### Archive managers
Tools for compressing and decompressing files in various formats
* atool - "universal" tool for working with files in many formats - does not implement any compression routines itself, so underlying tools must be installed
* bison - classic parser
* bzip2 - compress and decompress `.bz2` files
* cpio
* dtrx - "universal" tool for working with files in many formats - does not implement any compression routines itself, so underlying tools must be installed
* go-archiver
* gzip
* happy - Parser written in and used by Haskell
* lzip
* lzop
* ocdc
* ouch
* p7zip
* pax
* pbzip2
* pigz
* pixz
* plzip
* tar
* unar
* unzip
* xz
* zip
* zstd

### Batch renaming
Tools to rename large numbers of files programmatically
* f2
* massren
* nomino
* pipe-rename
* rename
* rnr

### Build tools
* alex - Parser written in and used by Haskell
* autoconf - generate `configure` script from `configure.ac` - part of autotools
* autogen
* automake - generate `Makefile.in` template from `Makefile.am`
* binutils
* cake - .NET build tool
* cmake
* dune
* flex - classic lexer
* libtool
* lld - LLVM linker
* m4
* meson
* mx
* ninja
* nuke
* paket
* patchelf
* pkg-config
* shake

### Calculators
* bc - classic CLI calculator
* eva
* fend
* kalker

### Code formatters
Tools to automatically format code following specific language standards
* autopep8 - automatically format Python code to follow PEP 8 style guide
* black - strict code formatter for Python
* cabal-fmt - format .cabal files
* cbfmt - format codeblocks in Markdown
* comby
* dfmt - format D
* docformatter - format Python docstrings
* dotnet-format - format .NET languages
* dprint - multi-language formatter
* eradicate - remove commented out code
* fantomas - format F# code
* fastmod - large scale code refactoring
* fprettify - Fortran prettifier
* gersemi - Cmake formatter
* godoctor - Go refactoring tool
* go-shfmt - Shell script formatter
* gofumpt - Go formatter
* google-java-format - Java formatter
* goosebib - BibTeX formatter
* isort - Sort Python imports
* luaformatter - Lua formatter
* mdformat - Markdown formatter
* prettierd - Multi-language prettier
* pyink - Python formatter 
* remark-cli- Markdown formatter
* rubyfmt - Ruby formatter
* rufo
* scalafmt - Scala formatter
* scalariform - Scala formatter
* sh/gosh
* stylish-haskell
* stylua
* tidy-html5
* uncrusfity - Beautify C++ code
* usort - Python import sorter
* xmlformatter
* yamlfmt
* yapf - Yet another python formatter
* zprint - Clojure formatter

### Compilers
* clang - Clang C compiler
* clangxx - Clang C++ compiler
* crystal
* dmd - Digital Mars D compiler (Intel-only)
* gcc
* gfortran - GNU Fortran compiler
* ghc
* gxx
* go
* ldc
* ocaml
* rust
* sbcl
* zig

### Compiler tools
* clang-tools
* dtools
* gccdiag
* llvm-tools

### Configuration files
Tools for working with configuration files
* dhall
* go-jsonnet

### Copying
* fcp
* pycp
* rsync
* rusync

### Debuggers and profilers
Tools for debugging and profiling code, some of which are support the Debug Adapter Protocol
* delve - Go debugger
* dotnet-diagnostics
* gdb
* ilspy - .NET disassembler
* lldb - LLVM debugger
* py-spy - Python profiler
* rbspy - Ruby profiler
* valgrind

### Diff tools
Tools for comparing text files
* diff-so-fancy
* diffr
* difftastic
* diffutils - classic `diff` command
* git-delta
* jd - JSON diff and patch 
* zet

### Disk usage management
Tools to quantify disk usage
* diskonaut
* diskus
* duc
* duf
* dust
* gdu
* godu
* ncdu - ncurses disk usage tool

### Dotfile managers
* chezmoi

### Duplicate file management
Tools for finding duplicate files
* ddh
* fclones
* kondo
* periscope

### File browsers/managers
* as-tree - print list of paths as a tree
* broot
* felix
* joshuto
* lf
* llama
* nnn
* ranger-fm
* tere
* tre-command
* tree
* xplr

### File monitoring
* entr
* fswatch
* gaze
* hwatch
* watchexec

### File search
* findutils - classic `find` command
* fd-find

### File transfer
* aria2 - parallel download tool
* curl - classic tool for downloading files
* curlie
* gcsfuse
* gdown
* globus-cli
* gsutil
* lftp
* lychee
* ncftp
* orgalorg 
* pget - go rewrite of wget
* rclone
* wget - simple download tool
* xh

### Git tools
Git is a very population version control system with a large ecosystem of other tools
* bit-git
* fetch
* flint
* fork-cleaner
* gh - GitHub CLI client
* ghorg
* git
* git-absorb
* git-cliff
* git-extras
* git-imerge
* git-town
* gitql
* gitui
* go-ghq - clone Github repositories
* kickstart 
* lazygit
* lefthook
* prr
* reposurgeon
* spr
* stgit
* tig

### Go tools
Miscellaneous tools for Go
* goimports-reviser
* golines
* gomodifytags
* impl

### GPG
* gnupg
* gpg-tui
* pinentry
* pinentry-mac

### Help files
Tools for displaying help files
* groff (not installed by default)
* man-db
* navi
* tealdeer
* texinfo
* tldr

### History managers
Tools to manage shell history
* atuin - sync history across multiple machines
* hstr
* mcfly
* zoxide

### Language runtimes
* clojure - Common Lisp derivative that runs on JVM
* groovy 
* nodejs
* scala

### Language servers and completion engines
Language servers are a relatively new class of tools that implement the Language Server Protocol for providing completion and linting suggestions to text editors and IDEs.
* autotools-language-server - Autotools files (configure.ac, Makefile.am etc.)
* awk-language-server - Awk scripts
* azure-pipelines-language-server - Azure pipelines YAML files
* bash-language-server - Bash scripts
* clojure-lsp - Clojure
* cmake-language-server - Cmake
* compose-language-service - Docker compose
* dcd - D completion
* diagnostic-languageserver
* digestif - TeX languages
* dockerfile-language-server-nodejs - Dockerfiles
* dot-language-server
* efm-langserver
* fortls - Fortran
* fortran-language-server - Fortran
* fsautocomplete - F#
* golangci-liht-langserver - Go
* gopls - Go
* groovy-language-server - Groovy
* haskell-language-server - Haskell
* jdtls - Java
* jedi-language-server - Python
* jq-lsp - jq
* lemminx - XML
* ltex-ls - LaTeX language server
* lua-language-server - Lua
* luau-lsp - Luau
* marksman - Markdown
* neocmakelsp - Cmake language server
* omnisharp-roslyn - C# language server
* perl-navigator (not installed by default)
* perl-pls
* prosemd-lsp - Markdown prose
* pylyzer
* python-lsp-server-base
* remark-language-server
* ruby-lsp
* ruff-lsp - Python
* serve-d - D
* sql-language-server - SQL
* solargraph - Ruby 
* terraform-ls - Terraform
* texlab
* vim-language-server
* vscode-json-languageserver
* yaml-language-server

### Linters
Linters make suggested changes to code based on style and best practices guidelines 
* actionlint
* bandit - Identifies common security issues in Python code
* beautysh - Bash script beautifier
* bibclean - syntax checking and pretty printing of BibTeX citation files
* checkmake - Makefile linter
* checkstyle 
* cljstyle - Clojure linter 
* codespell - find spelling errors in code
* commitlint - syntax checking for git commits
* cppcheck
* cpplint - C++ linter
* fixjson - JSON linter
* flake8 - Python style linter
* gitlint-core
* golangci-lint - Go linter
* hadolint - Dockerfile linter
* hlint - Haskell linter
* jsonlint - JSON linter
* markdownlint-cli2 - Markdown linter
* mypy - static type checker for Python
* npm-groovy-lint - Groovy linter
* perl-app-perlimports
* perl-tidy
* pmd
* proselint
* pycodestyle
* pydocstyle
* pyflyby
* pyright
* radon - code metrics for Python
* revive - Go linter
* rubocop
* ruff - Python linter
* selene - Lua linter
* shellcheck
* shellharden
* spectral-cli - JSON and YAML linter
* standardrb - Ruby linter
* staticcheck - Go linter
* steep - Ruby type checker
* syntrax_tree
* textidote
* textlint - Linter for prose
* typos-cli - Linter for prose typos
* vale - Linter for prose
* vim-vint - Vimscript linter
* vulture - Identify dead code in Python
* yamlfix
* yamllint

### Logging tools
* angle-grinder - manipulate log files
* bartib - log run time of commands
* fblog - log viewer
* hyperfine - get run time of commands
* time

### Media tools
* djvulibre
* ghostscript
* imagemagick
* pdf2svg
* pdfcpu
* qpdf
* svg2pdf
* tectonic
* t-rec

### Miscellaneous
* chars 
* code-minimap
* coreutils
* file - identify filetypes
* gum - design interactive shell scripts
* hello
* inetutils
* licensor
* markdown-toc - generate table of contents for Markdown
* members - see members of a group
* moreutils
* patch - patch changes to code
* perl-app-cope
* restic - backup tool
* scala-cli
* skhd
* sttr
* tagref
* terminal-notifier
* the-way
* up
* util-linux
* which
* yabai

### Multi-format text manipulation
Tools for manipulating text in multiple formats
* dasel

### Package managers
* cabal-install - Haskell package manager
* conda-tree
* dub - D package manager
* mas - interface to macOS App Store (macOS only)
* topgrade - upgrade multiple package managers

### Pagers/viewers
* bat - Rust rewrite of cat
* cat (in coreutils) - dump files to screen
* ccat - Go rewrite of cat with colors
* colortail - tail with colors
* csview - viewer for CSV and TSV files
* csvprintf - viewer for CSV and TSV files
* fx - JSON viewer
* glow-md - Markdown viewer
* jsonpp - JSON viewer
* jless - JSON viewer
* less - classic pager
* mdcat - Markdown viewer\
* moar
* page
* pspg
* tv
* viu

### Parallelization
* mprocs
* parallel
* pueue
* rargs
* rush
* xargs (part of findutils)

### Process monitors
Process monitors help you to see what process are running and how many resources they are using
* bottom
* btop
* gotop
* htop
* lsof
* procps-ng
* procs
* smem
* sysstat

### Regular expression
* grex - tool to generate regular expressions
* melody - language that compiles to regular expressions

### Remote access
* openssh
* rospo
* rsc-2fa
* xauth
* xclip

### REPL
* ammonite - Scala REPL
* dotnet-repl
* ipython
* ptpython
* pry

### Scripting languages
Scripting languages generally refer to languages which are interpreted rather than compiled.  They are designed for interactivity and ease of use at the expense of slower performance and often less type safety.
* dotnet-script - Use C# as a scripting language
* erg
* erubis
* gawk - classic scripting language for tabular data
* goawk
* guile
* lua
* perl
* python
* ruby

### Shells
A shell is an interactive environment in which the user can call other executables, in some cases piping together the output of one tool to the input of another, or saving the output to a file
* bash - The default shell on many Linux distributions and formerly macOS - this just provides the latest version in case the host copy is too old
* elvish
* fish - A "friendly interactive shell" with many nice features that is less compatible with bash
* murex
* nsh
* nushell
* oh-my-posh - fancy shell configuration
* oil
* pwsh (Powershell) - The new shell for Windows (yes it does run on Linux and macOS now)
* sheldon - shell plugin manager
* shelltestrunner
* starship
* xonsh
* zsh - The default shell for this configuration and the default on macOS

### Stream editors
* sad
* sd
* sed
* ssed

### System information
* macchina
* neofetch
* zenith

### Tabular data
Tools for working with tabular data
* csvq
* datamash
* dsq
* duckdb
* qsv
* tsv-utils

### Tags
* global
* ttags - generate ctags with Tree Sitter
* universal-ctags

### Terminal demultiplexer
* tmux
* tmuxinator
* zellij

### Text editors
* amp
* emacs
* hexyl - hex editor
* mico
* neovim-remote - remote for neovim
* nvim - ambitious fork of vim
* vim - classic modal text editor

### Text filtering
* ack - code searching tool written Perl
* bingrep - grep for binary files written in rust
* cgrep - code-aware grep tool written in Haskell
* grep - classic text filtering tool
* gron - grep for JSON
* peco
* percol
* ripgrep - fast Rust rewrite of grep
* ripgrep-all - ripgrep with additional features
* semgrep
* sift
* the_silver_searcher - code searching tool written in C

### Text querying
* fq - jq for binary files
* go-yq - query YAML
* gojq - go reimplementation of jq
* htmlq - query HTML
* ijq - interactive jq
* jaq - go reimplementation of jq
* jid - JSON incremental digger
* jq - classic tool for querying JSON
* jql
* miller - manipulate tabular data
* octosql
* prql-compiler
* pup - query HTML
* taplo
* teip
* tuc
* xmlformatter
* xmlto
* xq - XML and HTML querying
* yj - convert between YAML, TOML, JSON and HCL

### Text selectors
* choose-rust
* fselect
* fzf
* fzy
* heatseeker
* pick
* skim

### Trash
* rm-imporved
* safe-rm
* send2trash
* trash-cli

### Version control systems (VCS)
Version control systems are used to manage changes to codebases
* breezy - Python 3 rewrite of the now unmaintained `bzr` client for Bazaar VCS
* cvs
* jj
* mercurial
* subversion

### Virtualization
* act - Run GitHub Actions locally
* colima
* lima
* docker
* docker-buildx
* docker-credential-helper
* podman-remote
