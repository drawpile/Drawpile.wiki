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

If you want to make the debug build, only build the server, or have built Qt yourself, use cmake options:<br>
cmake -DCMAKE_BUILD_TYPE=debug -DCLIENT=off -DCMAKE_PREFIX_PATH=/usr/local/Qt-5.3.1 -DCMAKE_INSTALL_RPATH:STRING="/usr/local/Qt-5.3.1/lib" ..