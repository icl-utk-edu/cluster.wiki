
# Return Codes and Conditional Execution #

When a process exits, it sends an integer value back to the parent process called a _return code_. The return code of the most recently completed foreground process is available using the *$?* variable. Generally, a return code of *0* indicates success, and anything else indicates failure, with the exact value depending on the particular manner in which failure was achieved. For example, we can try viewing files with cat, and then checking the return code:

<pre>
[Newton:login0 ~]$ cat ~/scripts/script2.sh
#!/bin/bash

echo "hello world"
[Newton:login0 ~]$ echo $?
0
[Newton:login0 ~]$ cat /nonfile
cat: /nonfile: No such file or directory
[Newton:login0 ~]$ echo $?
1
[Newton:login0 ~]$ cat /etc/shadow
cat: /etc/shadow: Permission denied
[Newton:login0 ~]$ echo $?
1
</pre>

Return codes are useful in a variety of ways, with possibly the most accessible of these uses being conditional execution using the *&&* and *||* operators. The first of these conditionally executes the command to the right if the command to the left completes successfully; the second is similar but works for failure:

<pre>
[Newton:login0 ~]$ cat ~/scripts/script2.sh && echo success
#!/bin/bash

echo "hello world"
success
[Newton:login0 ~]$ cat /etc/shadow || echo failure
cat: /etc/shadow: Permission denied
failure
</pre>


Next Section: SavingAndProcessingOutputFromCommands
