If you haven't read the manpage for `programs` yet, you probably went here to take a look at how to create a program.

## Making the basic structure
The main function of a program in NLOS is `nlosrun()`, with no arguments. The variables inside the function are sandboxed, meaning the only way your program can talk to other programs, is through a file. Editing programs is easy, you just use `edit`, and specify a filename. Make note that all programs have `.py` file extensions. If you do not like this, go complain to the Python devs.
If you do not know how to use the `edit` command, please go see [`edit`](Programs#edit)

Programs should have this structure:
```py
def nlosrun():
    # program goes here

if __name__ == "__main__":
    print("This file is not meant to be run by Python.\nPlease install or open in NLOS to run this application.")
```
But if you want to be lazy, this works too:
```py
def nlosrun():
    # program goes here
```
Please do not attempt to mess with the system files. The OS will cry.

Programs will soon be capable of returning an integer response code.
The proposed table of response codes at the time of writing is:

|response|number|
|---|---|
|`ok`|`0`|
|`fail`|`1`|
|`panic`|`255`|

Panic should only be called if and only if there is an `ValueError`, specifically `I/O operation on closed file.` Once this error is raised, the program should exit immediately, returning 255, and unloading itself.