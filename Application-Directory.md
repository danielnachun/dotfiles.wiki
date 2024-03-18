## Overview
This configuration installs a large number of useful programs to provide a complete development environment with minimal effort.  This page will provide an overview of the programs installed by default to make it easier to know what each program is for.

## Archve managers
Tools for compressing and decompressing files in various formats
* atool - "universal" tool for working with files in many formats - does not implement any compression routines itself, so underlying tools must be installed

## History managers
Tools to manage shell history
* atuin - sync history across multiple machines

## Build tools
* autoconf - generate `configure` script from `configure.ac` - part of autotools
* autogen
* automake - generate `Makefile.in` template from `Makefile.am`

## Code formatters
Tools to automatically format code following specific language standards
* autopep8 - automatically format Python code to follow PEP 8 style guide

## Language servers
Language servers are a relatively new class of tools that implement the Language Server Protocol for providing completion and linting suggestions to text editors and IDEs.
* autotools-language-server - Autotools files (configure.ac, Makefile.am etc.)
* awk-language-server - Awk scripts
* azure-pipelines-language-server - Azure pipelines YAML files
* bash-language-server - Bash scripts
* 

## Linters
Linters make suggested changes to code based on style and best practices guidelines
* bandit - Identifies common security issues in Python code
* 

## Scripting languages
Scripting languages generally refer to languages which are interpreted rather than compiled.  They are designed for interactivity and ease of use at the expense of slower performance and often less type safety.
* awk

## File browsers
* as-tree - print list of paths as a tree
* felix
* joshuto
* nnn
* ranger

## Shells
A shell is an interactive environment in which the user can call other executables, in some cases piping together the output of one tool to the input of another, or saving the output to a file
* bash - The default shell on many Linux distributions and formerly macOS - this just provides the latest version in case the host copy is too old
* elvish
* fish - A "friendly interactive shell" with many nice features that is less compatible with bash
* nushell
* oil
* pwsh (Powershell) - The new shell for Windows (yes it does run on Linux and macOS now)
* zsh - The default shell for this configuration and the default on macOS

## Text editors
* amp
* emacs
* nvim
* vim

## Text filtering
* ack
* grep
* ripgrep
* the_silver_searcher

## Stream editors

## Pagers
* bat - Rust rewrite of cat
* cat (in coreutils) - classic pager

## Parsers
* alex - Parser written and used by Haskell

## REPL
* ammonite - Scala REPL

## Logging tools
* angle-grinder - manipulate log files
* bartib - log run time of commands

## Calculators

## Downloaders
* aria2 - parallel download tool
* curl - classic tool for downloading files
* pget - go rewrite of wget
* wget - simple download tool