# Requirements
- [git](https://git-scm.com/downloads)
- [dep](https://github.com/golang/dep)
- [go compiler toolchain](https://golang.org/doc/install)
- gcc *(if you are using Windows, you can use the [TDM-GCC toolcahin](https://sourceforge.net/projects/tdm-gcc))*

If you are using windows:
- git bash  
  *This will be automatically installed with git on windwos. You need git bash, because the build script must be executed with bash.*

# Gettings the sources

You can download the lastest soucres from master branch as zip archive [**here**](https://github.com/zekroTJA/shinpuru/archive/master.zip) or download them from the [**releases page**](https://github.com/zekroTJA/shinpuru/releases). Also, you can clone the repository with git:
```
git clone https://github.com/zekroTJA/shinpuru.git
```

Now, you can compile the binaries by using the Makefile:
```
$ make
```
*If you want to use this on windows, you should do this in gitbash.*

Else, follow the steps below:

Create the following directory tree and move the repository into this directory.
```
src/github.com/zekroTJA/shinpuru
```
So, the structure should look like following:
```
src                               
└───github.com                    
    └───zekroTJA                  
        └───shinpuru              
            ├───.github           
            │   └───ISSUE_TEMPLATE
            ├───commands          
            ├───core              
            ├───docs              
            ├───listeners         
            ├───scripts           
            └───util
```

### Compiling

First of all, set your gopath to the current root directory *(where the `src` folder is)*:
```
# for example:
$ export GOPATH=~/shinpuru/
```

Then, enter the repositories root directory *(the `shinpuru` folder)* and execute the build script:
```
$ bash scripts/build.sh
```
This script does the following things:
- downloads all required dependencies
- sets the git tag and commit hash as ldflags
- base64 encodes the database schemes, which will be executes at the very first start of the bot to set up dhe database, and sets the encoded strings as ldflags
- builds the final binary

The binary will be found as `./shinpuru` *(or as `./shinpuru.exe` on Windows)* in the repositories main directory.