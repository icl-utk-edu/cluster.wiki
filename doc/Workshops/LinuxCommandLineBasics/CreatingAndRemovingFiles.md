

# Creating and Removing Files #

Most UNIX systems have several editors that allow you create files; commonly installed editors include *vi*, *emacs*, and *nano*. Of these, *nano* is the easiest to learn, so you will probably want to use it as your editor for the rest of this workshop. To start editing a file with *nano*, just type

<pre>
nano filename
</pre>

where _filename_ is the name of the file you want to edit. You can navigate around with the cursor keys to enter text. Once you have created a file with *nano*, you can save it by holding down the control key and pressing "o", then typing the filename and pressing the enter key. After you have done this, you can exit the editor by holding down the control key and pressing "x". You will see additional nano commands at the bottom of the screen. Try running *nano* now to create a file in your home directory that looks like the following, and save it to *script0.sh*. 

<pre>
#!/bin/bash

echo "hello world"
</pre>

You can make a copy of this file using the *cp* command:

<pre>
[Newton:login0 ~]$ cp script0.sh script1.sh
[Newton:login0 ~]$ ls -l *.sh
-rw-r--r--+ 1 gbutler1 math 33 Feb  5 13:07 script0.sh
-rw-r--r--+ 1 gbutler1 math 33 Feb  5 13:12 script1.sh
</pre>

If you edit the new file *script1.sh* with *nano*, you will notice that its contents are identical to the file you already created. If we decide we don't need a file, we can get rid of it using the *rm* command:

<pre>
[Newton:login0 ~]$ rm script0.sh
[Newton:login0 ~]$ ls -l *.sh
-rw-r--r--+ 1 gbutler1 math 33 Feb  5 13:12 script1.sh
</pre>

We can also rename a file using the *mv* command:

<pre>
[Newton:login0 ~]$ mv script1.sh script2.sh
[Newton:login0 ~]$ ls -l *.sh
-rw-r--r--+ 1 gbutler1 math 33 Feb  5 13:12 script2.sh
</pre>

Next Section: ViewingAndSearchingFiles

