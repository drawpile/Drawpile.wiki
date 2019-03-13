## Building Drawpile

To compile the client, you will need:

* [cmake](http://www.cmake.org/)
* g++, clang or Visual Studio (community edition)
* [Qt 5](http://qt.io) development libraries
* These [KDE Frameworks 5](http://download.kde.org/stable/frameworks/) libraries:
   * cmake-extra-modules
   * KArchive

These optional dependencies enable extra features:

* [GIFLIB](http://sourceforge.net/projects/giflib/) (enables animated GIF export)
* [QtColorPicker](https://github.com/mbasaglia/Qt-Color-Picker) (bundled, but external library is used if available)
* [MiniUPnP client library](http://miniupnp.free.fr/) (enables automatic port forwarding)
* KDNSSD (enables local server discovery)
* [Libsodium](https://libsodium.org/) (server only, enables external authentication support)

After the dependencies are installed (see below for instructions), Drawpile can be built the same way on all platforms.

### Building with Qt Creator

Open the root `CMakeLists.txt` file with Qt Creator and press Build.

When building with MSVC, the machine type might not be set correctly (Qt creator bug?). If this happens, try running cmake from the VS command line.

### Building from the command line

Create a build directory and run cmake there:

    mkdir build
    cd build
    cmake ..
    make

If Qt was not installed as a system library, you may need to tell CMake where to find it. For example:

    cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.9/clang_64

Some useful cmake arguments you can use:

 * `-DCLIENT=off`: Compile only the server
 * `-DSERVER=off`: Don't build the standalone server
 * `-DSERVERGUI=off`: Do not include the server GUI. (Good when deploying to a headless server.)
 * `-DTOOLS=on`: Compile additional tools (dprectool)
 * `-DCMAKE_BUILD_TYPE=debug`: Compile a debugging version
 * `-DINITSYS=systemd`: enable systemd socket activation and logging support for the dedicated server

### Quick build & packaging scripts

Scripts for building and packaging Drawpile for Linux (AppImage), Windows and OSX can be found in the `pkg` subdirectory.
Usage instructions are found in the respective README files.

The AppImage and Windows scripts use Docker and will automatically download the dependencies and set up the build environment. (The Windows version is crosscompiled with GCC.)

The Mac build script must be run on OSX. A script for downloading and installing the dependencies is also provided.

## Installing dependencies


### Linux dependencies

Install the dependencies using the distribution's package manager:

* Arch Linux: `pacman -S qt5-base cmake gcc karchive kdnssd giflib miniupnpc`
* Debian stable: `apt-get install qtbase5-dev libgif-dev cmake g++` (note. karchive and kdnssd are not packaged in debian 8 stable)
* Ubuntu 14.04: `apt-get install qtbase5-dev qtmultimedia5-dev libqt5svg5-dev libminiupnpc-dev libgif-dev cmake qttools5-dev qttools5-dev-tools` (karchive is not packaged in ubuntu 14.04.) You can get kdnssd by install `kdelibs5-dev` but that will pull in a lot of packages.
* Ubuntu 16.04: same as above, but `libkf5archive-dev libkf5dnssd-dev` are available (note: Qt version is 5.5)

### Windows dependencies (MinGW)

First:

* Install Qt Creator, MinGW and the latest Qt version using the online installer from qt.io
* Install cmake
* Add gcc and cmake binary directories to your PATH environment variable

For convenience when building the dependencies, set the variable QTPATH to point to your Qt installation:

    SET QTPATH=C:\qt\5.7\mingw53_32

Next, download the sources for the required KF5 libraries.

#### cmake-extra-modules

This is needed to build KArchive and other KF5 modules. Drawpile itself does not use it.

Unpack cmake-extra-modules, open the command prompt and execute:

    cd (path to ecm)
    cmake . -DCMAKE_INSTALL_PREFIX=%QTPATH% -G "MinGW Makefiles"
    mingw32-make install

#### karchive

After installing ecm, you can build karchive:

    cd (path to karchive)
    mkdir build
    cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=%QTPATH% -DCMAKE_PREFIX_PATH=$QTPATH -G "MinGW Makefiles" -DZLIB_LIBRARY:FILEPATH=C:\Qt\tools\mingw530_32\lib\libz.a
    mingw32-make
    mingw32-make install

When deploying, remember to copy the libkarchive DLL from the build/bin directory to Drawpile's folder!

#### KDNSSD

(This one is optional. If left out, the local server discovery feature will not be enabled.)

(Note: There is an easier way to do this. Instead of linking directly to Bonjour, you can link
to [dnssd_shim](https://github.com/callaa/dnssd_shim) instead. See the `pkg/win` directory for details.)

Install [Bonjour SDK for Windows](https://developer.apple.com/bonjour/index.html)

First, we must convert the MSVC library to a GCC compatible one. These instructions are
based on the answer to this stackoverflow question: http://stackoverflow.com/questions/4341179/adding-bonjour-dns-sd-h-library-to-qt-in-windows

You need the `reimp` command, which is part of [MinGW utils](http://sourceforge.net/projects/mingw/files/MinGW/Extension/mingw-utils/)
(Note. Version 0.4-1 gave me a "invalid or corrupt import library error" but 0.3 version worked.
This one also seems to work: http://sourceforge.net/projects/delugebuilds/files/utilities/mingw-utils/)

You need the following files: dnssd.lib (from Bonjour SDK\Lib\Win32), dnssd.dll (from c:\windows\system32) and
dnssd.h (from Bonjour SDK\include)

Copy the libraries to somewhere where you have write access and run:

    reimp dnssd.lib

This will produce a file named `DLLStub.obj`. Next, run:

    gendef dnssd.dll

Assemble the .a file:

    dlltool -k -d dnssd.def -l libdns_sd.a

Copy `libdns_sd.a` to MinGW's library path (e.g. your Qt installation's lib directory.)

Before compiling KDNSSD, the following changes must be made:

    src/mdnssd-remoteservice.cpp:  replace #include <netinet/in.h> with #include <Winsock2.h>
                                   add DNSSD_API to domain_callback declaration
    
    src/mdnssd-publicservice.cpp:  replace #include <netinet/in.h> with #include <Winsock2.h>
                                   add DNSSD_API to publish_callback declaration
    
    src/mdnssd-servicebrowser.cpp: add DNSSD_API to query_callback declaration
    
    src/CMakeLists.txt:            add ws2_32 to target_link_libraries

Build KDNSSD

    mkdir build
    cd build
    cmake .. -DCMAKE_BUILD_PREFIX=%QTPATH% -DCMAKE_PREFIX=%QTPATH% -DDNSSD_INCLUDE_DIR=$BONJOURSDK_INCLUDE_DIR
    mingw32-make
    mingw32-make install

(Replace `$BONJOURSDK_INCLUDE_DIR` with the path to the `include` directory of the Bonjour SDK installation.)

For some reason, cmake complains about missing `DNSServiceRefDeallocate`. I haven't yet figured out how to
fix it properly, but you can bypass it by taking out the `DNSSD_FUNCTION_FOUND` check from `FindDNSSD.cmake`

As with karchive, remember to copy the DLL file from build/bin to the deployment folder!

#### GIFLIB

Building GIFLIB the right way requires a full MSYS install since it uses autotools as the build system.
Luckily, it is very simple to build manually.

Unpack the archive, open a command shell and run:

    cd lib
    gcc -c *.c
    ar rcs libgif.a *.o

Copy `libgif.a` to mingw's library directory and `gif_lib.h` to the include directory.

#### MiniUPnP

Unpack miniupnpc and run `mingw32make.bat`

Copy libminiupnpc.a to Qt's lib directory and all the .h files to a directory named `miniupnpc` under Qt's include directory.

### Windows dependencies (Visual Studio)

First:

* Install Visual Studio (free community edition works fine)
* Install Qt Creator, and the latest Qt version using the online installer from qt.io
* Install cmake
* Add cmake binary directory to your PATH environment variable

Download the source code for the dependecies.

Launch *Visual Studio Command Prompt* from the *Tools* menu. Enable 64 bit mode by entering:

    cd "\Program Files (x86)\Microsoft Visual Studio 12.0\VC"
    vcvarsall amd64

`%QTPATH%` is the path to your (compiler specific) Qt installation.

#### cmake-extra-modules

    cd (path to ecm)
    cmake . -DCMAKE_INSTALL_PREFIX=%QTPATH% -G "NMake Makefiles"
    nmake install

#### zlib

Unpack zlib sources and run:

    nmake /f win32/Makefile.msc
    copy zlib.lib %QTPATH%/lib
    copy zlib.h %QTPATH%/include
    copy zconf.h %QTPATH%/include

#### karchive

    cmake .. -DCMAKE_INSTALL_PREFIX=%QTPATH% -DCMAKE_PREFIX_PATH=%QTPATH% -G "NMake Makefiles"
    nmake
    nmake install

#### kdnsd

TODO (should be easier since there is no need to convert library types)

#### libgif

TODO

#### miniupnpc

TODO

### OSX dependencies

Install Xcode and Xcode command line tools to get the C++ compiler. Install cmake (e.g. from [MacPorts](http://macports.org))

Note: The steps below are automated by the `pkg/mac/install-deps.sh` script.

Download the source code to the latest KF5 frameworks.

`$QTPATH` is the path to the Qt installation, e.g. `QTPATH=~/Qt/5.4/clang_64`.

First, install **extra-cmake-modules**:

    $ tar xfvz extra-cmake-modules-5.9.0.tar.xz
    $ cd extra-cmake-modules-5.9.0
    $ cmake -DCMAKE_INSTALL_PREFIX=$QTPATH
    $ make
    $ make install

Next, install **karchive**:

    $ tar xfvz karchive-5.9.0.tar.xz
    $ cd karchive-5.9.0
    $ mkdir build
    $ cd build
    $ cmake .. -DCMAKE_PREFIX_PATH=$QTPATH -DCMAKE_INSTALL_PREFIX=$QTPATH
    $ make
    $ make install

Note. To maintain compatibility with OSX 10.8, remove LZMA support. (Just remove the lines that search for that library in CMakeLists.txt)

**KDNSSD** is installed in the same way as KArchive.

Unpack **GIFLIB** sources and compile:

    $ ./configure --prefix=$QTPATH
    $ make
    $ make install

Unpack **miniupnpc** and install:

    $ INSTALLPREFIX=$QTPATH make install
    
