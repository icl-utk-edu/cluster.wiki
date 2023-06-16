
# Navigating Directory Structure #

If you are used to using Microsoft Windows, you will already be familiar with the concept of files and folders: files consist of either text, data, or executable programs, and folders are used to organize files in a hierarchical structure. This file/directory hierarchy can be visualized as a tree since every file or folder is contained in another folder, all the way up to the folder at the "root" of the tree, which in Windows is a drive letter such as *C:\*. The organization of the UNIX file system is very similar, except that folders are called directories and the top of the tree is called the root directory and denoted by */*. The shell has a _current working directory_ which represents your current location in the file system. You can navigate around the file system tree using the *pwd* and *cd* commands; *pwd* prints your current working directory, and *cd* changes it. Try entering the following sequence of commands:

<pre>
[Newton:login0 ~]$ cd /
[Newton:login0 /]$ pwd
/
[Newton:login0 /]$ cd /bin
[Newton:login0 bin]$ pwd
/bin
[Newton:login0 bin]$ cd /usr/bin
[Newton:login0 bin]$ pwd
/usr/bin
[Newton:login0 bin]$ cd /etc
[Newton:login0 init.d]$ pwd
/etc
[Newton:login0 init.d]$ cd
[Newton:login0 ~]$ pwd
/home/username
</pre>

Note that as you move around the directory tree, your command prompt changes to indicate the last component of the directory name, and that in the last line of output _username_ will be replaced by your actual username. This directory is called your _home directory_, and is both the default starting directory for new login sessions as well as where you should store most of your files as a new user on the system. It is also possible to access your home directory using the directory name *~*. Other special directory names you should be aware of are *.* and *..*, which refer to the current working directory and the parent directory (i.e. the directory one level up), respectively.

If you wish to make or remove new directories to help you organize your files, you can do so with the *mkdir* and *rmdir* commands:

<pre>
[Newton:login0 ~]$ cd ~
[Newton:login0 ~]$ mkdir myprogram
[Newton:login0 ~]$ cd myprogram/
[Newton:login0 myprogram]$ mkdir src
[Newton:login0 myprogram]$ mkdir bin
[Newton:login0 myprogram]$ mkdir doc
[Newton:login0 myprogram]$ ls
bin  doc  src
[Newton:login0 myprogram]$ mkdir whoops
[Newton:login0 myprogram]$ ls
bin  doc  src  whoops
[Newton:login0 myprogram]$ rmdir whoops
[Newton:login0 myprogram]$ ls
bin  doc  src
[Newton:login0 myprogram]$ cd ~
[Newton:login0 ~]$ ls myprogram/
bin  doc  src
</pre>


Next Section: CreatingAndRemovingFiles

