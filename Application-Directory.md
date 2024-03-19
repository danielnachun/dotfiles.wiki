### Overview
This configuration installs a large number of useful programs to provide a complete development environment with minimal effort.  This page will provide an overview of the programs installed by default to make it easier to know what each program is for.

In addition the links to the homepage of each tool, there are several ways you can find help for how to use each tool:
* Most tools have a built-in help that can be displayed by running their built-in help with `TOOL_NAME -h` or `TOOL_NAME --help`.
* Some tools also have a man page that can be accessed using `man TOOL_NAME`.
* Some tools also have simplified man pages provided by (tldr.sh)[https://tldr.sh], which can be displayed using `tldr TOOL_NAME`.

### Archive managers
Tools for compressing and decompressing files in various formats
* [atool](https://www.nongnu.org/atool/) - "universal" tool for working with archives in many formats - does not implement any compression routines itself, so underlying tools must be installed
* [bzip2](https://sourceware.org/bzip2/) - compress and decompress `.bz2` files
* [cpio](https://www.gnu.org/software/cpio/) - compress and decompress `.cpio` files
* [dtrx](https://github.com/dtrx-py/dtrx) - "universal" tool for working with archives in many formats - does not implement any compression routines itself, so underlying tools must be installed
* [go-archiver](https://github.com/mholt/archiver) - "universal" tool for working with archives - uses its own builtin implementations
* [gzip](https://www.gnu.org/software/gzip/) - compress and decompress `.gz` files
* [lzip](https://www.nongnu.org/lzip/) - compress and decompress `.lz` files
* [lzop](https://www.lzop.org) - compress and decompress `.lzo` files
* [ouch](https://github.com/ouch-org/ouch) - "universal" tool for working with archives - uses its own builtin implementations
* [p7zip](https://p7zip.sourceforge.net) - compress and decompress `.7z` files and some other file types
* [pax](https://www.mirbsd.org/pax.htm) - legacy alternative to GNU `tar`
* [pbzip2](http://compression.great-site.net/pbzip2) - parallel `bzip2` 
* [pigz](https://zlib.net/pigz/) - parallel `gzip`
* [pixz](https://github.com/vasi/pixz) - parallel `xz`
* [plzip](https://www.nongnu.org/lzip/plzip.html) - parallel `lzip`
* [tar](https://www.gnu.org/software/tar/) - classic archiver manager for `.tar` files
* [unar](https://theunarchiver.com/command-line) - "universal" tool for extracting with archives - uses its own builtin implementations
* [unzip](https://infozip.sourceforge.net/UnZip.html) - decompress `.zip` archives
* [xz](https://xz.tukaani.org/xz-utils/) - compress and decompress `.xz` archives
* [zip](https://infozip.sourceforge.net/Zip.html) - compress `.zip` archives
* [zstd](http://facebook.github.io/zstd/) - compress and decompress `.zstd` archives

### Batch renaming
Tools to rename large numbers of files programmatically
* [f2](https://github.com/ayoisaiah/f2) - Batch renaming utility
* [massren](https://github.com/laurent22/massren) - Rename files in your text editor
* [nomino](https://github.com/yaa110/nomino) - Batch renaming utility
* [pipe-rename](https://github.com/marcusbuffett/pipe-rename) - Rename files in your text editor
* [rename](http://plasmasturm.org/code/rename/) - Batch renaming utility
* [rnr](https://github.com/ismaelgv/rnr) - Batch renaming utility

### Build tools
Tools to help build software packages
* [alex](https://github.com/haskell/alex) - Parser written in and used by Haskell
* [ant](https://ant.apache.org) - Java build tool
* [autoconf](https://www.gnu.org/software/autoconf/) - generate `configure` script from `configure.ac` - part of autotools
* [autogen](https://autogen.sourceforge.net) - template processor
* [automake](https://www.gnu.org/software/automake/) - generate `Makefile.in` template from `Makefile.am` - part of autotools
* [binutils](https://www.gnu.org/software/binutils/) - tools for building and modify binaries
* [bison](https://www.gnu.org/software/bison/) - classic parser
* [cake](https://cakebuild.net) - .NET build tool
* [cmake](https://cmake.org) - modern C/C++ build tool
* [coursier](https://get-coursier.io) - Scala dependency manager
* [dune](https://dune.build) - OCaml build tool
* [fake](https://fake.build) - F# build tool
* [flex](https://github.com/westes/flex) - classic lexer
* [happy](https://github.com/haskell/happy) - Parser written in and used by Haskell
* [ivy](https://ant.apache.org/ivy/) - Java dependency manager
* [libtool](https://www.gnu.org/software/libtool/) - tool to build shared libraries - part of autotools
* [lld](https://lld.llvm.org) - LLVM linker
* [m4](https://www.gnu.org/software/m4/) - classic macro processor
* [maven](https://maven.apache.org) - JDK build tool
* [meson](https://mesonbuild.com) - modern build system for many languages
* [mill](https://mill-build.com/mill/Intro_to_Mill.html) - Scala build tool
* [mx](https://github.com/graalvm/mx) - GraalVM build tool
* [ninja](https://ninja-build.org) - modern alternative to make
* [nuke](https://nuke.build) - .NET build tool
* [paket](https://fsprojects.github.io/Paket/) - .NET dependency manager
* [patchelf](https://github.com/NixOS/patchelf) - patch RPATH and dynamic linker of ELF files
* [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) - tool to find compiler flags
* [sbt](https://www.scala-sbt.org) - Scala build tool
* [shake](https://shakebuild.com) - modern alternative to make for Haskell

### Calculators
Tools for numerical calculations on the command line
* [bc](https://www.gnu.org/software/bc/) - classic CLI calculator
* [eva](https://github.com/nerdypepper/eva) - alternative to `bc`
* [fend](https://github.com/printfn/fend) - alternative to `bc`
* [kalker](https://github.com/PaddiM8/kalker) - sophisticated calculator

### Code formatters
Tools to automatically format code following specific language standards
* [autopep8](https://pypi.org/project/autopep8/) - automatically format Python code to follow PEP 8 style guide
* [black](https://github.com/psf/black) - strict code formatter for Python
* [cabal-fmt](https://github.com/phadej/cabal-fmt) - format .cabal files
* [cbfmt](https://github.com/lukas-reineke/cbfmt) - format codeblocks in Markdown
* [comby](https://github.com/comby-tools/comby) - code refactoring tool
* [dfmt](https://github.com/dlang-community/dfmt) - format D
* [docformatter](https://pypi.org/project/docformatter/) - format Python docstrings
* [dotnet-format](https://github.com/dotnet/format) - format .NET languages
* [dprint](https://dprint.dev) - multi-language formatter
* [eradicate](https://pypi.org/project/eradicate/) - remove commented out code from Python
* [fantomas](https://fsprojects.github.io/fantomas/) - format F# code
* [fastmod](https://github.com/facebookincubator/fastmod) - large scale code refactoring
* [fprettify](https://pypi.org/project/fprettify/) - Fortran prettifier
* [gersemi](https://pypi.org/project/gersemi/) - Cmake formatter
* [godoctor](https://github.com/godoctor/godoctor) - Go refactoring tool
* [goimports-reviser](https://github.com/incu6us/goimports-reviser) - Go imports sorter
* [gomodifytags](https://github.com/fatih/gomodifytags) - modify Go struct tags
* [go-shfmt](https://github.com/mvdan/sh) - Shell script formatter
* [gofumpt](https://github.com/mvdan/gofumpt) - Go formatter
* [golines](https://github.com/segmentio/golines) - Go formatter to fix long lines
* [google-java-format](https://github.com/google/google-java-format) - Java formatter
* [goosebib](https://github.com/tdegeus/GooseBib) - BibTeX formatter
* [impl](https://github.com/josharian/impl) - generate stubs for Go interface
* [isort](https://pypi.org/project/isort/) - Sort Python imports
* [luaformatter](https://github.com/Koihik/LuaFormatter) - Lua formatter
* [mdformat](https://mdformat.readthedocs.io/en/stable/) - Markdown formatter
* [ocdc](https://github.com/mdwint/ocdc) - changelog formatter
* [prettierd](https://github.com/fsouza/prettierd) - Multi-language prettier
* [pyink](https://github.com/google/pyink) - Python formatter 
* [remark-cli](https://github.com/remarkjs/remark/blob/main/packages/remark-cli/readme.md) - Markdown formatter
* [rubyfmt](https://github.com/fables-tales/rubyfmt) - Ruby formatter
* [rufo](https://github.com/ruby-formatter/rufo) - Ruby formatter
* [scalafmt](https://scalameta.org/scalafmt/) - Scala formatter
* [scalariform](https://github.com/scala-ide/scalariform) - Scala formatter
* [stylish-haskell](https://github.com/haskell/stylish-haskell) - Haskell formatter
* [stylua](https://github.com/JohnnyMorganz/StyLua) - Lua formatter
* [tidy-html5](http://www.html-tidy.org) - HTML formatter
* [uncrusfity](https://github.com/uncrustify/uncrustify) - Beautify C++ code
* [usort](https://pypi.org/project/usort/) - Python import sorter
* [xmlformatter](https://pypi.org/project/xmlformatter/) - XML formatter
* [yamlfix](https://lyz-code.github.io/yamlfix/) - YAML formatter
* [yamlfmt](https://github.com/mmlb/yamlfmt) - YAML formatter
* [yapf](https://pypi.org/project/yapf/) - Yet another python formatter
* [zprint](https://github.com/kkinnear/zprint) - Clojure formatter

### Compilers
Compilers translate systems programming languages to native machine code
* [clang](https://clang.llvm.org) - Clang C compiler (part of LLVM) 
* [clangxx](https://clang.llvm.org) - Clang C++ compiler (part of LLVM)
* [crystal](https://crystal-lang.org) - Crystal compiler
* [dmd](https://wiki.dlang.org/Development_tools) - Digital Mars D compiler (Intel-only)
* [gcc](https://gcc.gnu.org) - GNU C compiler (part of GCC)
* [gfortran](https://gcc.gnu.org) - GNU Fortran compiler (part of GCC)
* [ghc](https://www.haskell.org/ghc/) - Glasgow Haskell Compiler
* [gxx](https://gcc.gnu.org) - GNU C++ compiler (part of GCC)
* [go](https://go.dev) - Go compiler
* [ldc](https://wiki.dlang.org/LDC) - LLVM-based D compiler
* [ocaml](https://ocaml.org) - OCaml compiler
* [rust](https://www.rust-lang.org) - Rust compiler
* [sbcl](https://www.sbcl.org) - Steel Bank Common List compiler
* [zig](https://ziglang.org) - Zig compiler

### Compiler tools
Miscellaneous tools for working with compilers
* [clang-tools](https://clang.llvm.org) - Tools for Clang 
* [dtools](https://dlang.org) - Tools for D compilers
* [llvm-tools](https://llvm.org) - Tools for LLVM

### Configuration files
Tools for working with configuration files
* [dhall](https://dhall-lang.org)
* [go-jsonnet](https://github.com/google/go-jsonnet)

### Debuggers and profilers
Tools for debugging and profiling code, some of which are support the Debug Adapter Protocol
* [delve](https://github.com/go-delve/delve) - Go debugger
* [dotnet-diagnostics](https://github.com/dotnet/diagnostics) - Diagnostic and debugging tools for .NET
* [gdb](https://sourceware.org/gdb/) - GNU Debugger (Intel only)
* [gccdiag](https://gitlab.com/andrejr/gccdiag) - Diagnostic flags for GCC
* [ilspy](https://sourceware.org/gdb/) - .NET disassembler
* [lldb](https://lldb.llvm.org) - LLVM debugger
* [netcoredbg](https://github.com/Samsung/netcoredbg) - .NET debugger
* [py-spy](https://github.com/benfred/py-spy) - Python profiler
* [rbspy](https://rbspy.github.io) - Ruby profiler
* [valgrind](https://valgrind.org) - Memory management and debugging tool (Linux-only)

### Diff tools
Tools for comparing text files
* [diff-so-fancy](https://github.com/so-fancy/diff-so-fancy) - fancy diffs
* [diffr](https://github.com/mookid/diffr) - word by word diffs
* [difftastic](https://difftastic.wilfred.me.uk) - structural diff tool that understands syntax
* [diffutils](https://www.gnu.org/software/diffutils/) - classic `diff` command
* [git-delta](https://dandavison.github.io/delta/) - syntax highlight diff
* [jd](https://github.com/josephburnett/jd) - JSON diff and patch 
* [zet](https://github.com/yarrow/zet) - set operations between files

### Disk usage management
Tools to quantify disk usage
* [df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html) - classic disk usage utility
* [diskonaut](https://github.com/imsnif/diskonaut) - Terminal disk space navigator
* [diskus](https://github.com/sharkdp/diskus) - A minimal, fast alternative to 'du -sh'
* [du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html#du-invocation) - classic disk usage utility
* [duc](https://github.com/zevv/duc) - a library and suite of tools for inspecting disk usage
* [duf](https://github.com/muesli/duf) - a better 'df' alternative
* [dust](https://github.com/bootandy/dust) - A more intuitive version of du in rust
* [gdu](https://github.com/dundee/gdu) - Fast disk usage analyzer with console interface written in Go
* [godu](https://github.com/viktomas/godu) - Simple golang utility helping to discover large files/folders
* [ncdu](https://dev.yorhel.nl/ncdu) - ncurses disk usage tool

### Dotfile managers
Tools for managing configuration files
* [chezmoi](https://www.chezmoi.io) - Dotfile manager used to set up this configuration

### Duplicate file management and file cleanup
Tools for finding duplicate files
* [ddh](https://github.com/darakian/ddh) - duplicate file finder
* [fclones](https://github.com/pkolaczk/fclones) - duplicate file finder
* [kondo](https://github.com/tbillington/kondo) - Cleans dependencies and build artifacts from your projects.
* [periscope](https://github.com/anishathalye/periscope) - duplicate file finder

### File browsers/managers
Tools to browser and manage files
* [as-tree](https://github.com/jez/as-tree) - print list of paths as a tree
* [broot](https://github.com/Canop/broot) - alternative to `tree`
* [felix](https://kyoheiu.dev/felix/) - TUI file manager
* [joshuto](https://github.com/kamiyaa/joshuto) - ranger-like file manager
* [lf](https://github.com/gokcehan/lf) - ranger-like file manager
* [llama](https://github.com/antonmedv/walk) - simple file manager 
* [nnn](https://github.com/jarun/nnn) -  unorthodox terminal file manager
* [ranger-fm](https://github.com/ranger/ranger) - vim-inspired filemanager for the console
* [tere](https://github.com/mgunyho/tere) - Terminal file explorer
* [tre-command](https://github.com/dduan/tre) - improved `tree` command
* [tree](https://gitlab.com/OldManProgrammer/unix-tree) - classic command to view file tree 
* [xplr](https://xplr.dev) - hackable, minimal, fast TUI file explorer

### File monitoring;
Tools that trigger actions when a file is modified
* [entr](https://github.com/eradman/entr) - Run arbitrary commands when files change
* [fswatch](https://github.com/emcrisostomo/fswatch) - cross-platform file change monitor with multiple backends
* [gaze](https://github.com/wtetsu/gaze) - Executes commands when files change
* [hwatch](https://github.com/blacknon/hwatch) - modern alternative to watch
* [watchexec](https://github.com/watchexec/watchexec) - Executes commands in response to file modifications

### File search
Tools to search for files
* [findutils](https://www.gnu.org/software/findutils/) - classic `find` command
* [fd-find](https://github.com/sharkdp/fd) - simple, fast and user-friendly alternative to 'find'

### File transfer and copying
Tools for copying and transferring files locally and remotely
* [aria2](https://aria2.github.io) - parallel download tool
* [curl](https://curl.se) - classic tool for downloading files
* [curlie](https://github.com/rs/curlie) - modern curl alternative
* [fcp](https://github.com/Svetlitski/fcp) - faster alternative to cp
* [gcsfuse](https://github.com/GoogleCloudPlatform/gcsfuse) - FUSE backend to Google Cloud storage (Linux-only)
* [gdown](https://github.com/wkentaro/gdown) - Google Drive downloader
* [globus-cli](https://docs.globus.org/cli/) - CLI interface to globus
* [gsutil](https://cloud.google.com/storage/docs/gsutil) - CLI interface to Google Cloud storage
* [lftp](https://lftp.yar.ru) - FTP client
* [lychee](https://github.com/lycheeverse/lychee) - link checker
* [ncftp](https://www.ncftp.com/ncftp/) - ncurses FTP client
* [orgalorg](https://github.com/reconquest/orgalorg) - parallel SSH and file synchronization tool
* [pget](https://github.com/Code-Hex/pget) - go rewrite of wget
* [pycp](https://pypi.org/project/pycp/) - cp with a progressbar
* [rclone](https://rclone.org) - cloud storage sync tool
* [rsync](https://rsync.samba.org) - classic file sync tool
* [rusync](https://github.com/your-tools/rusync) - rsync rewrite in Rust
* [wget](https://www.gnu.org/software/wget/) - simple download tool
* [xh](https://github.com/ducaale/xh) - fast http request tool

### Git tools
Git is a very population version control system with a large ecosystem of other tools
* [bit-git](https://github.com/chriswalz/bit) - modern git CLI
* [fetch](https://github.com/gruntwork-io/fetch) - download files from GitHub repos
* [flint](https://github.com/pengwynn/flint) - check your project for common sources of contributor friction
* [fork-cleaner](https://github.com/caarlos0/fork-cleaner) - clean up unused forks on your GitHub account
* [gh](https://cli.github.com) - GitHub CLI client
* [ghorg](https://github.com/gabrie30/ghorg) - clone all git repositories from an organization or user
* [git](https://git-scm.com) - original git client
* [git-absorb](https://github.com/tummychow/git-absorb) - automatic `git commit --fixup`
* [git-cliff](https://github.com/orhun/git-cliff) - changelog generator
* [git-extras](https://github.com/tj/git-extras) - miscellaneous git utilities
* [git-imerge](https://github.com/mhagger/git-imerge) - incremental merge for git
* [git-town](https://www.git-town.com) - high level CLI for git
* [gitql](https://github.com/filhodanuvem/gitql) - query git repos with SQL commands
* [gitui](https://github.com/extrawurst/gitui) - terminal UI for git written in rust
* [go-ghq](https://github.com/x-motemen/ghq) - clone Github repositories
* [kickstart](https://github.com/Keats/kickstart) - templates for starting git repository
* [lazygit](https://github.com/jesseduffield/lazygit) - terminal UI for git
* [lefthook](https://github.com/evilmartians/lefthook) - git hooks manager
* [prr](https://github.com/danobi/prr) - code review for GitHub
* [reposurgeon](http://www.catb.org/~esr/reposurgeon/) - make complex changes to git repositories
* [spr](https://github.com/ejoffe/spr) - stacked pull requests for GitHub
* [stgit](https://stacked-git.github.io) - manage git commits as stacks of patches
* [tig](https://jonas.github.io/tig/) - ncurses interface for git

### PGP
Tools to work with PGP, a data signature and encryption standard
* [gnupg](https://gnupg.org) - GNU PGP client
* [gpg-tui](https://github.com/orhun/gpg-tui) - GnuPG key manager
* [pinentry](https://github.com/gpg/pinentry) - password entry tool useful for PGP keys
* [pinentry-mac](https://github.com/gpg/pinentry) - password entry tool that uses the macOS keychain (macOS only)

### Help files
Tools for displaying help files such as manual (man) pages
* [groff](https://www.gnu.org/software/groff/) - typesetting system often used for man pages
* [man-db](https://man-db.nongnu.org) - database and viewer for man pages
* [navi](https://github.com/denisidoro/navi) - interactive cheatsheet tool
* [tealdeer](https://github.com/dbrgn/tealdeer) - tldr client in rust
* [texinfo](https://www.gnu.org/software/texinfo/) - documentation format
* [tldr](https://github.com/tldr-pages/tldr-c-client) - tldr client in C

### History managers
Tools to manage shell history
* [atuin](https://github.com/atuinsh/atuin) - sync history across multiple machines
* [hstr](https://github.com/dvorka/hstr) - history suggestion box
* [mcfly](https://github.com/cantino/mcfly) - shell history search

### Language runtimes
* clojure - Common Lisp derivative that runs on JVM
* dotnet-script - Use C# as a scripting language
* erg
* erubis
* gawk - classic scripting language for tabular data
* goawk
* groovy 
* guile
* lua
* nodejs
* perl
* python
* ruby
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
* [zoxide](https://github.com/ajeetdsouza/zoxide) - smarter cd command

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
