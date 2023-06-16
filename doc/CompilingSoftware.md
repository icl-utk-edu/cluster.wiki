# Compiling Software from Source

## Getting the Software
## Unpacking the Software
## Reading Documentation
## Configuring the Software
## Building the Software
## Installing the Software
## Making a Software Module






This page provides a brief overview of the basics of installing software on Newton for user use.  Newton provides a wide array of software through the module system so its best to first check that the software is already available.  Also given a enough lead time, Newton admins are happy to install commonly used software cluster wide and accessible to all users via the module system.  However, if the need is urgent or the package is esoteric or trival enough then it may be in the user's best interest to perform a self installation to their home or project areas. 

Most software can be installed using a subset of the instructions provided below.  It is best, however, to consult any guides or instructions provided by developers or with the package.  Often times developers will provide instructions online where the software is available or even in the package itself as README or INSTALL file. A little of bit of research can often times save hours of hassle during this process. 

## Downloading Software to Newton

There are multiple ways of transferring software packages to Newton, some of which will be discussed below, but keep in mind that the compute nodes themselves do not have direct access to the outside world.  Therefore any steps that require network access must be done from the login node itself *i.e. login.newton.utk.edu*  

### Direct web download

If you have the http link to the software package itself, then the easiest way to perform the transfer is by executing the following command while logged into the Newton login node.

<pre>
$ wget URL
</pre>

This will download the package directly to the directory on Newton where the command was executed.  

###scp/sftp

If the package is on your computer or another, then use use scp or sftp to transfer the package. The basic form of scp is:

`scp *path-to-package* *username*@login.newton.utk.edu:~/`

This will upload the package to Newton in the user's home area. 

Sftp is a little bit more complicated to use as it creates an interactive shell capable of a host of different actions.  A simple example would be:

`\> sftp *username*@login.newton.utk.edu

\> sftp> mput *path-to-package* 

\> sftp> quit`

This will log into Newton and transfer the file at *path-to-package* to the user's home area on Newton.


### Windows

Windows lacks a default command line utility for sftp or scp so you need to obtain client GUI for your machine.  Some common and *free* apps are provided below.

   - Putty
   - Filezilla
   - Bitvise

## General Build Tips
- Read the instructions
- Network access

## Unpacking

Most software packages come archived as either some type of compressed tarball or a zip file which can be readily identified by their file extension. 

.tar.gz:
`tar xvfz package.tar.gz`

.tar.bz2:
`tar xvfj package.tar.bz2`

.tar.xz:
`tar xvfJ package.tar.xz`

.zip:
`unzip package.zip`

Each of these will unarchive the package into the current directory.  Normally there will be a new directory that has the package name and version.  In that directory will be the top level of the package including the utilizes required to built it and possibly any instructions you might need. 

## Before Building

Before building software, you should read any documentation included with the package and online from the website where the software was retrieved.   Most packages will come with either a README and/or a INSTALL file (with common permutations on the file: readme, install, readme.txt, install.txt etc.) that lists the steps for building a package.  

When a build fails, there should be at least one error message.  If the meaning of the error message is unclear then consult the documentation or an online forum for the project.  
-forum, google 


## Make

The simpliest build configuration likely to be encountered is a package with a solitary Makefile. From the same directory that the Makefile is located in, issuing:  
`make`  
will build the package.  Some times the package will not build with the default Makefile that accompanied it and the Makefile will need to be altered to specify the correct options and paths to libraries and header files.  Some makefiles will accept additional options from command line such as:

`make CC=gcc CFLAGS=-03` 

This will set the compiler to be gcc and have cflags argument to gcc include the -03 optimization option.  When such options are available or needed, they will usually be documented. 

Usually there will be an extra step of doing `make install` to install the binaries and resources to a directory.   Unforunately, most of the time makefiles are configured to attempt to install a system directory where you as a user wouldn't have the approriate permissions to do so.

`make PREFIX=<dir>`


## Autoconf Tools

Autoconf is the most commonly used toolkit for managing software builds and installations.  You will see a file called 'configure' in the top level of the package.  

The base usage from the top level directory of the pacakge is typically:
`./configure --prefix=<installation dir>`
where you can specify location to install the package to with --prefix. 

Depending on the package there will often times be dependencies that need to be meet.  Configure can often times detect them but if not you usually specify the local of the dependency with `--with-<DEPENDENCY>=<LOCATION>`  
Additional options like this are often times stated in the package's README file or found with `./configure -h`

Once configure has completed, installation can be completed with:
`make && make install`

## CMake

CMake is another commonly used build toolkit for packages.  If a package uses CMake, you will see a file called CMakeLists.txt in the top level directory.

From the top level, issuing  
`cmake -G "Unix Makefiles .`  
will generate a configured Makefile that can then be used to build the package.  

`make && make install` 


## Perl Packages

<Pending GR decision>

## Python Modules

<Pending GR decision>

## Ruby

<Pending GR decision>

## R

<Pending GR decision>

## When in doubt
Get an admin to help you.

