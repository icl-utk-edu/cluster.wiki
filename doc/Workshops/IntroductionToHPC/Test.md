

<a href="./">Back to workshop home</a>

# Example #1: a simple job #

The first example calculation is a simple test job that will request the default allocation of 1 CPU and 2GB of RAM.

All example files for this workshop should be copied to your home directory using the command

<pre>
[Newton:psi00a ~]$ cp -a /lustre/projects/workshop ~/
</pre>

## Getting a job file ##

Change to the directory "~/workshop/test", and view the provided job file "test.sge":

<pre>
[Newton:psi00a test]$ cd ~/workshop/test
[Newton:psi00a test]$ ls
test.sge
[Newton:psi00a test]$ cat test.sge
#$ -N Test
#$ -cwd
#$ -q short*

uname -a
sleep 30
</pre>

## Job file parts: resource requests ##

The format of the job file has two parts.  Lines starting with "#$" indicate resource requests or other options to provide to the Grid Engine.  All other lines are normal shell script lines and describe how the Grid Engine should execute your calculation.  

In this job file, we provide three options:

* "-N Test" gives the job a name.  We prefer to use upper-case for the name because this makes our log files easier to remove later.
* "-cwd" tells the Grid Engine to execute the job from the current directory (~/workshop/test)
* "-q short*" tells the Grid Engine what queue in which to execute the job

A "queue" in the Grid Engine is a group of machines that provide a resource.  On Newton, the queues are named according to how much job execution time (wallclock run time) they provide to each job.  When you request a queue by name, you are implicitly tell the Grid Engine how long you expect the calculation to take.  In this example, we request the short* queue which provides a maximum runtime of 2 hours per job.  The medium* queues provide 24 hours of runtime, and the long* queues provide unlimited runtime.  

The choice of queue is very important because it also determines how many CPUs and RAM you can use at a single time.  For example, you may have a limit of 256 CPUs in the short* queues and a limit of 128 CPUs in the medium* queues.  The long* queues have generally lower limits and are reserved for "priority" research groups only (groups who own part of the cluster). *If a job goes over the runtime limit of its queue, it will be automatically killed by the Grid Engine.* So choose wisely.

## Job file parts: shell script ##

The last two lines of this job file are the shell script lines that will be execute by the Grid Engine to start your calculation.  In this case, it will run the "uname" command to print out some information about the compute node the job runs on.  It will then run the "sleep" command to artificially make the calculation take a bit longer.

## Submitting the job ##

Once we have a good job file, we submit it to the Grid Engine using the "qsub" command.  This is the command that interprets all job file options, so you can read about the allowed options by using "man qsub".  

<pre>
[Newton:psi00a test]$ qsub test.sge
Your job 7302239 ("Test") has been submitted
</pre>

If the job was accepted, it will return a unique job ID number which you can later to to identify the job. If the system does not accept the job, it means that you requested something that was impossible (e.g. too many CPUs).

## Monitoring the job ##

After the job is submitted, it will start off in the "queued and waiting" state and later change to the "running" state once sufficient resource become available.  You can monitory the status of the job using the "qstat" command:

<pre>
[Newton:psi00a test]$ qstat
job-ID  prior  name   user       state submit/start at     queue    slots ja-task-ID
------------------------------------------------------------------------------------
7302239 0.0000 Test   gragghia   qw    09/12/2012 15:11:54            1
</pre>

Here, the job is in "qw" (queued and waiting) state. If we continue to run qstat, we will eventually see it transition to the running state:

<pre>
[Newton:psi00a test]$ qstat
job-ID  prior  name   user       state submit/start at     queue                 slots ja-task-ID
-------------------------------------------------------------------------------------------------
7302239 53.230 Test   gragghia   r     09/12/2012 15:19:09 short_chi@chi05.local    1
</pre>

When in running state, the "queue" field is updated to include the full queue name (no wildcards) and name of the compute node that the job is using (after the @ sign).  When the job finishes running, is will be automatically removed from the system and the qstat command will return no output (no jobs).

## Getting output ##

As the job runs, it is free to write output to any storage areas that you have access to on the cluster.  The Grid Engine will also capture the STDOUT and STDERR streams from your job an put them into two log files in the current working directory.  The names for these log files take the format <jobname>.<e|o><jobnumber>.  Here are the log files for my example:

<pre>
[Newton:psi00a test]$ ls -l
total 4
-rw-r--r--+ 1 gragghia admin   0 Sep 12 15:09 Test.e7302239
-rw-r--r--+ 1 gragghia admin 189 Sep 12 15:09 Test.o7302239
-rw-r--r--+ 1 gragghia admin  52 Feb 27  2012 test.sge
</pre>

The file Test.e7302239 (standard error) has zero size, so I know that there were no error messages during the job.  Here are the contents of the output log:

<pre>
Warning: no access to tty (Bad file descriptor).
Thus no job control in this shell.
Linux chi05 2.6.18-194.17.1.el5 SMP Wed Sep 29 12:09:22 EDT 2010 x86_64 x86_64 x86_64 GNU/Linux
</pre>

The first two lines are normal and expected warnings that indicate that the job was executed as a batch job (no tty or console was available for interactive input during the job).  This means that you cannot execute command that require interactive input (like inputting a password).  The third line of output was printed from the "uname" command in our job file shell script.  It shows that the job executed on the compute node named chi05.  Note that this is consistent with the queue name that was returned by the qstat command while the job was running.


<a href="Array">Next section: Example #2</a>