# F’ Math Component Tutorial

The following notes accompany the [F Prime Math Component Tutorial](https://github.com/nasa/fprime/blob/devel/docs/Tutorials/MathComponent/Tutorial.md#Updating-the-Ref-Deployment_Visualizing-the-Ref-Topology) based on our experience following the guide. Last updated: 7/20/22.

## Requirements
Before beginning this tutorial make sure you have successfully completed:
* [F’ Basic Set Up Tutorial](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/F'-Setup-Tutorial)

* [FPP Installation Guide](https://github.com/fprime-community/fpp/tree/main/compiler#compiler)

    * The FPP version seems to be unstable but this version [FPP v1.0.1](https://github.com/fprime-community/fpp/releases/tag/v1.0.1) has allowed the build to generate.

* [F Prime Layout Installation Guide](https://github.com/fprime-community/fprime-layout)

## F' Math Tutorial Notes
### General Notes
* Make sure the fprime-util and fpp-tools are in your path environment variable using `export PATH=$PATH:/path/to/fpp`. 
    * Consider permanently adding the paths to `~/.bashrc` by adding `export PATH=$PATH:/path/to/fpp` and apply changes using `. ~/.bashrc`.
* Before running `fprime-util build` or `fprime-util impl` you must run `fprime-util generate` in the `Ref/` directory. You must clear the build cache to run `fprime-util generate` which can usually be done using `fprime-util purge` or `rm -rf build_cache_folder`
* The random number testing mentioned in MathSender 4.5.4 is better explained in MathReceiver 5.5.2.

* For the visualization in step 6.4, the folder `/path/to/fprime/Ref/Top/visual/Ref` had to be used not just `/Ref/Top/` once the FPV server application started.

### Unit Tests
A notable issue in the Math Component tutorial is with setting up the unit tests. Follow the instructions for section 4.5.1 below instead of the ones listed in the JPL tutorial above. 
#### 4.5.1. Set Up the Unit Test Environment
**Create the stub Tester class:** Do the following in directory `Ref/MathSender`:

1.	Run `mkdir -p test/ut` to create the directory where the unit tests will reside.
2.	Create two placeholder unit test files so that the CMake cache can be generated:
```
touch test/ut/Tester.cpp
touch test/ut/main.cpp
```
**Update `Ref/MathSender/CMakeLists.txt`:** Go back to the directory `Ref/MathSender`. Add the following lines to `CMakeLists.txt`:
```
# Register the unit test build
set(UT_SOURCE_FILES
  "${CMAKE_CURRENT_LIST_DIR}/MathSender.fpp"
  "${CMAKE_CURRENT_LIST_DIR}/test/ut/Tester.cpp"
  "${CMAKE_CURRENT_LIST_DIR}/test/ut/main.cpp"
)
register_fprime_ut()
```
**This code tells the build system how to build and run the unit tests.**
1.	Run `fprime-util generate --ut` to generate the unit test cache.
2.	Run the command `fprime-util impl --ut`. It should generate files `Tester.cpp` and `Tester.hpp`.
3.	Move these files to the `test/ut` directory and replace the old placeholders:
```
mv Tester.* test/ut
```
**Create a stub main.cpp file:** Now go to the directory `Ref/MathSender/test/ut`. In that directory, open the file `main.cpp` and add the following contents:
```
#include "Tester.hpp"
int main(int argc, char **argv) {
  ::testing::InitGoogleTest(&argc, argv);
  return RUN_ALL_TESTS();
}
```
This file is a stub for running tests using the [Google Test framework](https://github.com/google/googletest). Right now, there aren't any tests to run; we will add one in the next section.
**Run the build:** Now we can check that the unit test build is working.