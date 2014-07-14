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
