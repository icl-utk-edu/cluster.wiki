

<a href="./">Back to workshop home</a>

# Using a cluster: the Grid Engine #

When you are logged into the Newton cluster, you are interactively using only one compute node out of many.  This node is shared between many other users who are also logged into the system.  You are free to use this node to interactively edit files, compile program code, and test applications. However, performance will not be very high (because it is shared) and you will not be able to use large amounts of CPU cores, RAM, local storage, and other resources.  To get access to more resources, you will need to create compute "jobs".

On a large compute cluster, there are many compute nodes set up to run user calculations (jobs), but there are also many different users trying to run jobs at the same time.  We must coordinate the users execution of calculations to avoid *resource contention* (more than one user trying to use the same resource at the same time).  One example of resource contention is if two users try to use 32GB of RAM on the same machine.  If the machine only has 32GB of RAM total, then some programs running on that system will not be able to allocate new memory and will possibly crash.  To avoid this, we make sure that each resource (CPU cores, RAM, disk storage) is only promised to one user at a time.  We use a program (often known as a batch-scheduler or batch-queue) to coordinate this process of allocating resources.  On Newton systems, the batch-scheduler is the <a href="UsingTheGridEngine">Grid Engine</a>.

In order for your calculations to run at maximum speed (which is the purpose of using a compute cluster in the first place), you need to request resources (CPU, RAM, etc.) from the Grid Engine.  Here is the process of running a typical calculation:

   1. You create a file that describes all the resources that your calculation needs and details on how to execute your programs (a shell script).  This file (resource request plus shell script) is called a "job file".
   2. You submit the job file to the Grid Engine.
   3. The Grid engine will find the requested resources on the compute cluster and will reserve them for you job.  If enough resources are not currently free, the Grid Engine will hold your job and periodically check if sufficient resources have become available.
   4. Once the required resources have been reserved, the Grid Engine will automatically execute your calculation for you using the shell script that you provide as part of your job file.
   5. As the calculation runs, the Grid Engine will save log files for your job.
   6. When the calculation is finished, the job will be deleted from the Grid Engine and the resources that it was using will be freed. You can now look at the calculation output for your result.

We will use this procedure for all following examples.


<a href="Test">Next section: Example #1</a>
