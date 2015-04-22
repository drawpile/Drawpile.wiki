## Installing dependencies

To compile the client, you will need:

* Qt 5 development libraries
* KF5 KArchive (bundled, but use external library if available)
* KF5 KDNSSD (optional)
* QtColorPicker (bundled, but use external library if available)
* cmake
* g++ or clang

### Linux

Install the dependencies using the distribution's package manager:

* Arch Linux: `pacman -S qt5-base cmake gcc karchive kdnssd`

### Windows

First:

* Install Qt Creator and the latest Qt version using the online installer from [qt.io](http://qt.io).
* Install [cmake](http://www.cmake.org/).
* Include gcc and cmake binary directories in your PATH environment variable.

Next, download the source code to the latest [KF5 frameworks](http://download.kde.org/stable/frameworks/).

Unpack cmake-extra-modules, open the command prompt and execute:

    cd (path to ecm)
    cmake .. -DCMAKE_INSTALL_PREFIX=$QTPATH -G "MinGW Makefiles"
    mingw32-make install

After installing ecm, you can build karchive:

    cd (path to karchive)
    mkdir build
    cd build
    cmake .. -DCMAKE_INSTALL_PREFIX=$QTPATH -DCMAKE_PREFIX_PATH=$QTPATH -G "MinGW Makefiles" -DZLIB_LIBRARY:FILEPATH=$QTPATH\lib\libz.a -DZLIB_INCLUDE_DIR:PATH=$QTPATH\include
    mingw32-make
    mingw32-make install

(Replace `$QTPATH` with the path to the Qt MinGW installation, e.g. `C:\Qt\5.4\mingw491_32`.)

TODO: building DNSSD
### OSX

Install Xcode and Xcode command line tools to get the C++ compiler. Install cmake (e.g. from [MacPorts](http://macports.org))

Download the source code to the latest [KF5 frameworks](http://download.kde.org/stable/frameworks/).

`$QTPATH` is the path to the Qt installation, e.g. `QTPATH=~/Qt/5.4/clang_64`.

First, install `extra-cmake-modules`:

    $ tar xfvz extra-cmake-modules-5.9.0.tar.xz
    $ cd extra-cmake-modules-5.9.0
    $ cmake -DCMAKE_INSTALL_PREFIX=$QTPATH
    $ make
    $ make install

Next, install `karchive`:

    $ tar xfvz karchive-5.9.0.tar.xz
    $ cd karchive-5.9.0
    $ mkdir build
    $ cd build
    $ cmake .. -DCMAKE_INSTALL_PREFIX=$QTPATH -DCMAKE_INSTALL_PREFIX=$QTPATH
    $ make
    $ make install

KDNSSD is installed in the same way as KArchive.

## Building Drawpile

### Linux

Create a build directory and run cmake there:

    mkdir build
    cd build
    cmake ..
    make

### Windows

Open the root CMakeLists.txt file with QtCreator and press build.

### OSX

Compile the same way as under Linux or Windows. When building from the command line,
you may need to specify Qt's root directory explicitly. For example:

    cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.4/clang_64
