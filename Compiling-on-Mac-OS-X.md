**1. Install the required software**

##### 1.1. Installing Homebrew

Homebrew is a package manager for Mac OS X. It uses formulae scripts to compile the software on your system. If you already have Homebrew installed, you can skip this step.

Open a Terminal window and run:

```shell
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

##### 1.2 Installing software and libraries

The following command will install Git, CMake, a compiler and the libraries used by The Ruby Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

```shell
$ brew install git cmake gmp mysql-connector-c luajit boost pugixml pkg-config
```

**2. Download the source code**

```shell
$ git clone --recursive https://github.com/RubyServer/rubyserver.git
```

**3. Generate the build files**

```shell
$ cd rubyserver
$ mkdir build && cd build
$ cmake ..
```

**4. Build**

```shell
$ make
```