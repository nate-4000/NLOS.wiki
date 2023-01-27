If you haven't read the manpage for `programs` yet, you probably went here to take a look at how to create a program.

## Making the basic structure
The main function of a program in NLOS is `nlosrun()`, with no arguments. The variables inside the function are sandboxed, meaning the only way your program can talk to other programs, is through a file. Editing programs is easy, you just use `edit`, and specify a filename. Make note that all programs have `.py` file extensions. If you do not like this, go complain to the Python devs.
If you do not know how to use the `edit` command, please go see [`edit`](Programs#edit)

Programs should have this structure:
```py
def nlosrun():
	try:
	    # program goes here
	    return 0
    except:
	    return 1

if __name__ == "__main__":
    print("This file is not meant to be run by Python.\nPlease install or open in NLOS to run this application.")
```
But if you want to be lazy, this works too:
```py
def nlosrun():
    # program goes here
```
But if this is used, a warning will be raised saying that the program did not return a response code.
Please do not attempt to mess with the system files. The OS will cry.

## Response codes
Programs can return an integer response code, between 0 and 255.
The integer is formatted as hexadecimal to the user for no reason.
The proposed table of response codes at the time of writing is:

|response|number|hex|implemented|
|---|---|---|---|
|`ok`|`0`|`0`|yes|
|`fail`|`1`|`1`|yes|
|`interrupted`|`254`|`FE`|no|
|`panic`|`255`|`FF`|yes|

Interrupted should be returned when `KeyboardInterrupt` is raised.
Panic should only be returned if something goes horribly wrong.