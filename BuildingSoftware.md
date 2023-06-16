

# Compiling and Installing Software #

You may install software for your personal use in your home directory on Newton. In the procedure that follows, items in square brackets indicate a name that will change depending on the package you are installing.
   1 Find a URL for a source tarball for the software
   1 Transfer to Newton
	* Direct: <blockquote><pre>wget [URL]</pre></blockquote>
	* Indirect:
         1 Download to your local machine
         1 Transfer to Newton using sftp or scp
   1 Extracting the source code
	* Uncompressed tarfiles:<blockquote><pre>tar xvf [PACKAGE_FILE]</pre></blockquote>
	* Compressed tarfiles:<blockquote><pre>tar zxvf [PACKAGE_FILE]</pre></blockqoute>
	* Zip files:<blockquote><pre>unzip [PACKAGE_FILE]</pre></blockquote>
   1 Configure the software:<blockquote><pre>$ ./configure –prefix=$HOME/[PACKAGE_NAME]</pre></blockquote>This creates a makefile which will be used in the remaining steps to install the software in your home directory.
   1 Compile:<blockquote><pre>$ make</pre></blockquote>
   1 Install:<blockquote><pre>$ make install</pre></blockquote>



