
# Newton Program Documentation #
 
<img src="/static/racks.jpg" alt="The Newton cluster" style="float:right; width:200px; border:1px solid black">

## General Topics ##

* ProgramDescription - Quick overview of the program
* NewtonMembershipLevels - Becoming a member
* <a href="Systems">Newton Systems</a> - Technical details of each cluster
* <a href="/manager/">Account Application</a> - Register for an account on the cluster.
* MemorandumOfUnderstanding - Newton Program investment contract

## Cluster Documentation ##

The cluster consists of over 400 x86_64 compute nodes with a total of over 4200 processor cores. All nodes are connected with Infiniband interconnect running at up to 56 Gbit/sec.  The operating system is <a href="https://www.scientificlinux.org/">Scientific Linux</a> 6.5 (Redhat Enterprise compatible). Primary storage is a 150TB high-performance Lustre storage cluster.  The batch-queue system is the Grid Engine.

* GettingStarted
	* <a href="ConnectingFromAWindowsDesktop">Using a Windows desktop</a>
	* <a href="ConnectingFromAMacOSDesktop">Using a MacOS X desktop</a>
	* <a href="ConnectingFromALinuxDesktop">Using a Linux desktop</a>
* ManagingYourEnvironmentWithModules
* UsingTheGridEngine - User's guide to using the Newton Grid Engine system.  
	* ClusterQueues - How resources are grouped in the Grid Engine
	* JobDefinitionFiles - How to use the job definition file to submit jobs
	* JobPriority - When will my job get executed?
	* JobRunTime - How long does it typically take the job to execute?
	* JobThrottling - How many jobs can I run at one time?
	* ParallelJobs - If your application uses MPI to communicate between multiple machines
	* UsingDedicatedNodes - How to optimize job scheduling for parallel applications
	* ComplexResourceRequests - How to tell the Grid Engine what you need
	* CommonGridEngineTasks
	* GridEngineTricks - Advanced Grid Engine techniques
* ClusterStorage - Cluster storage systems.
	* DataBackup - All data on the cluster is transfered offsite for secure backup.  
	* <a href="/manager/">Storage Application</a> - Apply for storage.
* UsingMPI - distributed memory parallel processing on Newton
* RhoCluster - Using the Tesla GPGPU compute nodes
* SoftwareDocumentation
	* MatlabParallelization
	* WolframMathematica
	* AnsysFluent
* NewCluster - How to use the new "sigma" cluster.

## Workshops ##

* LinuxCommandLineBasics
* IntroductionToHPC

## Detailed Documentation for Administrators ##

* GridEngineConfig













