This page contains the explanation for each file and directory in the NLOS system, in hierarchical order.

# `/`
The top of NLOS's semi-sandbox. Using `cd ..` will break immersion here, but a small price to pay for a filesystem.
## `/sys/`
`/sys/` is the system directory of NLOS, synonymous with Linux's `/sys/`. No file operations are allowed here by normal means, no matter how root you are.
### `/sys/main.py`
The main NLOS kernal. Must be run from its parent dir for some weird reason.
### `/sys/login.py`
The login handler. Just handles logins, plus some hacky stuff for executing functions from the rootdirectory, using `rdexec()`. Expect a wiki page specifically for this file later. ^29db50
### `/sys/filesys.py`
The filesystem babysitter. Gives info from the toplevel down to NLOS.
### `/sys/editor.py`
The [`edit`](Programs#edit) command real file location. Just a single file, and not very good-looking.
### `/sys/gas.py`
The GaS file. Stands for Get and Store. Was once directly embedded into the login handler, then moved out as the `.json` files started to become more important.
### `/sys/shell.py`
The system shell. Opened with `open()`, needs a user as argument. See [[Programs]] for more info.
### `/sys/runprg.py`
The [`run`](Programs#run) commands real file location. Magic and python heresy happen here.
### `/sys/runbas.py`
The file to run [[NBasic]] programs.
### `/sys/man.py`
The [`man`](Programs#man) commands real file location. Uses some dictionary manipulation, a list of valid keys, and some `json`'ing to deliver you your manpage.
### `/sys/man.json`
The JSON file storing all your loyal manpages. Mess with this and `man` will cry.
### `/sys/names.json`
The JSON file storing all the translations for your system. Mess with this and your system won't even start.
### `/sys/rtc.json`
The JSON file storing response codes. Mess with this and either programs won't run or all response codes become invalid.
### `/sys/shadow.json`
The JSON file storing encrypted passwords. Mess with this and either no one can sign in, or the system crashes on boot.
## `/bin/`
The bin of the system. Things go here.
### `/bin/progs/`
Where programs go. File operations are allowed here, but there's nothing important really. 
If you want to add your own program, just follow [[Creating a program]].
## `/run.bat`
The Windows kernal executor.
## `/run.sh`
The Linux kernal executor. Will need to be chmodded to a +x before running.