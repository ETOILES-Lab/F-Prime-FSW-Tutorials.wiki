# F' Cross Compilation Tutorial

These are notes on the F prime provided cross compilation [tutorial](https://nasa.github.io/fprime/Tutorials/CrossCompilation/Tutorial.html) to the raspberry pi.

The tutorial eventually points you to the [README.md](https://github.com/nasa/fprime/blob/master/RPI/README.md) of the RPI folder in F Prime which links to the [cross compilation tools](https://github.com/raspberrypi/tools). However, the cross compilation tools are deprecated. Thus, a few changes need to be made.

1. Get the updated compilation tools `sudo apt-get install gcc-arm-linux-gnueabihf`
2. You also need to get the C++ compilation tools `sudo apt-get install g++-arm-linux-gnueabihf`
3. Check where they were installed (typically `/usr/bin` or `/bin`): `whereis arm-linux-gnueabihf-gcc`. This tutorial is based on both the tools being installed in `/usr/bin/`.
4. Use that folder to update the RPI_TOOLCHAIN_DIR variable.
5. Edit the file `fprime/cmake/toolchain/raspberrypi/cmake`

    * Change line 22 to reflect your new tools directory: `set(RPI_TOOLCHAIN "/usr/bin")`

    * Change line 31 and 32 to reflect new tools directory: `set(CMAKE_C_COMPILER "${RPI_TOOLCHAIN}/arm-linux-gnueabihf-gcc")` and `set(CMAKE_CXX_COMPILER "${RPI_TOOLCHAIN}/arm-linux-gnueabihf-g++")`
