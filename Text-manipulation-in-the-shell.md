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

