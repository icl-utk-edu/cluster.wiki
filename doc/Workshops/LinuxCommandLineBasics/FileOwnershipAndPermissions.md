
# File Ownership and Permissions #

In UNIX, every file has a corresponding set of _file permissions_ that tell how the file can be used, and a _file owner_ and _group owner_ that also help determine who can do what to the file. You can view these permissions by passing the *-l* flag to the *ls* command:

<pre>
[Newton:login0 ~]$ ls -l ~/scripts
total 2
-rw-r--r--+ 1 gbutler1 math 32 Feb  5 13:38 script2.sh
-rw-r--r--+ 1 gbutler1 math 38 Feb  5 14:05 script3.sh
</pre>

The file type is listed in column 1 of the output from *ls* and permissions are listed following the file type in columns 2-10; this is followed by the number of files in the directory (if the file is a directory), after which we have the file owner, group owner, the time the file was modified, and the file name. For the first entry in the output above corresponding to the file named *script2.sh*, we see that the file owner is a user named *gbutler1* and the group owner is a group named *math*. In the first 10 columns we have *rw-r--r--*, which indicates that the file has read and write permission for user *gbutler1* (columns 2-4), read-only permission for group *math* (columns 5-7), and read-only permission for everyone else (columns 8-10).

File permissions on directories work similarly:

<pre>
[Newton:login0 ~]$ ls -ld ~/scripts
drwxr-xr-x+ 2 gbutler1 math 4 Feb  5 14:05 /home/gbutler1/scripts
</pre>

Since the file in question is a directory, this tells us that user *gbutler1* can see the contents of the directory, add new entries, and enter the directory using the *cd* command, and that members of the *math* group (and everyone else) can only read and enter the directory.

Every user belongs to one or more groups. New users will frequently belong only to one, but you can determine the list of groups to which you or another user belongs using the *groups* command. Groups in UNIX function in two main ways. First, if the group owner on a file is in your groups list, you are allowed to access the file as specified in the group permissions given in columns 5-7 of *ls -l*. Second, you may use the *chgrp* command on your own files to set the group owner to any of your groups. For example, suppose the user *gbutler1* executes the following commands, starting from his home directory:

<pre>
[Newton:login0 ~]$ cd scripts
[Newton:login0 scripts]$ ls -l script2.sh
-rw-r--r--+ 1 gbutler1 math 32 Feb  5 13:38 script2.sh
[Newton:login0 scripts]$ groups gbutler1
gbutler1 : math softadmin newton
[Newton:login0 scripts]$ chgrp softadmin script2.sh
[Newton:login0 scripts]$ ls -l script2.sh
-rw-r--r--+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
</pre>

This tells us that new files created by *gbutler1* belong to the *math* group by default, and that he is allowed to change the group owner on his files to any of the groups in the list *math, newton, softamdin*. Experiment with creating files and manipulating the group owner on a file in your own home directory before continuing.

In order to control how your files can be accessed by you and other users, you can change the permissions on a file using the *chmod* command:

<pre>
[Newton:login0 scripts]$ ls -l script2.sh
-rw-r--r--+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
[Newton:login0 scripts]$ chmod o-rwx script2.sh
[Newton:login0 scripts]$ ls -l script2.sh
-rw-r-----+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
[Newton:login0 scripts]$ chmod g+w script2.sh
[Newton:login0 scripts]$ ls -l script2.sh
-rw-rw----+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
[Newton:login0 scripts]$ cat script2.sh
#!/bin/bash

echo "hello world"
[Newton:login0 scripts]$ ./script2.sh
-bash: ./script2.sh: Permission denied
[Newton:login0 scripts]$ chmod u+x script2.sh
[Newton:login0 scripts]$ ./script2.sh
hello world
[Newton:login0 scripts]$ ls -l script2.sh
-rwxrw----+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
</pre>

In this example, we have first disallowed generic users from accessing the file at all, after which we give members of the *softadmin* group permission to write to the file. We then read the file with *cat* (seeing that it's the file we created before) and then attempt to execute it, which we aren't allowed to do. To fix this, we give the user execute permission. At this point we have created a new executable program file, which when run will execute the commands we have entered inside. We can do the same thing with our other script:

<pre>
[Newton:login0 scripts]$ cd ~
[Newton:login0 ~]$ ls -l ~/scripts
total 3
-rwxrw----+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
-rw-r--r--+ 1 gbutler1 math      38 Feb  5 14:05 script3.sh
[Newton:login0 ~]$ chmod u+x,g+w,o-rwx ~/scripts/script3.sh
[Newton:login0 ~]$ ls -l ~/scripts
total 3
-rwxrw----+ 1 gbutler1 softadmin 32 Feb  5 13:38 script2.sh
-rwxrw----+ 1 gbutler1 math      38 Feb  5 14:05 script3.sh
[Newton:login0 ~]$ scripts/script3.sh
#!/bin/bash

echo "hello world"
</pre>

Note that in this example, we are running the commands in *script3.sh*, which instruct the shell to print the contents of *script2.sh*. Also note that both our scripts being with the line

<pre>
#!/bin/bash
</pre>

This is generally needed so that the operating system knows what to do with an executable file (in this case, we are telling it to use bash to interpret the commands we have typed).


Next Section: ManagingTheShellEnvironment
