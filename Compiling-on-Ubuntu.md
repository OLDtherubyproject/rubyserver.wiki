**1. Install the required software**

The following command will install Git, CMake, a compiler and the libraries used by The Ruby Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

```shell
$ sudo apt-get install git cmake build-essential liblua5.2-dev libgmp3-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libpugixml-dev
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