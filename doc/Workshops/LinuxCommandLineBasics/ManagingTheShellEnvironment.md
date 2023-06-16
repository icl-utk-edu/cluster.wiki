
# Managing the Shell Environment #

UNIX uses _environment variables_ to help control the behavior of various programs, including the shell. A process's _working environment_ consists of the entire list of environment variables maintained for the process by the operating system. You can get the complete list of environment variables for your shell using the *env* command, and you can get use value of individual environment variables by entering a dollar sign followed by the variable name. One important environment variable is the PATH variable, which tells the shell where to look for the files that implement commands:

<pre>
[Newton:login0 ~]$ echo $PATH
/opt/sge/bin/lx24-amd64:/opt/sge/bin/lx24-amd64:/usr/lib64/qt-3.3/bin:/data/apps/site_utilities:/data/apps/openmpi/1.4.3-intel-psm/bin:/data/apps/MATLAB/R2010a/bin:/data/apps/intel/2011.5.220/composerxe-2011.5.220/bin/intel64:/data/apps/intel/2011.5.220/composerxe-2011.5.220/mpirt/bin/intel64:/usr/kerberos/bin:/usr/local/bin:/bin:/usr/bin
</pre>

The value of the PATH variable is a list is separated by *:* characters, so this tells us that when we type the name of an external command such as *ls*, the shell must be looking in one of the following directories for a file named *ls* that implements the command:

<pre>
/opt/sge/bin/lx24-amd64
/opt/sge/bin/lx24-amd64
/usr/lib64/qt-3.3/bin
/data/apps/site_utilities
/data/apps/openmpi/1.4.3-intel-psm/bin
/data/apps/MATLAB/R2010a/bin
/data/apps/intel/2011.5.220/composerxe-2011.5.220/bin/intel64
/data/apps/intel/2011.5.220/composerxe-2011.5.220/mpirt/bin/intel64
/usr/kerberos/bin
/usr/local/bin
/bin
/usr/bin
</pre>

Of course, we saw earlier that the executable for the *ls* command is actually located in the */bin* directory. Since we have created a couple of executable files in our *~/scripts* directory that we might wish to make available as commands to the shell, we can add this directory to the PATH variable to make those commands available without having to specify their location:

<pre>
[Newton:login0 ~]$ script2.sh
bash: script2.sh: command not found
[Newton:login0 ~]$ PATH*$PATH:~/scripts
[Newton:login0 ~]$ script2.sh
hello world
</pre>

Note that if we set or modify an environment variable in the shell, that new environment variable will be available in all _child processes_ of the shell, i.e. all commands run by the shell, any processes those commands create, and so on. If you ran the *env* command earlier, you may have noticed that the list of environment variables was quite long and included several values that you did not set yourself; the explanation for this is that the operating system process that created your shell had already set many of those variables for you. Note that this means that if you login to Newton later on and start a new shell, any changes to your environment will be reset. If you want to make sure an environment variable is always set a certain way every time you login, for example if you always want your *~/scripts* directory to be in your *PATH*, you can accomplish this by editing the *.bashrc* file in your home directory.

Other useful environment variables include USER, which tells you who you are, and PWD, which contains the current working directory.

Next Section: ProcessManagement
