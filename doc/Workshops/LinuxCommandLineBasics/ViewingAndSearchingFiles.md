

# Viewing and Searching Files #

Make a new file called *script3.sh* with *nano* that contains the following:

<pre>
#!/bin/bash

cat ~/scripts/script2.sh
</pre>

You can print the contents of the files we have created to the screen using the *cat* command:

<pre>
[Newton:login0 ~]$ cat script2.sh script3.sh
#!/bin/bash

echo "hello world"
#!/bin/bash

cat ~/scripts/script2.sh
</pre>

(Note that *cat* stands for concatenate, since we may specify multiple file arguments if we want to concatenate them, i.e. display them one after the other.) If we want to remember which of these two script files contained the *echo* command without having to manually view them, we can use the *grep* command:

<pre>
[Newton:login0 ~]$ grep echo *.sh
script2.sh:echo "hello world"
</pre>

This tells us that the file with the *echo* command was *script2.sh*. Now let's organize our files by moving them into a new directory:

<pre>
[Newton:login0 ~]$ mkdir scripts
[Newton:login0 ~]$ mv *.sh scripts
[Newton:login0 ~]$ ls *.sh
ls: *.sh: No such file or directory
[Newton:login0 ~]$ ls scripts
script2.sh  script3.sh
</pre>

Note that the *mv* command, which is used to move files, is also used to put them in a new directory. If we forgot where we stored the scripts later on, we could find them using the *find* command:

<pre>
[Newton:login0 ~]$ find ~ -name script2.sh
/home/gbutler1/scripts/script2.sh
</pre>

In addition to copying files, we can make _symbolic links_ to them, which are analogous to shortcuts in Windows:

<pre>
[Newton:login0 ~]$ ln -s scripts/script2.sh script2.sh
[Newton:login0 ~]$ ls -l script2.sh
lrwxrwxrwx 1 gbutler1 math 18 Feb  5 22:10 script2.sh -> scripts/script2.sh
[Newton:login0 ~]$ cat script2.sh
#!/bin/bash

echo "hello world"
[Newton:login0 ~]$ cat scripts/script2.sh
#!/bin/bash

echo "hello world"
</pre>

Any time we change the contents of *~/scripts/script2.sh*, these changes will automatically be evident in the symbolic link file *~/script2.sh* that points to it, and if the original file is removed, then the contents will no longer be available via the symbolic link. Let's go ahead and delete the symbolic link so we don't accidentally confuse it with the real file:

<pre>
rm ~/script2.sh
</pre>


Next Section: FileOwnershipAndPermissions
