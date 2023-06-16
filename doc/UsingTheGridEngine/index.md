

# Using the Grid Engine #

The batch-queue system for the Newton program is the [Sun Grid Engine](http://gridengine.sunsource.net/).  If you have a resource-intensive job to run on the cluster, you must submit the job to the grid system for execution.  In general, any job that will take more than a few minutes to execute or will use more than 1GB of memory should be submitted to the grid.  The purpose of the Grid Engine is to determine when and where to execute jobs and to implement the resource contention policies of the Newton program.  The Grid Engine user should be familiar with the following topics that affect job execution:

   1. ClusterQueues - How resources are grouped in the Grid Engine
   1. JobDefinitionFiles - How to use the job definition file to submit jobs
   1. JobPriority - When will my job get executed?
   1. JobRunTime - How long does it typically take the job to execute?
   1. JobThrottling - How many jobs can I run at one time?
   1. ParallelJobs - If your application uses MPI to communicate between multiple machines
   1. UsingDedicatedNodes - How to optimize job scheduling for parallel applications
   1. ComplexResourceRequests - How to tell the Grid Engine what you need
   1. CommonGridEngineTasks
   1. GridEngineTricks - Advanced Grid Engine techniques

## Further Reading ##

For more material on the Sun Grid Engine, you can consult the [SGE User Manual](/static/GridEngineUserGuide.pdf) and
  the SGE man pages (available via the "man" command on any Newton system). 
The [administrator manual](/static/SGE-AdminGuide.pdf) is also available.



