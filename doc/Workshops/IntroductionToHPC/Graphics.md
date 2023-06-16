

<a href="./">Back to workshop home</a>

# Using Graphics #

The Newton cluster fully supports running graphical Linux applications.  This includes applications such as Integrated Development Environments (IDE's such as Eclipse, Matlab, or Mathematica), graphing programs like gnuplot, or more complex data visualization programs.  

Two things are required for your computer to support graphics:

   1. X-server: the computer you are connecting to Newton from must be running an X11 server application.
   1. X11-tunneling: your ssh client must support tunneling of X11 (graphics) over SSH.

You will set up this support differently depending on what type of computer OS you are using, so refer to our OS-specific documentation for details: <a href="ConnectingFromAWindowsDesktop">Windows</a>, <a href="ConnectingFromAMacOSDesktop">MacOS</a>, or <a href="ConnectingFromALinuxDesktop">Linux</a>.

Once these requirements are met, you should log back into the Newton system and verify that X11 graphics are supported.  You can do this by checking the $DISPLAY variable:

<pre>
gragghia@gpu:~$ ssh -X login.newton.utk.edu
gragghia@login.newton.utk.edu's password: 
Last login: Wed Sep 12 13:50:14 2012 from secret.utk.edu
[Newton:psi00a ~]$ echo $DISPLAY
localhost:18.0
</pre>

If the variable contents are similar to the example, then everything is set up correctly.

## Testing X11 ##

Test the graphics support by creating a simple plot in gnuplot:

<pre>
[Newton:psi00a ~]$ gnuplot

	G N U P L O T
	Version 4.0 patchlevel 0
	last modified Thu Apr 15 14:44:22 CEST 2004
	System: Linux 2.6.18-194.17.1.el5
Terminal type set to 'x11'
gnuplot> plot sin(x)
</pre>

A new window should pop up with a graph of the function y=sin(x). Type "quit" to exit gnuplot.


<a href="InstallingSoftware">Next section: Installing Software</a>
