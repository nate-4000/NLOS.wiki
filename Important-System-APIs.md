This page is where I will document important parts of NLOS, in order to give a little more insight on how these functions and programs work. This is basically my ranting space on the wiki; beware for longwinded explainations.

# login's `rdexec()`
First up: rdexec, mentioned in [[File System#^29db50]]. This function is used to ensure that nothing fishy goes on when you use the adduser wizard; you can cd to anywhere on the system and it will not care. Lets examine the code, and I will break it down, line by line:
```py
def rdexec(func, args=[]):
    tempdir = os.getcwd()
    global usrs
    os.chdir(trdir)
    func(*args)
    os.chdir(tempdir)
```
The first thing we see here, in line 2, is a storage of the current directory. This is used later for going back to where we were; we don't want to mess up filesys too badly.

The second thing we see here for some reason is an unused variable: `usrs`. I probably left this here for some compatibilty reason... I'm too scared to remove it in fear that it will create more bugs than the OS already has.

The next thing we see is a cd to the true root directory; a cd to where the root of the semi-sandbox actually is in toplevel space.

After that, there is a very confusing bit of code to the newer python users: `func(*args)`. All this does is unpack whatever was in `args` into `func` to be treated as arguments.

Last of all, the temporary directory variable is used as we go boack to where we started, leaving only the trace of whatever `func` did.




