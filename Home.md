## What is Unix?
* UNIX&trade; vs Unix
* Unix is a family of operating systems that derive from AT&T UNIX
* multi-user
* multi-tasking
* multi-platform (portability was part of the design)

![unix history](https://github.com/ra359/unix/blob/main/unix_history.png)
* Unix is important, ubiquitous
* today unix is used for everything from small embedded systems to big servers
  * Alexa use Fire OS which is based on Android which is a Linux o/s
  * Google/Facebook/Amazon/Netflix would not have been possible w/o Linux/BSD

## 3 components
* kernel
* shell
* programs

## Kernel
* central hub of the o/s
* allocates CPU time and memory to programs
* handles files and responds to system calls made by programs

## Shell
* the interface between the user and the kernel
* when a user logs in, the login program checks the username and password and then starts another program called the <i>shell</i>
* the shell is a Command Line Interpreter (CLI)
  * it interprets the commands the user types in and arranges for them to be carried out
  * the commands a user types in are actually compiled programs (mostly), some are shell <i>built-ins</i>
  * most users today use the bash shell but there are others:
    * Bourne shell (sh, written by Stephen Bourne at Bell Labs)
    * Z-shell (zsh)
    * C-shell (csh)
    * Korn shell (ksh)
    * Bash shell (Bourne Again SHell)

## The Unix Philosophy
*  make each program do one thing well
* reusable tools
* 1 tool = 1 function
* output of any program can be used as the input of another
* combine simple tools to perform complex tasks
* prototyping mentality - get something small up and running quickly and modify it incrementally as needed, re-write in a "real" language if needed
* terse commands to reduce typing and screen output - text based!
* hardware independent (written in C rather than a specific assembly lang)
* porting can be a simple as re-compiling on the new system
* rich set of tools
* distributed processing/multi-tasking (opposite of containers)
* like most OSS, you can trace much every tool/utility to an individual or group of programmers (Ruby for example)

## Example commands executed from the shell
* `cat file.txt`
* `ping google.com`

## The Unix Filesystem
* single tree starting at "root"
* everything in unix is a file (text, binary, directories/folders, devices,...)
* additional storage is mounted below "/"
* list files with shell command `ls`

![file perms](https://github.com/ra359/unix/blob/main/file-permissions.png)

* owner/group
  * all files have read/write/execute permissions for user/group/other

### Filesystem layout

![unix filesystem](https://git.yale.edu/Library-ESS/interns/blob/master/unix-filesystem.png)

### Navigating the filesystem
* `cd` change directory
  * `cd` by itself will return you to your home directory
* `mkdir` make directory
* `rmdir` remove directory
* `cp f1 f2` copy file
* `mv f1 f2` move file
* `rm f1` remove/delete file

### Notes
* `~` is short for "home directory"
  * ex) `cp /tmp/somefile ~` will copy the file to your home directory

***
