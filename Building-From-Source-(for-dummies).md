Here's how I got it to build-- this is non-optimal, but it works:<p>
Debian Sid:<p>
apt-get install build-essential qt5-default git cmake kdelibs5-dev <br>
apt-get build-dep krita <br>
mkdir ~/code<br>
cd ~/code<br>
git clone https://github.com/callaa/Drawpile.git<br>
cd Drawpile<br>
mkdir build<br>
cd build<br>
cmake ..<br>
make<br>
sudo make install<br>

If you're building Qt, want to make the debug build, or only build the server, you need more cmake options:
cmake -DCLIENT=off -DCMAKE_PREFIX_PATH=/usr/local/Qt-5.3.1 -DCMAKE_INSTALL_RPATH:STRING="/usr/local/Qt-5.3.1/lib" -DCMAKE_BUILD_TYPE=debug ..