Here's how I got it to build-- this is non-optimal, but it works:
> Debian Sid:
> apt-get install build-essential qt5-default git cmake kdelibs5-dev
> apt-get build-dep krita
> mkdir ~/code
> cd ~/code
> git clone https://github.com/callaa/Drawpile.git
> cd Drawpile
> mkdir build
> cd build
> cmake ..
> make
> sudo make install
