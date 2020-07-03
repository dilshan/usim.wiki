The current version of μSim is available for Linux, Windows, and Arduino platforms. This page describes the prerequisites and compilation steps for each of the above platforms.

### Linux

In the Linux environment, the source code can directly compile using GCC C/C++ toolchain with the `make` command. 

<pre>
cd src
make clean
make
</pre>

### Windows

To compile the source [MinGW](http://www.mingw.org) is required to install on the Windows with GCC. After installing MinGW issue `make` or `mingw-make` commands to compile the source code.

<pre>
cd src
mingw-make
</pre>