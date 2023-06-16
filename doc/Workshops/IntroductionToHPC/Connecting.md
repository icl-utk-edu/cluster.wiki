

<a href="./">Back to workshop home</a>

# Connecting to Newton Systems #

## Getting a Newton HPC Program account ##

The first step in using the Newton clusters is to register for an account at https://newton.utk.edu/.  Click on "Apply for an account" on the left-hand navigation bar. You must log in using your UT netid  and netid password (the same as you use to log into your UT email). If you do not have a UT netid, you can get one by filling out the *Request to Sponsor a Person* and *Request for a Network Identifier* forms available at http://oit.utk.edu/forms/. Once you log in, you will be asked for some basic information about yourself and you will need to choose a Newton "project".  If you are in a research group that has a Newton project, you should request that project.  If your research group does not have a Newton project, you can request one by emailing Newton_HPC_help@utk.edu or you can choose the default "Opportunistic Users" project.  After you submit this information, it may take a few days for your account to be created.  If you have requested a special project membership, the leader of that project may need to authorize your request.  Once the account is set up, an email to be sent to you with information on getting started.

## Connecting to the Newton cluster ##

You will need an ssh client to connect to the Newton computers.  This will provide you with a command-line interface to the computation clusters.  In most UT computer labs, you will have either the SSH.com client or the Putty client already installed. If you are on your own computer, install the required software for either <a href="ConnectingFromAWindowsDesktop">Windows</a>, <a href="ConnectingFromAMacOSDesktop">MacOS</a>, or <a href="ConnectingFromALinuxDesktop">Linux</a>. Start the SSH client and provide the server name (*login.newton.utk.edu*) and (optionally) your UT !NetID as your username. If you are successful at connecting and authenticating, you should be presented with a command-line console using the <a href="http://en.wikipedia.org/wiki/Bash_%28Unix_shell%29">Bash shell</a>.  It command-line prompt should look similar to the following:

<pre>
[Newton:login0 ~]$
</pre>

The customized prompt on Newton systems provides three pieces of information: the cluster name (Newton), the compute node name (psi00a), and the current directory (~ a.k.a. your home directory).  All example commands in this workshop will begin with this prompt.  You should type everything after the dollar sign.  

## Problems ##

If you cannot log in successfully after trying a few times, try checking the following:

* If the ssh client reports something like "connection error", then you may have an error in the hostname (login.newton.utk.edu) or outgoing SSH connections from your network may be blocked (this is often the case if you are at ORNL). Ask your local network administration if outgoing SSH connections are blocked.
* If you get a prompt to provide your password multiple times, it means that either your username or password is incorrect or you do not have a Newton account.  Check your username and password and verify that you have received the Newton account setup confirmation email.


<a href="GridEngine">Next section: Using the Grid Engine</a>
