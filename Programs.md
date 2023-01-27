# Introduction
Programs, or commands, are builtin operations that the system can execute.
When a command is executed, it is run through an if/else hell, until the command is valid.

# Programs
## `edit`
### Syntax:
`edit <filename>`
### Usage:
Edit, when specified with a file name that exists, will attempt to write and edit the file specified.  
There are a few QoL commands for making editing easier without accidents:  
* `:u`: rereads the file and reprints it.  
* `:r`: replaces a line in the file.  
* `:e`: exits the program and saves the file.
## `run`
### Syntax:
`run <filename>`
### Usage:
Runs a given program, as long as it is a valid program that NLOS can work with, and that program exists in the current directory.  
Supported files:
* `.py`
* `.pyc`
## `man`
### Syntax:
`man <commandname>`
### Usage:
Prints the manpage for the given command, out of [`/sys/man.json`](File%20System#/sys/man.json). The `man.json` file contains all manpages, in a mostly human readable format.