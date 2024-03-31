## Why manipulate text in the shell?
In data science, manipulating text files is a very frequent task that many beginners will attempt to do with a language like Python or R.  While most modern general purpose and scientific programming languages have excellent libraries for text manipulation, it is often faster and less memory intensive to do these manipulations from the shell with specialized programs.  This is consistent with the general Unix philosophy of "do one thing and do it well". This guide will demonstrate how to do some of the most basic text manipulation tasks from the shell.

## Outputs and inputs
In UNIX shells, all processes return several outputs and many accept input as well.  If not directed elsewhere, these outputs are simply printed to the screen for the user to see.  The "standard output" is normally the result of a successfully executed command, while the "standard error" is normally the output of a failed command, although not all programs follow this distinction consistently.  Most of the time, you will only be interested in redirecting standard output.  To redirect standard output to another process, use a **pipe**:
```
COMMAND1 | COMMAND2
```
Pipes are one of the most fundamental and powerful concepts in UNIX shells because they allow you string to together multiple simpler commands to do something more complex, without having to save the output to a file at each step.  In order for a pipe to function, the command receiving the standard output must accept "standard input". Not all commands support standard input - in some cases the command will only accept a file path as an argument, from which it will read its input.

Depending on your goals, the final output of the manipulations you wish to do may be something you need to simply print to your screen.  However, there are many uses cases where you do wish to save the standard output of a command to a file:
```
COMMAND1 > FILE1
```
You may also have an existing file that want to append output to:
```
COMMAND >> FILE1
```
Note that if you try to append to a file which does not exist, it is automatically created the first time, so you don't need to worry about checking for the existence of the file.

You can choose to redirect the standard error to a file instead of standard output:
```
COMMAND 2> FILE1
```
Or you can combine standard error with standard output and send both
```
COMMAND 2>&1 > FILE1
```
This approach also works for sending standard error to pipes:
```
COMMAND1 2>&1 | COMMAND2
```

You can also redirect an existing file into the standard input of a command:
```
COMMAND < FILE1
```
The `cat` command can be used send the contents of any file to standard output printed to the screen:
```
cat FILE1
```
or to a pipe, but note that this is just a more verbose of using `<` to redirect the file without `cat`:
```
cat FILE1 | COMMAND1
```
If the file you want to view is too long to fit on your screen, you can use a "pager" like `less` to view it, which allows you to scroll through the with `vim`-style movement keys (see the [Movement](https://github.com/danielnachun/dotfiles/wiki/Neovim#movement) section of Neovim page in the wiki for details). 
```
less -S FILE1
```
You usually want to use the `-S` argument with `less` because it does not wrap long lines - instead you can scroll horizontally to view them.

Some of the tools in the [Pagers and viewers](https://github.com/danielnachun/dotfiles/wiki/Application-Directory#pagersviewers) section of this wiki can also view files with colorization or nice formatting for specific file types.

The `head` and `tail` commands allow to send only the beginning or end of a file to standard output:
```
head FILE1
tail FILE1
```
You can use the `-n` argument to change the number lines from the default of 10:
```
head -n 5 FILE1
tail -n 5 FILE1
```
To remove the first N lines of a file, you can use `tail` with the `-n` argument with `+` in front of the number of lines:
```
tail -n +5 FILE1
```
and with `head` you can remove the list N lines:
```
head -n +5 FILE1
```
## Replacing/substituting test
One of the most common text manipulations is to replace a specific string of text with another (which may be nothing if you want to remove it).  There are several tools available in UNIX shells for this purpose.

### tr
The `tr` command replaces (**tr**anslates) a single character to another character:
```
tr 'a' 'b' < FILE1
```
This character can be a whitespace character like `\t` or `\n`
```
echo ${PATH} | tr ':' '\n'
```
You can also delete a character:
```
tr -d 'a' < FILE1
```
You can squeeze repeated characters into one with the `-s` argument:
```
tr -s ' ' < FILE1
```
This is especially useful for tabular files that have been "pretty printed" with an inconsistent number of spaces between each column!
### sed
`sed` is a **s**tream **ed**itor designed to allow more complex replacements of text than `tr`.  Sed can use regular expression for matching the string of characters to replace - see the section of 