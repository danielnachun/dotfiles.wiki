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
* [patch](https://savannah.gnu.org/projects/patch/) - patch changes to code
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
* [beautysh](https://pypi.org/project/beautysh/) - Bash script beautifier
* [black](https://github.com/psf/black) - strict code formatter for Python
* [cabal-fmt](https://github.com/phadej/cabal-fmt) - format .cabal files
* [cbfmt](https://github.com/lukas-reineke/cbfmt) - format codeblocks in Markdown
* [cljstyle](https://github.com/greglook/cljstyle) - Clojure formatter 
* [comby](https://github.com/comby-tools/comby) - code refactoring tool
* [dfmt](https://github.com/dlang-community/dfmt) - format D
* [docformatter](https://pypi.org/project/docformatter/) - format Python docstrings
* [dotnet-format](https://github.com/dotnet/format) - format .NET languages
* [dprint](https://dprint.dev) - multi-language formatter
* [eradicate](https://pypi.org/project/eradicate/) - remove commented out code from Python
* [fantomas](https://fsprojects.github.io/fantomas/) - format F# code
* [fastmod](https://github.com/facebookincubator/fastmod) - large scale code refactoring
* [fixjson](https://github.com/rhysd/fixjson) - JSON fixer and formatter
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
* [markdown-toc](https://github.com/jonschlinkert/markdown-toc) - generate table of contents for Markdown
* [mdformat](https://mdformat.readthedocs.io/en/stable/) - Markdown formatter
* [ocdc](https://github.com/mdwint/ocdc) - changelog formatter
* [perl-app-perlimports](https://metacpan.org/dist/App-perlimports/view/script/perlimports) - Clean up Perl imports
* [perl-tidy](https://metacpan.org/pod/Perl::Tidy) - Perl formatter
* [prettierd](https://github.com/fsouza/prettierd) - Multi-language prettier
* [pyink](https://github.com/google/pyink) - Python formatter 
* [remark-cli](https://github.com/remarkjs/remark/blob/main/packages/remark-cli/readme.md) - Markdown formatter
* [rubyfmt](https://github.com/fables-tales/rubyfmt) - Ruby formatter
* [rufo](https://github.com/ruby-formatter/rufo) - Ruby formatter
* [scalafmt](https://scalameta.org/scalafmt/) - Scala formatter
* [scalariform](https://github.com/scala-ide/scalariform) - Scala formatter
* [shellharden](https://github.com/anordal/shellharden)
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
* [fselect](https://github.com/jhspetersson/fselect) - find files with SQL-like queries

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
Implementations of interpreted and byte compiled languages
* [clojure](https://clojure.org) - Common Lisp derivative that runs on JVM
* [dotnet-script](https://github.com/dotnet-script/dotnet-script) - Use C# as a scripting language
* [erg](https://erg-lang.org) - Statically typed Python derivative
* [erubis](https://github.com/kwatch/erubis) - eRuby implementation
* [groovy](https://groovy-lang.org) - optionally typed dynamic language running on JVM
* [guile](https://www.gnu.org/software/guile/) - GNU Scheme implementation
* [lua](https://www.lua.org) - high level language popular for embedded scripting
* [nodejs](https://nodejs.org) - cross-platform JavaScript runtime often used for standalone tools
* [perl](https://www.perl.org) - classic high scripting language
* [python](https://www.python.org) - high level language popular for data science and general purpose programming
* [ruby](https://www.ruby-lang.org/en/) - dynamic high level programming language
* [scala](https://www.scala-lang.org) - strongly typed functional programming language that runs on the JVM

### Language servers and completion engines
Language servers are a relatively new class of tools that implement the Language Server Protocol for providing completion and linting suggestions to text editors and IDEs.  Users usually will not directly invoke a language server - instead it will be called by a text editor or IDE.
* [autotools-language-server](https://github.com/Freed-Wu/autotools-language-server) - Language server for autotools files (configure.ac, Makefile.am etc.)
* [awk-language-server](https://github.com/Beaglefoot/awk-language-server) - Awk language server
* [azure-pipelines-language-server](https://github.com/microsoft/azure-pipelines-language-server/tree/main) - Language server for Azure pipelines YAML files
* [bash-language-server](https://github.com/bash-lsp/bash-language-server) - Bash language server
* [clojure-lsp](https://clojure-lsp.io) - Clojure language server
* [cmake-language-server](https://github.com/regen100/cmake-language-server) - Cmake language server
* [compose-language-service](https://github.com/microsoft/compose-language-service) - Language server for Docker Compose documents
* [dcd](https://github.com/dlang-community/DCD) - D completion daemon
* [diagnostic-languageserver](https://github.com/iamcco/diagnostic-languageserver) - genetic language server for diagnostic warnings
* [digestif](https://github.com/astoff/digestif) - Language server for TeX languages
* [dockerfile-language-server-nodejs](https://github.com/rcjsuen/dockerfile-language-server) - Language server for Dockerfiles
* [dot-language-server](https://github.com/nikeee/dot-language-server) - DOT/Graphviz language server
* [efm-langserver](https://github.com/mattn/efm-langserver) - General purpose language server
* [fortls](https://github.com/fortran-lang/fortls) - Fortran language server
* [fortran-language-server](https://github.com/hansec/fortran-language-server) - Fortran language server
* [fsautocomplete](https://github.com/fsharp/FsAutoComplete) - F# language server
* [golangci-liht-langserver](https://github.com/nametake/golangci-lint-langserver) - Golangci-lint language server
* [gopls](https://github.com/golang/tools/tree/master/gopls) - Go language server
* [groovy-language-server](https://github.com/GroovyLanguageServer/groovy-language-server) - Groovy language server
* [haskell-language-server](https://github.com/haskell/haskell-language-server) - Haskell language server
* [jdtls](https://github.com/eclipse-jdtls/eclipse.jdt.ls) - Java language server
* [jedi-language-server](https://github.com/pappasam/jedi-language-server) - Python Jedi language server
* [jq-lsp](https://github.com/wader/jq-lsp) - jq language server
* [lemminx](https://github.com/eclipse/lemminx) - XML language server
* [ltex-ls](https://github.com/valentjn/ltex-ls) - LaTeX language server
* [lua-language-server](https://github.com/LuaLS/lua-language-server) - Lua language server
* [luau-lsp](https://github.com/JohnnyMorganz/luau-lsp) - Luau language server
* [marksman](https://github.com/artempyanykh/marksman) - Markdown language server
* [neocmakelsp](https://github.com/Decodetalkers/neocmakelsp) - Cmake language server
* [omnisharp-roslyn](https://github.com/OmniSharp/omnisharp-roslyn) - C# language server
* [perl-navigator](https://github.com/bscan/PerlNavigator) - Perl language server
* [perl-pls](https://github.com/FractalBoy/perl-language-server) - Perl language server
* [prosemd-lsp](https://github.com/kitten/prosemd-lsp) - Markdown prose language server
* [pylyzer](https://github.com/mtshiba/pylyzer) - Python language server
* [python-lsp-server-base](https://github.com/palantir/python-language-server) - Python language server
* [remark-language-server](https://github.com/remarkjs/remark-language-server) - remark-cli language server
* [ruby-lsp](https://github.com/Shopify/ruby-lsp) - Ruby language server
* [ruff-lsp](https://github.com/astral-sh/ruff-lsp) - Ruff language server
* [serve-d](https://github.com/Pure-D/serve-d) - D language server
* [sql-language-server](https://github.com/joe-re/sql-language-server) - SQL language server
* [solargraph](https://solargraph.org) - Ruby language server 
* [taplo](https://taplo.tamasfe.dev) - Language server and formatter for TOML
* [terraform-ls](https://github.com/hashicorp/terraform-ls) - Terraform language server
* [texlab](https://github.com/latex-lsp/texlab) - LaTeX language server
* [vim-language-server](https://github.com/iamcco/vim-language-server) - VimScript language server
* [vscode-json-languageservice](https://github.com/microsoft/vscode-json-languageservice) - JSON language server
* [yaml-language-server](https://github.com/redhat-developer/yaml-language-server) - YAML language server

### Linters
Linters make suggested changes to code based on style and best practices guidelines 
* [actionlint](https://github.com/rhysd/actionlint) - static checker for GitHub Actions
* [bandit](https://pypi.org/project/bandit/) - identifies common security issues in Python code
* [bibclean](https://ftp.math.utah.edu/pub/bibclean/) - syntax checking and pretty printing of BibTeX citation files
* [checkmake](https://github.com/mrtazz/checkmake) - Makefile linter
* [checkstyle](https://checkstyle.sourceforge.io) - Java style checker
* [codespell](https://github.com/codespell-project/codespell) - find spelling errors in code
* [commitlint](https://github.com/conventional-changelog/commitlint) - syntax checking for git commits
* [cppcheck](https://cppcheck.sourceforge.io) - static analysis tool for C++
* [cpplint](https://github.com/cpplint/cpplint) - static code checker for C++
* [flake8](https://flake8.pycqa.org/en/latest/) - Python style linter
* [gitlint-core](https://github.com/jorisroovers/gitlint) - linter for git commit messages
* [golangci-lint](https://github.com/golangci/golangci-lint) - Go linter
* [hadolint](https://github.com/hadolint/hadolint) - Dockerfile linter
* [hlint](https://github.com/ndmitchell/hlint) - Haskell linter
* [jsonlint](https://github.com/zaach/jsonlint) - JSON linter
* [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) - Markdown linter
* [mypy](https://www.mypy-lang.org) - static type checker for Python
* [npm-groovy-lint](https://github.com/nvuillam/npm-groovy-lint) - Groovy linter
* [pmd](https://github.com/pmd/pmd) - multilanguage static code analyzer
* [proselint](https://github.com/amperser/proselint) - linter for prose
* [pycodestyle](https://pypi.org/project/pycodestyle/) - Python style checker
* [pydocstyle](https://pypi.org/project/pydocstyle/) - static analysis tool for Python docstrings
* [pyright](https://github.com/microsoft/pyright) - static type checker for Python
* [revive](https://github.com/mgechev/revive) - Go linter
* [rubocop](https://github.com/rubocop/rubocop/) - Ruby static code analyzer and formatter
* [ruff](https://docs.astral.sh/ruff/) - Python linter and formatter
* [selene](https://github.com/Kampfkarren/selene) - Lua linter
* [semgrep](https://semgrep.dev) - static code analysis tool for multiple languages
* [shellcheck](https://github.com/koalaman/shellcheck) - Static analysis tool for shell scripts
* [spectral-cli](https://github.com/stoplightio/spectral) - JSON and YAML linter
* [standardrb](https://github.com/standardrb/standard) - Ruby linter
* [staticcheck](https://staticcheck.io) - Go linter
* [steep](https://github.com/soutaro/steep) - Ruby type checker
* [textidote](https://github.com/sylvainhalle/textidote) - Prose style checking in LaTeX
* [textlint](https://github.com/textlint/textlint) - Linter for prose
* [typos-cli](https://github.com/crate-ci/typos) - Linter for prose typos
* [vale](https://vale.sh) - Linter for prose
* [vim-vint](https://github.com/Vimjas/vint) - Vimscript linter
* [vulture](https://pypi.org/project/vulture/) - Identify dead code in Python
* [yamllint](https://github.com/adrienverge/yamllint) - YAML linter

### Logging tools
Tools for generate and manipulating logs
* [angle-grinder](https://github.com/rcoh/angle-grinder) - manipulate log files
* [bartib](https://github.com/nikolassv/bartib) - log run time of commands
* [hyperfine](https://github.com/sharkdp/hyperfine) - get run time of commands
* [radon](https://pypi.org/project/radon/) - code metrics for Python
* [time](https://www.gnu.org/software/time/) - get run time of commands

### Media tools
Tools to manipulate document, image, and video files
* [djvulibre](https://djvu.sourceforge.net) - view and convert DjVu files
* [ghostscript](https://www.ghostscript.com) - interpreter for PostScript and PDF files
* [imagemagick](https://imagemagick.org/index.php) - software suite for editing and manipulating images
* [pdf2svg](https://github.com/dawbarton/pdf2svg) - convert PDF to SVG files
* [pdfcpu](https://pdfcpu.io) - PDF processor written in Go
* [qpdf](https://qpdf.sourceforge.io) - PDF transformation tool
* [svg2pdf](https://cairographics.org) - convert SVG to PDF
* [tectonic](https://tectonic-typesetting.github.io/en-US/) - LaTeX engine written in Rust
* [t-rec](https://github.com/sassman/t-rec-rs) - terminal recorder

### Language tools
Miscellaneous tools for specific languages
* [licensor](https://github.com/jpvillaisaza/licensor) - Haskell license helper
* [pyflyby](https://github.com/deshaw/pyflyby) - Python development tools
* [syntrax_tree](https://github.com/ruby-syntax-tree/syntax_tree) - interact with Ruby syntax tree
* [scala-cli](https://scala-cli.virtuslab.org) - general purpose CLI for Scala

### Miscellaneous
* [chars](https://github.com/boinkor-net/chars) - tool to display information about Unicode characters
* [code-minimap](https://github.com/wfxr/code-minimap) - code minimap reader
* [coreutils](https://www.gnu.org/software/coreutils/) - basic shell utilities
* [file](https://darwinsys.com/file/) - identify filetypes
* [gum](https://github.com/charmbracelet/gum) - design interactive shell scripts
* [hello](https://www.gnu.org/software/hello/) - test program that prints "Hello, world!"
* [inetutils](https://www.gnu.org/software/inetutils/) - basic network utilities
* [members](https://packages.qa.debian.org/m/members.html) - see members of a group
* [moreutils](https://joeyh.name/code/moreutils/) - miscellaneous UNIX utilities
* [perl-app-cope](https://github.com/xvybihal/cope) - colorizer
* [restic](https://restic.net) - backup tool
* [skhd](https://github.com/koekeishiya/skhd) - hotkey daemon for macOS (macOS only)
* [terminal-notifier](https://github.com/julienXX/terminal-notifier) - send notifications from terminal on macOS (macOS only)
* [the-way](https://github.com/out-of-cheese-error/the-way) - snippers manager for terminal
* [util-linux](https://github.com/util-linux/util-linux) - random collection of Linux utilities (also works on macOS) 
* [which](https://savannah.gnu.org/projects/which) - utility to find path of an executable
* [yabai](https://github.com/koekeishiya/yabai) - tiling window manager for macOS (macOS only)
* [zoxide](https://github.com/ajeetdsouza/zoxide) - smarter cd command

### Package managers
Tools for building and installing software packages.  These are used to build some conda packages, and are also needed for developing packages from source.
* [cabal-install](https://www.haskell.org/cabal/) - Haskell package manager
* [conda-tree](https://github.com/conda-incubator/conda-tree) - show dependencies for conda package as a tree
* [dub](https://github.com/dlang/dub) - D package manager
* [mas](https://github.com/mas-cli/mas) - interface to macOS App Store (macOS only)
* [topgrade](https://github.com/topgrade-rs/topgrade) - upgrade multiple package managers

### Pagers/viewers
View text files of various formats
* [bat](https://github.com/sharkdp/bat) - Rust rewrite of cat
* [cat](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html#cat-invocation) (in coreutils) - dump files to screen
* [ccat](https://github.com/owenthereal/ccat) - Go rewrite of cat with colors
* [colortail](https://github.com/joakim666/colortail) - tail with colors
* [csview](https://github.com/wfxr/csview) - viewer for CSV and TSV files
* [csvprintf](https://github.com/archiecobbs/csvprintf) - viewer for CSV and TSV files
* [fblog](https://github.com/brocode/fblog) - log viewer
* [fx](https://github.com/antonmedv/fx) - JSON viewer
* [glow-md](https://github.com/charmbracelet/glow) - Markdown viewer
* [jsonpp](https://github.com/jmhodges/jsonpp) - JSON viewer
* [jless](https://github.com/PaulJuliusMartinez/jless) - JSON viewer
* [less](https://www.greenwoodsoftware.com/less/) - classic pager
* [mdcat](https://github.com/swsnr/mdcat) - Markdown viewer
* [moar](https://github.com/walles/moar) - pager written in Go
* [page](https://github.com/i60r/page) - use neovim as pager
* [pspg](https://github.com/okbob/pspg) - pager for SQL and tabular data
* [tv](https://github.com/alexhallam/tv) - cross platform tabular data viewer
* [viu](https://github.com/atanunq/viu) - terminal image viewer

### Parallelization
* [mprocs](https://github.com/pvolok/mprocs) - run multiple commands in parallel
* [parallel](https://www.gnu.org/software/parallel/) - classic tool for running commands in parallel
* [pueue](https://github.com/Nukesor/pueue) - process a queue of shell commands
* [rargs](https://github.com/lotabout/rargs) - xargs + awk with pattern-matching support
* [rush](https://github.com/shenwei356/rush) - cross platform tool for executing plans in parallel
* [xargs](https://www.gnu.org/software/findutils/manual/html_node/find_html/xargs-options.html) (part of findutils) - run commands over a list, optionally in parallel

### Process monitors
Process monitors help you to see what process are running and how many resources they are using
* [bottom](https://github.com/ClementTsang/bottom) - cross platform process monitor
* [btop](https://github.com/aristocratos/btop) - resource monitor
* [gotop](https://github.com/xxxserxxx/gotop) - graphical activity monitor
* [htop](https://htop.dev) - interactive process viewer
* [lsof](https://github.com/lsof-org/lsof) - list open files
* [procps-ng](https://gitlab.com/procps-ng/procps) - utilities to monitor and manage processes
* [procs](https://github.com/dalance/procs) - replacement for ps written in Rust
* [smem](https://www.selenic.com/smem/) - memory usage reporting tool
* [sysstat](https://github.com/sysstat/sysstat) - performance monitoring tools for Linux (Linux-only)
* [zenith](https://github.com/bvaisvil/zenith) - top/htop with charts

### Regular expression
Regular expressions are a powerful method to modify and filter text
* [grex](https://github.com/pemistahl/grex) - tool to generate regular expressions
* [melody](https://github.com/yoav-lavi/melody) - language that compiles to regular expressions

### Remote access
Tools to access remote servers
* [openssh](https://www.openssh.com) - SSH client and server
* [rospo](https://github.com/ferama/rospo) - persistent SSH tunnels
* [rsc-2fa](https://github.com/rsc/2fa) - two-factor authentication on the command line
* [xauth](https://www.x.org/archive/X11R6.8.1/doc/xauth.1.html) - manage X server authorization
* [xclip](https://github.com/astrand/xclip) - command line interface to X11 clipboard

### REPL
Tools that provide a read-eval-print-loop to interactive evaluate code
* [ammonite](https://ammonite.io) - Scala REPL
* [dotnet-repl](https://github.com/jonsequitur/dotnet-repl) - REPL for .NET languages
* [ipython](https://ipython.org) - Python REPL
* [ptpython](https://github.com/prompt-toolkit/ptpython) - Python REPL
* [pry](https://github.com/pry/pry) - Ruby REPL that is an alternative to IRB

### Shells
A shell is an interactive environment in which the user can call other executables, in some cases piping together the output of one tool to the input of another, or saving the output to a file
* [bash](https://www.gnu.org/software/bash/) - the default shell on many Linux distributions and formerly macOS
* [elvish](https://github.com/elves/elvish) - powerful scripting language and shell
* [fish](https://github.com/fish-shell/fish-shell) - A "friendly interactive shell" with many nice features, not POSIX compatible
* [murex](https://murex.rocks) - intuitive, type shell
* [nsh](https://github.com/nuta/nsh) - fish-like shell that is POSIX compatible
* [nushell](https://www.nushell.sh) - new type of shell inspired by powershell
* [oh-my-posh](https://github.com/JanDeDobbeleer/oh-my-posh) - customizable shell prompt
* [oil](https://www.oilshell.org) - new shell that retains bash compatibility
* [pwsh](https://github.com/PowerShell/PowerShell) (Powershell) - The new shell for Windows (also supports Linux and macOS)
* [sheldon](https://github.com/rossmacarthur/sheldon) - shell plugin manager
* [shelltestrunner](https://github.com/simonmichael/shelltestrunner) - testing tool for shell scripts
* [starship](https://github.com/starship/starship) - customizable shell prompt
* [xonsh](https://xon.sh) - Python-powered shell
* [zsh](https://www.zsh.org) - The default shell for this configuration and the default on macOS

### Stream editors
Stream editors allow you to modify text piped into them from standard input
* [sad](https://github.com/ms-jpq/sad) - Go rewrite of sed
* [sd](https://github.com/chmln/sd) - Rust rewrite of sed
* [sed](https://www.gnu.org/software/sed/) - classic string editor
* [ssed](https://directory.fsf.org/wiki/Super-sed) - sed with extra features
* [sttr](https://github.com/abhimanyu003/sttr) - app to perform various operations on strings
* [teip](https://github.com/greymd/teip) - help sed edit files
* [up](https://github.com/akavel/up) - preview changes made in pipes

### System information
Tools to display information about OS and hardware
* [macchina](https://github.com/Macchina-CLI/macchina) - system information tool focused on performance
* [neofetch](https://github.com/dylanaraps/neofetch) - command line system information tool written in bash

### Tabular data
Tools for working with tabular data
* [choose-rust](https://github.com/theryangeary/choose) - fast alternative to cut and awk
* [datamash](https://www.gnu.org/software/datamash/) - perform numeric, textual and statistical operations on tabular data
* [gawk](https://www.gnu.org/software/gawk/) - classic scripting language for tabular data
* [goawk](https://github.com/benhoyt/goawk) - Go rewrite of gawk
* [miller](https://github.com/johnkerl/miller) - manipulate tabular data
* [qsv](https://github.com/jqnatividad/qsv) - manipulate tabular data
* [tsv-utils](https://github.com/eBay/tsv-utils) - manipulate tabular data
* [tuc](https://github.com/riquito/tuc) - select columns in tabular data

### Tags
Tags are used to mark locations of importance in code (functions, class definitions, etc.)
* [global](https://www.gnu.org/software/global/) - code tagging system
* [tagref](https://github.com/stepchowfun/tagref) - code tagging system
* [ttags](https://github.com/npezza93/ttags) - generate ctags with Tree Sitter
* [universal-ctags](https://github.com/universal-ctags/ctags) - maintained implementation of ctags, a classic tagging tool

### Terminal demultiplexer
Terminal demultiplexers allow you to split your terminal session into panes and windows and detach sessions.
* [tmux](https://github.com/tmux/tmux) - highly configurable terminal demultiplexer
* [tmuxinator](https://github.com/tmuxinator/tmuxinator) - manage complex tmux sessions easily
* [zellij](https://github.com/zellij-org/zellij) - terminal demultiplexer with batteries included

### Text editors
Text editors are used to edit text files such as source code and configuration files
* [amp](https://amp.rs) - complete text editor for your terminal
* [emacs](https://www.gnu.org/software/emacs/) - highly customizable text editor
* [hexyl](https://github.com/sharkdp/hexyl) - hex editor for editing binary files
* [micro](https://micro-editor.github.io) - modern, intuitive terminal-based text editor
* [neovim-remote](https://github.com/mhinz/neovim-remote) - control nvim externally
* [nvim](https://github.com/neovim/neovim) - ambitious fork of vim
* [vim](https://www.vim.org) - classic modal text editor

### Text filtering
Tools to filter text files for strings or regular expressions
* [ack](https://beyondgrep.com) - code searching tool written Perl
* [bingrep](https://github.com/m4b/bingrep) - grep for binary files
* [cgrep](http://awgn.github.io/cgrep/) - context-aware grep tool
* [grep](https://www.gnu.org/software/grep/) - classic text filtering tool
* [gron](https://github.com/tomnomnom/gron) - grep for JSON
* [peco](https://github.com/peco/peco) - interactive filtering tool
* [percol](https://github.com/mooz/percol) - interactive filtering tool
* [ripgrep](https://github.com/BurntSushi/ripgrep) - fast Rust rewrite of grep
* [ripgrep-all](https://github.com/phiresky/ripgrep-all) - ripgrep with additional features
* [sift](https://github.com/svent/sift) - fast alternative to grep
* [the_silver_searcher](https://github.com/ggreer/the_silver_searcher) - faster alternative to ack

### Text querying
Tools to extract data from text files of various formats
* [csvq](https://github.com/mithrandie/csvq) - SQL-like queries for tabular data
* [dasel](https://github.com/TomWright/dasel) - extract data from JSON, TOML, YAML, XML, CSV
* [dsq](https://github.com/multiprocessio/dsq) - SQL-like queries for tabular data
* [duckdb](https://github.com/duckdb/duckdb) - SQL-like queries for tabular data
* [fq](https://github.com/wader/fq) - jq for binary files
* [go-yq](https://github.com/mikefarah/yq) - query YAML
* [gojq](https://github.com/itchyny/gojq) - go reimplementation of jq
* [htmlq](https://github.com/mgdm/htmlq) - jq for HTML
* [ijq](https://sr.ht/~gpanders/ijq/) - interactive jq
* [jaq](https://github.com/01mf02/jaq) - Go reimplementation of jq
* [jid](https://github.com/simeji/jid) - JSON incremental digger
* [jq](https://jqlang.github.io/jq/) - classic tool for querying JSON
* [jql](https://github.com/yamafaktory/jql) - JSON query 
* [octosql](https://github.com/cube2222/octosql) - SQL-like queries for tabular data 
* [prql-compiler](https://github.com/PRQL/prql) - modern SQL replacement
* [pup](https://github.com/ericchiang/pup) - query HTML
* [xmlto](https://pagure.io/xmlto/) - convert XML files to various formats
* [xq](https://github.com/sibprogrammer/xq) - XML and HTML querying and formatting
* [yj](https://github.com/sclevine/yj) - convert between YAML, TOML, JSON and HCL

### Text selectors
Tools to interactively select line from text input
* [fzf](https://github.com/junegunn/fzf) - fuzzy finder
* [fzy](https://github.com/jhawthorn/fzy) - fuzzy finder
* [heatseeker](https://github.com/rschmitt/heatseeker) - fuzzy finder
* [pick](https://github.com/wong2/pick) - ncurses-based selection list
* [skim](https://github.com/lotabout/skim)

### Trash
Trashing files is a safer, reverseible way to delete files than rm
* [rm-imporved](https://github.com/nivekuil/rip) - safe alternative to rm
* [safe-rm](https://launchpad.net/safe-rm) - safety tool to prevent accidental deletion of files
* [send2trash](https://pypi.org/project/Send2Trash/) - send files to trash
* [trash-cli](https://github.com/andreafrancia/trash-cli) - interface to freedesktop.org trash

### Version control systems (VCS)
Version control systems are used to manage changes to codebases
* [breezy](https://launchpad.net/brz) - Python 3 rewrite of the now unmaintained `bzr` client for Bazaar VCS
* [cvs](https://www.gnu.org/software/trans-coord/manual/cvs/cvs.html) - classic version control system
* [jj](https://github.com/martinvonz/jj) - git-compatible VCS
* [mercurial](https://www.mercurial-scm.org) - classic version control system
* [subversion](https://subversion.apache.org) - classic version control system

### Virtualization
Virtual machines can be used to run other OSes inside a host machine, like Linux inside macOS and Windows.
* [act](https://github.com/nektos/act) - Run GitHub Actions locally
* [colima](https://github.com/abiosoft/colima) - easy Docker container runtimes (runs on lima)
* [lima](https://github.com/lima-vm/lima) - Linux virtual machines for running containers
* [docker](https://www.docker.com) - Container runtime engine
* [docker-buildx](https://github.com/docker/buildx) - Docker CLI plugin for extended build capabilities
* [docker-credential-helper](https://github.com/docker/docker-credential-helpers) - helpers for setting up Docker credentials
* [podman-remote](https://podman.io) - macOS controller for podman container engine