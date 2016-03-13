Building Drawpile on Debian Sid:
---
apt-get install build-essential cmake git qt5-default libkf5archive-dev libqt5svg5-dev qtmultimedia5-dev<br>
mkdir ~/.local/src<br>
cd ~/.local/src<br>
git clone https://github.com/callaa/Drawpile.git<br>
cd Drawpile<br>
mkdir build && cd build<br>
cmake ..<br>
make<br>
sudo make install # (Optional)<br>
***
If you want to make the debug build, only build the server, or have built Qt, use cmake options:<br>
cmake -DCMAKE_BUILD_TYPE=debug -DCLIENT=off -DCMAKE_PREFIX_PATH=/usr/local/Qt-5.3.1 -DCMAKE_INSTALL_RPATH:STRING="/usr/local/Qt-5.3.1/lib" ..