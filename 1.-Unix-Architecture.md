Unix Archirecture

![](http://www.tutorialspoint.com/unix/images/unix_architecture.jpg)

The main concept that unites all versions of UNIX is the following four basic

1.**Kernel**: The kernel is the heart of the operating system. It interacts with hardware and most of the tasks like memory management, tash scheduling and file management.

2.**Shell** : is a user program or it's environment provided for user interaction. Shell is an command language interpreter that executes commands read from the standard input device (keyboard) or from a file.

|**Shell Name**                | **Developed by**| **Where** | **Remark**|
------------------------------ -------------- -------- -----------------------------------------------------
|BASH ( Bourne-Again SHell )  | Brian Fox and Chet Ramey |Free Software Foundation | Most common shell in Linux. It's Freeware shell.
|CSH (C SHell)                | Bill Joy                 |University of California (For BSD)|The C shell's syntax and usage are very similar to
the C programming language.
|KSH (Korn SHell)             | David Korn               |AT & T Bell Labs
TCSH                          | See the man page         |                |TCSH is an enhanced but completely compatible version of the Berkeley UNIX C shell (CSH).
                                Type $ man tcsh          |
-----------------------------------------------------------------------------------------------------------

_**Tip**_ :To find all available shells in your system type following command:
**$ cat /etc/shells**

**Note** that each shell does the same job, but each understand a different command syntax and provides different built-in functions