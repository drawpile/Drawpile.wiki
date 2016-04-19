## Building Drawpile

To compile the client, you will need:

* [Qt 5](http://qt.io) development libraries
* These [KDE Frameworks 5](http://download.kde.org/stable/frameworks/) libraries:
   * KArchive (bundled, but use external library if possible)
   * KDNSSD (optional, enables local server discovery)
* [GIFLIB](http://sourceforge.net/projects/giflib/) (optional, enables animated GIF export)
* [QtColorPicker](https://github.com/mbasaglia/Qt-Color-Picker) (bundled, but external library is used if available)
* [MiniUPnP client library](http://miniupnp.free.fr/) (optional, enables automatic port forwarding)
* [cmake](http://www.cmake.org/)
* g++ or clang


After the dependencies are installed (see below for instructions), Drawpile can be built the same way on all platforms.

### Building with Qt Creator

Open the root `CMakeLists.txt` file with Qt Creator and press Build.

### Building from the command line

Create a build directory and run cmake there:

    mkdir build
    cd build
    cmake ..
    make

If Qt was not installed as a system library, you may need to tell CMake where to find it. For example:

    cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.4/clang_64

Some useful cmake arguments you can use:

 * `-DCLIENT=off`: Compile only the server
 * `-DTOOLS=on`: Compile additional tools (dprect2txt)
 * `-DCMAKE_BUILD_TYPE=debug`: Compile a debugging version
 * `-DINITSYS=systemd`: enable systemd socket activation and logging support for the dedicated server

## Installing dependencies


### Linux dependencies

Install the dependencies using the distribution's package manager:

* Arch Linux: `pacman -S qt5-base cmake gcc karchive kdnssd giflib miniupnpc`
* Debian stable: `apt-get install qtbase5-dev libgif-dev cmake g++` (note. karchive and kdnssd are not packaged in debian 8 stable)
* Ubuntu 14.04: `apt-get install qtbase5-dev qtmultimedia5-dev libqt5svg5-dev libminiupnpc-dev libgif-dev cmake qttools5-dev qttools5-dev-tools` (karchive is not packaged in ubuntu 14.04.) You can get kdnssd by install `kdelibs5-dev` but that will pull in a lot of packages.

### Windows dependencies

First:

* Install Qt Creator, MinGW and the latest Qt version using the online installer from qt.io
* Install cmake
* Add gcc and cmake binary directories to your PATH environment variable

Next, download the sources for the required KF5 libraries.

#### cmake-extra-modules

This is needed to build KArchive and other KF5 modules. Drawpile itself does not use it.

Unpack cmake-extra-modules, open the command prompt and execute:

    cd (path to ecm)
    cmake . -DCMAKE_INSTALL_PREFIX=$QTPATH -G "MinGW Makefiles"
    mingw32-make install

#### karchive

After installing ecm, you can build karchive:

    cd (path to karchive)
    mkdir build
    cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=$QTPATH -DCMAKE_PREFIX_PATH=$QTPATH -G "MinGW Makefiles" -DZLIB_LIBRARY:FILEPATH=$QTPATH\lib\libz.a -DZLIB_INCLUDE_DIR:PATH=$QTPATH\include
    mingw32-make
    mingw32-make install

(Replace `$QTPATH` with the path to the Qt MinGW installation, e.g. `C:\Qt\5.4\mingw491_32`.)
When deploying, remember to copy the libkarchive DLL from the build/bin directory to Drawpile's folder!

#### KDNSSD

(This one is optional. If left out, the local server discovery feature will not be enabled.)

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
    cmake .. -DCMAKE_BUILD_PREFIX=$QTPATH -DCMAKE_PREFIX=$QTPATH -DDNSSD_INCLUDE_DIR=$BONJOURSDK_INCLUDE_DIR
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

TODO

### OSX dependencies

Install Xcode and Xcode command line tools to get the C++ compiler. Install cmake (e.g. from [MacPorts](http://macports.org))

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
    
