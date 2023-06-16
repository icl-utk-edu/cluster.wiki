
# Saving and Processing Output from Commands #

Many UNIX commands send output to the screen by default; frequently you will want to save the output to a file and/or use it as input to another program. You can tell the shell to have a command get its input from a file using the *<* operator, and to send its output to a file using the *>* operator:

<pre>
[Newton:login0 ~]$ echo testing... > out1
[Newton:login0 ~]$ cat out1
testing...
[Newton:login0 ~]$ bash < ~/scripts/script2.sh
hello world
[Newton:login0 ~]$ cat /etc/shadow > out2
cat: /etc/shadow: Permission denied
[Newton:login0 ~]$ cat out2
</pre>

Here we have stored the output from the echo command into a file called *out1*, viewed the contents of that file with *cat*, then run a new copy of bash with the file *~/scripts/script2.sh* as its input. The final *cat* command attempts to view the */etc/shadow* command again, this time saving the results to the file *out2*. Note that the error message still goes to the screen, and the file *out2* is empty. This happens because error messages are not considered output in UNIX. If you want to save error messages, you can do so using the *2>* operator or by merging error messages into the output with the *2>&1* operator:

<pre>
[Newton:login0 ~]$ cat /etc/shadow 2> out3
[Newton:login0 ~]$ cat out3
cat: /etc/shadow: Permission denied
[Newton:login0 ~]$ cat /etc/shadow > out4 2>&1
[Newton:login0 ~]$ cat out4
cat: /etc/shadow: Permission denied
</pre>

Another option for handling the output from a command is to use the _pipe_ operator *|*, which takes the output from the command on the left of the pipe and connects it to the input of the command on the right. A couple of common uses for this are paging and filtering output with *grep*. A _pager_ is a command that displays the output from a command one screen at a time. This is useful, for example, if you want to view the contents of a directory that has too many files for you to see all at once. Try running:

<pre>
ls -l /usr/bin | less
</pre>

This takes the output of the *ls* listing and sends it to the pager command, *less*, thus allowing you to scroll through the output at your leisure. You can interact with the pager by pressing the space bar to move forward one page, the 'b' key to move back a page, the arrow keys to move up or down one line at a time, and by pressing 'q' to quit. We have already seen how to use *grep* to search the contents of files; when connected to a pipe it can also be used to filter the output of another command. For example:

<pre>
[Newton:login0 ~]$ ls -l /usr/bin | grep text
-rwxr-xr-x+ 1 root root       13824 Jan 20  2009 eu-findtextrel
lrwxrwxrwx  1 root root          17 Jul 28  2011 gettext -> ../../bin/gettext
-rwxr-xr-x+ 1 root root        4157 Mar 24  2007 gettext.sh
-rwxr-xr-x+ 1 root root        5398 Mar 24  2009 glib-gettextize
lrwxrwxrwx  1 root root           5 Jul 28  2011 gnome-text-editor -> gedit
-rwxr-xr-x+ 1 root root        4830 May  7  2010 mktextfm
-rwxr-xr-x+ 1 root root       11624 Apr  5  2007 ngettext
-rwxr-xr-x+ 1 root root       10880 Sep  3  2009 pbmtext
-rwxr-xr-x+ 1 root root        9592 Sep  3  2009 pbmtextps
-rwxr-xr-x+ 1 root root       16720 Oct  7  2010 pdftotext
-rwxr-xr-x+ 1 root root       19040 Sep  3  2009 pgmtexture
-rwxr-xr-x+ 1 root root        7792 Jun  7  2010 pod2text
-rwxr-xr-x+ 1 root root      435552 Apr  5  2007 xgettext
</pre>

This gives us a list of all the files in the */usr/bin* directory containing *text* somewhere in the name. Other common commands on the receiving end of pipes that you can experiment with include *wc*, *head*, *tail*, and for ambitious readers, *sed* and *awk*.

<a href="./">Back to Workshop Home Page</a>
