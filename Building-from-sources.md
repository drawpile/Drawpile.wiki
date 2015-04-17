## Dependencies

To compile the client, you will need:

* Qt 5 development libraries
* KF5 KArchive (bundled, but use external library if available)
* QtColorPicker (bundled, but use external library if available)
* cmake
* g++

### Arch Linux

Install the dependencies with `pacman -S qt5-base cmake gcc karchive`

### Windows

Install Qt Creator and the latest Qt version using the online installer from [qt.io](http://qt.io).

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

## Compiling

### Linux

Create a build directory and run cmake there:

    mkdir build
    cd build
    cmake ..
    make

### Windows

Open the root CMakeLists.txt file with QtCreator and press build.

If cmake complains about missing zlib, you need to set the zlib path explicitly:

    -DZLIB_LIBRARY:FILEPATH="C:\Qt\Tools\mingw48_32\lib\libz.a" -DZLIB_INCLUDE_DIR:PATH="C:\Qt\Tools\mingw48_32\include"

### OSX

Compile the same way as under Linux or Windows. When building from the command line,
you may need to specify Qt's root directory explicitly. For example:

    cmake .. -DCMAKE_PREFIX_PATH=~/Qt/5.4/clang_64
