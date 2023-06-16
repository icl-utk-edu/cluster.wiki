
# Overview of the Linux Command Line Interface #

When you login to a UNIX system you will be presented with a command prompt. For new users on Newton, the prompt should look something like:

<pre>[Newton:login0 ~]$</pre>

(Note that some parts of this prompt may differ slightly as explained in detail below). The command prompt is your interface into a special program called the shell, which allows you to run other programs on the system. When you type something into the shell, it does the following:

   1.  Divides what you typed into the command and its arguments. Generally, the first word you type is the command, and everything else is considered an argument, which gives the command additional details as to how it should operate.
   1.  Checks whether the command is something the shell itself recognizes as a built-in command, in which case the shell immediately executes the command.
   1.  Failing that, tries to find a program implementing the command elsewhere on the system, in which case it loads the program into memory, sends the program the argument list, passes control to the program, and then waits for the program to finish.
   1.  Failing both of the above, tells the user that the command cannot be found.

An easy example of a built-in command you should learn is *echo*, which prints its list of arguments.

<pre>
[Newton:login0 ~]$ echo hello there
hello there
</pre>

In the example above; *echo* is the command and *hello there* are the arguments. Another useful built-in command is *history*, which tells you what commands you have entered previously.

An example of an external command you will use frequently is *ls*, which shows the contents of a directory:

<pre>
[Newton:login0 ~]$ ls /etc/fonts
conf.avail  conf.d  fonts.conf  fonts.dtd
</pre>

In this case the command is *ls*, which lists the contents of a directory, and the argument is */etc/fonts*, which is the name of the directory we want to list. The reason *ls* is called an _external_ command is because there is a file, separate from the shell itself, that implements the command. In the case of *ls*, this file is */bin/ls*.

To see what happens when you enter the name of a nonexistent command, try pounding your keyboard with your fist a few times and then hitting enter:

<pre>
[Newton:login0 ~]$ cvsdbvrfgt
bash: cvsdbvrfgt: command not found
</pre>

There are a couple of conventions regarding the input to and output from commands you should familiarize yourself with before continuing. First, note that some commands are available both built-in and externally; in this case the shell will always select the built-in command. Next, arguments starting with a dash are typically called _flags_ or _switches_ and control the overall behavior of the program. Sometimes flags/switches will require their own arguments, in which case the behavior depends on the command in question. Other arguments are usually (but not always) the names of files on which the command should operate. Additionally, you should also be aware that UNIX commands frequently give no output when they execute successfully. Finally, if you want to know more about how to use a specific command, you can use the *man* (manual) command to learn more about it:

<pre>
[Newton:login 0 ~]$ man ls
</pre>

Next Section: NavigatingDirectoryStructure

