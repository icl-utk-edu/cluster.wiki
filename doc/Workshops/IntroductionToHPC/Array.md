

<a href="./">Back to workshop home</a>

# Calculation #2: simple parallelization #

Now that we have successfully executed a simple test job, we can now try something that uses the power of the compute cluster.

So called "trivially parallelizable" tasks are an easy way to make use of the many CPUs available on the Newton cluster, and the Grid Engine make creating these types of jobs very easy.  These types of jobs are "trivial" in the sense that it is easy to run many simultaneous instances of a program and get a result back more quickly than if you ran the instances serially.  These tasks must have a high degree of execution independence: they don't need to communicate with other instances of the program during execution.  This allows them to be executed out of sequence and with different starting times.  Some examples suitable tasks are <a href="http://en.wikipedia.org/wiki/Monte_Carlo_method">Monte-carlo integration</a> (simulation), parameter (phase) space exploration, and data analysis.

We will use Grid Engine "array" jobs for this example.

## Array job file ##

Change to the "array" workshop directory, list the files there, and view the contents of the array.sge job file:

<pre>
[Newton:psi00a ~]$ cd ~/workshop/array
[Newton:psi00a array]$ ls
array.sge    data-1.dat  data-3.dat  data-5.dat  data-7.dat  data-9.dat
data-10.dat  data-2.dat  data-4.dat  data-6.dat  data-8.dat
[Newton:psi00a array]$ cat array.sge
#$ -N Array
#$ -cwd
#$ -q short*
#$ -t 1-10

md5sum data-$SGE_TASK_ID.dat
sleep 30
</pre>

The directory contains a number of data files (random data content).  The task is to compute a <a href="http://en.wikipedia.org/wiki/Checksum">checksum</a> on each of the files using the "md5sum" utility.  The first three lines of the job file are the same options used in the first example, and the fourth line sets up this job as an array job.  

The option "-t 1-10" tells the Grid Engine to execute the job ten separate times.  It assigns a unique task ID number to each instance (in this case numbered 1 through 10).  Then in the shell script portion of the job file we can reference this task ID to do sometime.  The environment variable $SGE_TASK_ID contains this value.  In this job, we use the variable to build up the name of the data file in the command-line arguments to the md5sum command.

## Submit and monitor the job ##

<pre>
[Newton:psi00a array]$ qsub array.sge 
Your job-array 7302276.1-10:1 ("Array") has been submitted
[Newton:psi00a array]$ qstat
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID 
-----------------------------------------------------------------------------------------------------------------
7302276 0.00000 Array      gragghia     qw    09/12/2012 16:10:13                                    1 1-10:1
[Newton:psi00a array]$ qstat
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID 
-----------------------------------------------------------------------------------------------------------------
7302276 53.02509 Array      gragghia     qw    09/12/2012 16:10:13                                    1 10
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 1
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 2
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 3
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 4
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 5
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi01.local              1 6
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi14.local              1 7
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi14.local              1 8
7302276 53.02509 Array      gragghia     r     09/12/2012 16:11:21 short_chi@chi14.local              1 9
</pre>

You can see that when the job is in running state, each task is displayed on a separate line.  This is because each task could be running on a different compute node.  The job in this example is using 6 CPUs on chi01, and 3 CPUs on chi14.  Task number 10 is still waiting to run.  

## Viewing output ##

After all tasks are finished, you will see that many new files have been created.  Each tasks gets its own independent output and error files.  Here is the output file for one example task:

<pre>
Warning: no access to tty (Bad file descriptor).
Thus no job control in this shell.
1d0e9d26304717d89bf49502e5bb5386  data-6.dat
</pre>

We see the expected pair of warning messages followed by the output of the md5sum (the data file checksum). In a normal workflow, we would need to merge the results from all tasks together to get a final result.  Since this is a very simple example, we can use shell utilities to parse the output files and create a new file containing all the data checksums:

<pre>
[Newton:psi00a array]$ grep -h data Array.o* > result.log
[Newton:psi00a array]$ cat  result.log
c8e7ea2824ba5dfe22ec60d690e9839e  data-1.dat
1c55cbeebf161933f7be28b5dc2c0f98  data-10.dat
17ce5671564bc84a568623e02c0118a6  data-2.dat
64a8e46c161692b5353be0548919e51a  data-3.dat
9ef56d1a5f5862028ebf0c5a6c5d9da6  data-4.dat
735a159b22f7531a66d282625b7342de  data-5.dat
1d0e9d26304717d89bf49502e5bb5386  data-6.dat
1665b0a8c8ff94b1c90fa669ca5d529f  data-7.dat
d7f15184114cfc870ad187dfea2bbc34  data-8.dat
c84cad000f809a0a5006d43bad09ef93  data-9.dat
</pre>

## Other uses of array jobs ##

If you were going to do a monte-carlo method simulation of some process.  You could use the $SGE_TASK_ID variable to initiate the random number generator.  This would ensure that you get different results from each task of the job.


<a href="Hello">Next section: Example #3</a>