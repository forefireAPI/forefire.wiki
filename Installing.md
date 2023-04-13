# Installing and building

_ForeFire is currently only available in Linux._

First, clone the repository locally:
```
git clone https://github.com/forefireAPI/firefront
```

Go to the repository directory:
```
cd firefront
```

## Quick install and build (Ubuntu and Debian distributions)
Run the install script:
```
sh install-forefire.sh
```

## Manual install and build
### Manual install (Ubuntu and Debian distributions)
Run the following commands:
```
apt-get update
apt install build-essential -y
apt install libnetcdf-dev libnetcdf-cxx-legacy-dev -y
apt install cmake -y
```

To install:
* GNU/g++ compiler
* [NetCDF Library](https://www.unidata.ucar.edu/software/netcdf/) and [NetCDF-C++ legacy](https://www.unidata.ucar.edu/downloads/netcdf/netcdf-cxx/index.jsp)
* [CMake](https://cmake.org/) build tool

### Manual install (Other Linux distributions)
Use your distribution's package manager to install:
* GNU/g++ compiler
* [NetCDF Library](https://www.unidata.ucar.edu/software/netcdf/) and [NetCDF-C++ legacy](https://www.unidata.ucar.edu/downloads/netcdf/netcdf-cxx/index.jsp)
* [CMake](https://cmake.org/) build tool

### Build
#### CMake

CMake is the default build tool of ForeFire. To build with CMake run the script
```
sh cmake-build.sh
```
Or, alternatively, the individual commands:
```
mkdir build
cd build
cmake ../
make
```

#### Scons
More information on building with Scons is available [here](https://github.com/forefireAPI/firefront/blob/master/doc/buildSystems/readme.MD).

#### Making ForeFire executable from everywhere
To make the program [executable from eveywhere](https://unix.stackexchange.com/questions/3809/how-can-i-make-a-program-executable-from-everywhere) (during the session) Add the bin folder to path
```
export PATH=$PATH:`pwd`/bin
```
If you want to change it permanently, paste
```
export PATH="</path/to/file>:$PATH"

```
at the end of your `~/.bashrc` file. The file can be edited with
```
nano ~/.bashrc
```
for example
```
export PATH="/path/to/repository/firefront/bin:$PATH"
```





