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

### Arduino

The current version of μSim supports _Arduino Uno_ and _Arduino MEGA 2560_ boards only. μSim Arduino version is available at the `/src/arduinousim` directory. 

For Arduino platforms only μSim is available. Hex file conversion utility is not available for the Arduino boards. 

μSim source can directly compile using Arduino IDE, and it does not require any 3rd party libraries. 