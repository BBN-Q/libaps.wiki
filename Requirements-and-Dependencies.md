## General Requirements

* The MATLAB driver requires MATLAB >= 2010a
* The APS GUI requires Python 2.7 or newer (has not been tested on Python 3) and the following packages: [PySide][1] and h5py. You also need a recent version of [Qt](http://qt-project.org/downloads) (we test with Qt 4.8.x).

On most platforms you can satisfy all of the python requirements with [Anaconda](http://continuum.io/downloads).

## libaps Driver
All platforms:
* FTDI driver installed

Windows:
* MinGW build of HDF5 libraries: hdf5.lib and hdf5_cpp.lib 
* libwinpthread-1.dll 
* libstdc++-6.dll
* LIBGCC_S_SJLJ-1.DLL 

OS X:
* Clang build of HDF5 libraries.
 
# Building and Packaging Instructions

## Windows 

We use the mingw-builds distribution for the latest and greatest gcc built using the [MinGW-w64 project](http://mingw-w64.sourceforge.net/).  We use either MSYS or Cygwin to provide a POSIX environment for building in.  This setup has been tested with mingwbuilds gcc 4.8.1 (needed to avoid this [bug](http://gcc.gnu.org/bugzilla/show_bug.cgi?id=52015)); HDF5 1.8.12; cmake 2.8.12.

1. [Download](http://sourceforge.net/projects/mingwbuilds/files/mingw-builds-install/mingw-builds-install.exe/download) and install the latest mingw-builds distributions using the GUI installer. There a good explanation of the different versions [here](http://mingw-w64.sourceforge.net/download.php) but we use SEH exceptions and and posix threads for C++11 threading. 
2. For using MSYS [download](https://sourceforge.net/projects/mingw/files/latest/download) the latest MinGW gui installer and install the msys-base package.  Don't bother installing the mingw package as we will use the mingw-builds compiler from above. 
3. You can use the MSYS shell with a particular mingw-builds compiler by adding compiler to the path or use a script to launch the shell.
```bat
echo off
set PATH=C:\Program Files\mingw-builds\x64-4.8.1-posix-seh-rev5\mingw64\bin;%PATH%
rem echo %PATH%
C:\MinGW\msys\1.0\msys.bat --rxvt
``` 
### HDF5

HDF5 can be a pain to build because of some complicated meta-building process where the build code writes more code.  However, it has not been too bad with the latest versions.  

1. We'll use cmake to set things up. [Download](http://www.cmake.org/cmake/resources/software.html) the zip distribution and add the bin folder inside to your msys path:
```bash
 export PATH=$PATH:/path/to/cmake/bin
```
2. Download the latest HDF5 source from [here](http://www.hdfgroup.org/HDF5/release/obtainsrc.html). 
3. Move into the src directory, make a build folder and move into it.  
3. Start the cmake gui with
```bash
cmake-gui ../
```
4. The GUI will fire up with the appropriate build and src directories.  Hit "Configure" to start things and choose MSYS MakeFiles with default native compilers. For some reason the first try might flake out because it doesn't find the C++ compiler so try again and it works. 
5. cmake doesn't pick up a necessary library so add -lws2_32 to both ```CMAKE_C_STANDARD_LIBRARIES``` and ```CMAKE_CXX_STANDARD_LIBRARIES```.  You may have to enable the "Advanced" check box to see these. 
6. Setup to build the shared and C++ libraries by enabling ```HDF5_BUILD_CPP_LIB``` and ```BUILD_SHARED_LIB```. 
7. You can also choose a new install path with ```CMAKE_INSTALL_PREFIX```. 
8. Hit generate to create the makefiles and exit.
9. Build and install with:
```bash
make install 
```

## OS X

OS X mostly works out of the box with the latest XCode installed. 

### HDF5 build instructions

Install with `brew`:
```bash
brew tap homebrew/science
brew install hdf5 --c++11 --with-cxx
```

## py2exe of Python APS GUI
This is straightforward with the included setup.py. 
```bash
cd QLABROOT/hardware/APS/python
python setup.py py2exe
```
This will generate a build and dist folder.  The dist folder is what we want but need to move in some dependencies that py2exe doesn't pick up. 
```bash
cd QLABROOT/hardware/APS/python/
cp APS.ui dist/
cp -r ../libaps-cpp/build32 dist/
cp -r ../bitfiles dist/
```
The folder can now be zipped and distributed. 

[1]: http://qt-project.org/wiki/PySide