

<a href="./">Back to workshop home</a>

# Example #3: parallelization using MPI #

The real power of a unified compute cluster comes in the ability to run tightly coupled jobs.  These jobs can execute on multiple processors and compute nodes simultaneously but each instance of the job needs to be in frequent communication with other instances of the job.  An example of such a job is a fluid dynamics simulation.  The 3D fluid space can be broken up into a tiling of cubes, and each CPU in the cluster can be assigned to a specific cube.  The Grid Engine will simultaneously execute one job instance on every assigned CPU and each instance will simulate the motion of fluid within its assigned cube.  The job instances will periodically need to communicate with each cube neighbor in order to agree on boundary conditions for their cube walls. 

This inter-process communication can require very frequent transfers of large amounts of data, so a high performance network is required.  Any time spent waiting on data transfers is CPU time wasted, so minimizing communication time is one key to attaining high performance.  MPI (Message Passing Interface) is a popular library to use in these types of applications, and a simple MPI test program is used in this example.

## Getting the software ##

We have created a C program source file and made it available on the newton website.  You will need to download the archive file of this source code directly to your Newton account:

<pre>
[Newton:psi00a workshop]$ cd ~/workshop
[Newton:psi00a workshop]$ wget https://newton.utk.edu/static/hello.tar
--2012-09-12 17:04:40--  https://newton.utk.edu/static/hello.tar
Resolving newton.utk.edu... 160.36.77.250
Connecting to newton.utk.edu|160.36.77.250|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 10240 (10K) [application/x-tar]
Saving to: `hello.tar'

100%[================================================>] 10,240      --.-K/s   in 0s      

2012-09-12 17:04:40 (30.9 MB/s) - `hello.tar' saved [10240/10240]
[Newton:psi00a workshop]$ ls 
array  hello.tar  test
</pre>

Now you extract the archived files and go into the directory that is created:

<pre>
[Newton:psi00a workshop]$ tar -vxf hello.tar 
hello/
hello/hello.cc
hello/hello.sge
hello/Makefile
[Newton:psi00a workshop]$ ls
array  hello  hello.tar  test
[Newton:psi00a workshop]$ cd hello
[Newton:psi00a hello]$ ls
hello.cc  hello.sge  Makefile
</pre>

In this directory you will find a C program source file, a makefile for compiling the code, and a job file.

You may look at the contents of the file hello.cc.  It uses the MPI library to communicate between multiple processes of a simgle job.  In this code, each  process gets its rank (id number) and the size of the job (number of processes total) and prints this information to standard output.  When it executes, you will see that each process of the job gets a different rank identifier.
## Compiling the software ##

We will use the make utility to compile the code. Make will look at the contents of the file "Makefile" in order to determine how to compile the code.  You can look at the contents of the Makefile for details.  Simple run "make" and verify that a valid binary executable file is created:

<pre>
[Newton:psi00a hello]$ make
mpicxx -i-dynamic -c hello.cc
mpicxx -i-dynamic -o hello hello.o
[Newton:psi00a hello]$ ls -l
total 7
-rwxr-xr-x+ 1 gragghia admin 12266 Sep 12 17:14 hello
-rw-r--r--+ 1 gragghia admin  1555 Sep  9  2008 hello.cc
-rw-r--r--+ 1 gragghia admin  4256 Sep 12 17:14 hello.o
-rw-r--r--+ 1 gragghia admin    77 Dec  2  2010 hello.sge
-rw-r--r--+ 1 gragghia admin   205 Sep 11  2009 Makefile
</pre>

The program is called "hello".  

## Job file ##

The job file provided with this example is called "hello.sge".  It contains two new features:

<pre>
[Newton:psi00a hello]$ cat hello.sge
#$ -N Hello
#$ -q short*
#$ -cwd 
#$ -pe openmpi* 16

mpirun hello
sleep 30
</pre>

On line four, the Grid Engine option "-pe openmpi* 16" requests 16 processors for a parallel job that uses MPI.  The Grid Engine knows that MPI jobs can communicate over high performance networks, so it will allocate 16 CPUs that are all connected to the same network but are not necessarily on the same compute node.

In the shell script portion of the job file, we run the "hello" program using a wrapper utility called "mpirun".  The job of mpirun is to determine which compute nodes are allocated to the job and to execute the hello program simultaneously on all allocated CPUs. 

## Submit and monitor the job ##

We will submit using qsub and monitor using "qstat -g t":

<pre>
[Newton:psi00a hello]$ qsub hello.sge
Your job 7302289 ("Hello") has been submitted
[Newton:psi00a hello]$ qstat
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID 
-----------------------------------------------------------------------------------------------------------------
7302289 0.00000 Hello      gragghia     qw    09/12/2012 17:24:53                                   16        
</pre>

The "-g t" option will cause qstat to print out a line for each running process of the parallel job:

<pre>
[Newton:psi00a hello]$ qstat -g t
job-ID  prior   name       user         state submit/start at     queue                          master ja-task-ID 
------------------------------------------------------------------------------------------------------------------
7302289 56.40596 Hello      gragghia     r     09/12/2012 17:26:03 short_phi@phi02b.local         MASTER        
                                                                  short_phi@phi02b.local         SLAVE         
                                                                  short_phi@phi02b.local         SLAVE         
                                                                  short_phi@phi02b.local         SLAVE         
                                                                  short_phi@phi02b.local         SLAVE         
                                                                  short_phi@phi02b.local         SLAVE         
7302289 56.40596 Hello      gragghia     r     09/12/2012 17:26:03 short_phi@phi02c.local         SLAVE         
                                                                  short_phi@phi02c.local         SLAVE         
                                                                  short_phi@phi02c.local         SLAVE         
                                                                  short_phi@phi02c.local         SLAVE         
7302289 56.40596 Hello      gragghia     r     09/12/2012 17:26:03 short_phi@phi02d.local         SLAVE         
7302289 56.40596 Hello      gragghia     r     09/12/2012 17:26:03 short_phi@phi03a.local         SLAVE         
                                                                  short_phi@phi03a.local         SLAVE         
                                                                  short_phi@phi03a.local         SLAVE         
                                                                  short_phi@phi03a.local         SLAVE         
7302289 56.40596 Hello      gragghia     r     09/12/2012 17:26:03 short_phi@phi03b.local         SLAVE         
                                                                  short_phi@phi03b.local         SLAVE
</pre>

You can see that the job is executing across five separate compute nodes.

## Getting output ##

The parallel job creates two standard log files and two empty files that are related to the parallelism.  It is safe to delete any empty files once the job is finished.  now you can view the contents of the standard out and error log files to determine if the program executed correctly:

<pre>
[Newton:psi00a hello]$ ls -ctrl
total 28
-rw-r--r--+ 1 gragghia admin  1555 Sep 12 17:08 hello.cc
-rw-r--r--+ 1 gragghia admin    77 Sep 12 17:08 hello.sge
-rw-r--r--+ 1 gragghia admin   205 Sep 12 17:08 Makefile
-rw-r--r--+ 1 gragghia admin  4256 Sep 12 17:14 hello.o
-rwxr-xr-x+ 1 gragghia admin 12266 Sep 12 17:14 hello
-rw-r--r--+ 1 gragghia admin     0 Sep 12 17:26 Hello.po7302289
-rw-r--r--+ 1 gragghia admin     0 Sep 12 17:26 Hello.pe7302289
-rw-r--r--+ 1 gragghia admin     0 Sep 12 17:26 Hello.e7302289
-rw-r--r--+ 1 gragghia admin   512 Sep 12 17:26 Hello.o7302289
[Newton:psi00a hello]$ cat Hello.o7302289
Warning: no access to tty (Bad file descriptor).
Thus no job control in this shell.
login
Hello World! I am 7 of 16
Hello World! I am 6 of 16
Hello World! I am 8 of 16
Hello World! I am 5 of 16
Hello World! I am 12 of 16
Hello World! I am 13 of 16
Hello World! I am 10 of 16
Hello World! I am 11 of 16
Hello World! I am 2 of 16
Hello World! I am 14 of 16
Hello World! I am 15 of 16
Hello World! I am 3 of 16
Hello World! I am 4 of 16
Hello World! I am 0 of 16
Hello World! I am 1 of 16
Hello World! I am 9 of 16
</pre>



<a href="Graphics">Next section: Using Graphics</a>
