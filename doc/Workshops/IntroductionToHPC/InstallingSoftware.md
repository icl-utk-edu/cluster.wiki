

<a href="./">Back to workshop home</a>

# Installing software #

While the Newton Program administrators are generally happy to install any software that you need, you may also be interested in installing software yourself.  This is often easier if you need to frequently update software versions or need to reconfigure the software.  Fortunately, this is usually pretty easy:

   1. Download the software.
   1. Extract it to a temporary directory.
   1. Configure the software (set up the compilation process to support the Newton operating system)
   1. Compile (create binary executables)
   1. Install (copy files to the final location where you will use them)

<pre>
[Newton:psi00a ~]$ cd ~/workshop
[Newton:psi00a workshop]$ wget -q http://newton.utk.edu/workshop/gmandel.tgz
[Newton:psi00a workshop]$ ls
array  gmandel.tgz  hello  hello.tar  test
[Newton:psi00a workshop]$ tar -zxf gmandel.tgz 
[Newton:psi00a workshop]$ ls
array  gmandel-1.3.1  gmandel.tgz  hello  hello.tar  test
[Newton:psi00a workshop]$ cd gmandel-1.3.1/
[Newton:psi00a gmandel-1.3.1]$ ./configure --prefix=$HOME/gmandel
# produces a lot of output
[Newton:psi00a gmandel-1.3.1]$ make
# produces a lot of output
[Newton:psi00a gmandel-1.3.1]$ make install
[Newton:psi00a gmandel-1.3.1]$ cd ~/gmandel
[Newton:psi00a gmandel]$ ls
bin
[Newton:psi00a gmandel]$ ls bin
gmandel  mandelbrot_sequential.xpm  sequential  threaded
[Newton:psi00a gmandel]$
</pre>

We see that the program "gmandel" was created in this directory.  Now (if X11 graphics support is configured properly) we can directly execute the program to start making fractals:

<pre>
[Newton:psi00a gmandel]$ ~/gmandel/bin/gmandel
# new windows should pop up
</pre>


Finshed! <a href="./">Back to workshop home</a>