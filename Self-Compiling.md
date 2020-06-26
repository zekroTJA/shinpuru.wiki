# Requirements
- [git](https://git-scm.com/downloads)
- [go compiler toolchain](https://golang.org/doc/install) *(> v1.12)*
- gcc *(if you are using Windows, you can use the [TDM-GCC toolcahin](https://sourceforge.net/projects/tdm-gcc))*
- [Node.JS and npm](https://nodejs.org/en/download)

If you are using windows:
- git bash  
  *This will be automatically installed with git on windwos. You need git bash, because the build script must be executed with bash.*

# Gettings the sources

You can download the lastest soucres from master branch as zip archive [**here**](https://github.com/zekroTJA/shinpuru/archive/master.zip) or download them from the [**releases page**](https://github.com/zekroTJA/shinpuru/releases). Also, you can clone the repository with git:
```
git clone https://github.com/zekroTJA/shinpuru.git
```

# Compiling

You have teh following two options to compile shinpuru.

## A) Using make

You can compile the binaries and web assets by using the Makefile:
```
$ make
```

A `bin` directory will be generated including the self-contained `shinpuru_<version>` binary and the web assets.

## B) Step by step manual compiling

First of all, create a directory with the name `bin`.
```
$ mkdir bin
```

After that, build the shinpuru backend binary.
```
$ go build -o bin/shinpuru ./cmd/shinpuru/main.go
```

Now, change directory to the web dir.
```
$ cd web
```

Following, install all required node dependencies.
```
$ npm install
```

In the next step, build the frontend assets.
```
$ npx ng build --prod --output-path ../bin/web/dist/web
```

Now, all assets and binaries you need are in the `bin` location.