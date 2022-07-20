# F’ Basic Set Up Tutorial
This tutorial was run on a virtual Linux machine on a windows laptop. This tutorial was adapted from [F’ Troubleshooting](https://nasa.github.io/fprime/INSTALL.html#Troubleshooting) with a few adjustments. Last update: 01/11/22

## Requirements: 
1.	Linux or Mac OS X operating system (or Windows Subsystem for Linux on Windows)
2.	Git
3.	Java 1.8 or newer
4.	CMake 3.16 or newer. CLI tool must be available on the system path.
5.	Bash or Bash compatible shell
6.	CLang or GCC compiler
7.	Python 3.6+ and PIP

You can run the following commands separately if you have some but not all the requirements installed. 
If you are starting out from scratch, you can run this command and skip to step 8:

```
	sudo apt install git cmake default-jre python3 python3-pip
	cmake --version
```
If this command returns an error:
 `export PATH=$PATH:/insert_your_path/cmake/bin`

### Step 1:
Run  F’ on Windows using [Ubuntu](https://ubuntu.com/download/desktop). Follow the tutorials to get your VM running. You can also install Windows Subsystem for Linux 2 ([WSL](https://docs.microsoft.com/en-us/windows/wsl/install)).

If you already have Ubuntu, run `sudo apt update` and `sudo apt upgrade` before continuing.

### Step 2:
Install Git:
 `sudo apt install git`

Check your version:
 `git --version`

### Step 3:
Install Java:
 `sudo apt install openjdk-17-jre-headless`

Check your install:
 `java --version`

### Step 4:
Install CMake:
 `sudo apt install cmake`

Check your version:
 `cmake --version`

If this command returns an error:
 `export PATH=$PATH:/insert_your_path/cmake/bin`
### Step 5:
Ubuntu is Bash compatible.

### Step 6:
Install Clang:
 `sudo apt install clang`

Check your version:
 `clang --version`

Install gcc:
 `sudo apt install gcc`

Check your version:
 `gcc --version`

### Step 7:
Install python3:
 `sudo apt install python3`

Check your version:
 `python3 --version`

Install PIP:
 `sudo apt install python3-pip`

Check your version:
 `pip --version`

Once you’ve finished installing all the requirements, you can move on to installing F’.

### Step 8:
Clone the F’ repository:
	`git clone https://github.com/nasa/fprime`

### Step 9:
Install F’ Python requirements:
	`pip3 install --upgrade fprime-tools fprime-gds`

Beware of Warnings about PATH variables:
 `export PATH=$PATH:/insert_your_path/cmake/bin`
	
### Step 10: 
Check your F’ installation:
Testing F’ Autocoder Installation Via Building Ref Application:

```
         cd Ref
         fprime-util generate
         fprime-util build --jobs "$(nproc || printf '%s\n' 1)"

```
Testing F’ GDS Installation Via Running HTML GUI:
	`fprime-gds -g html -r <path to fprime checkout>/Ref/build-artifacts`