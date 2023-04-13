## Installing and building

_ForeFire is currently only available in Linux._

First, clone the repository locally:
```
git clone https://github.com/forefireAPI/firefront
```

Go to the repository directory:
```
cd firefront
```

### Quick install and build (Ubuntu and Debian distributions)
Run the install script:
```
sh install-forefire.sh
```

### Manual install (Ubuntu and Debian distributions)
Run the following commands:
```
apt-get update
apt install build-essential -y
apt install libnetcdf-dev libnetcdf-cxx-legacy-dev -y
apt install cmake -y
```

To install:
* The C++ compiler
* [NetCDF Library](https://www.unidata.ucar.edu/software/netcdf/) and [NetCDF-C++ legacy](https://www.unidata.ucar.edu/downloads/netcdf/netcdf-cxx/index.jsp)
* [Cmake](https://cmake.org/) build tool









