**1. Install the required software**

The following command will install Git, CMake, a compiler and the libraries used by The Ruby Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

```shell
$ sudo yum install git cmake gcc-c++ boost-devel gmp-devel mariadb-devel lua-devel pugixml-devel
```
**2. Download the source code**

```shell
$ git clone --recursive https://github.com/RubyServer/rubyserver.git
```

**3. Generate the build files**

```shell
$ cd forgottenserver
$ mkdir build && cd build
$ cmake ..
```

**4. Build**

```shell
$ make
```