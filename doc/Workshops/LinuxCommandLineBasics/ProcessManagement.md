
# Process Management #

Until now, every external command you have executed in your shell has executed in the _foreground_, meaning that the shell suspends execution of itself and passes control to the command until it finishes. It is also possible to run commands in the _background_, meaning that the shell immediately regains control of input, by terminating your command line with an ampersand character. For example, using the *sleep* command, which waits for the number of seconds specified in its first argument and then exits:

<pre>
[Newton:login0 ~]$ sleep 5
[Newton:login0 ~]$ sleep 5 &
[1] 13864
[Newton:login0 ~]$ pwd
/home/gbutler1
[Newton:login0 ~]$ 
[1]+  Done                    sleep 5
</pre>

In the first instance of the *sleep* command, we have to wait 5 seconds for the shell to retake control of the terminal; in the second instance of the command, the shell immediately comes back, allowing us to type another command before *sleep* finishes. Note that when we ran *sleep* in the background, the shell gave us some additional information. The number in square brackets is the number of current background processes spawned by the shell; the longer number following that is the _process ID_ of the newly created background process. Every process on the system has a unique process ID; these are assigned sequentially as new processes are created. One use for the process ID is to get rid of processes that are no longer needed using the *kill* command:

<pre>
[Newton:login0 ~]$ sleep 30 &
[1] 13975
[Newton:login0 ~]$ kill 13975
[1]+  Terminated              sleep 30
</pre>

It is also possible to get a list of processes that belong to you (so you can kill them, among other things) using the *ps* command:

<pre>
[Newton:login0 ~]$ ps
  PID TTY          TIME CMD
13439 pts/5    00:00:00 bash
14521 pts/5    00:00:00 ps
[Newton:login0 ~]$ sleep 60 &
[1] 14522
[Newton:login0 ~]$ sleep 60 &
[2] 14523
[Newton:login0 ~]$ ps
  PID TTY          TIME CMD
13439 pts/5    00:00:00 bash
14522 pts/5    00:00:00 sleep
14523 pts/5    00:00:00 sleep
14524 pts/5    00:00:00 ps
[Newton:login0 ~]$ kill 14523
[2]+  Terminated              sleep 60
[Newton:login0 ~]$ ps
  PID TTY          TIME CMD
13439 pts/5    00:00:00 bash
14522 pts/5    00:00:00 sleep
14526 pts/5    00:00:00 ps
</pre>

Notice how the process list changes as we spawn new processes and then kill them: the *bash* process* and a *ps* process are always running, and there are a variable number of *sleep* processes depending on the most recently issued command. Also note that the process ID for the *ps* command increases each time it is run; this is because each time we type *ps*, a new process is created by the shell to run the *ps* command. If you have more than one copy of bash running, you can determine the process ID of the current shell using the *$$* variable.

Next Section: ReturnCodesAndConditionalExecution

