### Install from Source

#### Debian Live CD
Since the live CD has a few packages already installed by default, we only need to do the following:
```bash
sudo apt-get install git automake intltool libgtk2.0-dev librsvg2-dev libpoppler-glib-dev libglade2-dev
git clone https://github.com/xournalpp/xournalpp
cd xournalpp
autoreconf
./configure
make
sudo make install
```
This will install the version without mathtex.

#### General Debian System
First, prepare the operating system with the necessary packages needed. The initial apt-get command will probably take quite a while and use about 500Mb of space (this is because we are installing mathtex, which requires latex, which is quite a large package). If you are space-conscious, just remove the ```mathtex``` package from apt-get and configure without ```--enable-mathtex```.

```bash
sudo apt-get install libopenjpeg-dev libgtk2.0-dev libfontconfig-dev libpng-dev libjpeg-dev \
                     automake git mathtex libglade2-dev librsvg2-dev liblcms-dev intltool
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
./configure --enable-mathtex && make
```
You may launch the program by running ```xournalpp``` from the src directory, or you may perform ```sudo make install``` to install the program into your search path. In order for LaTeX to work, you will either have to symlink your regular mathtex package into /usr/bin/mathtex-xournalpp.cgi or else use ```make install``` in order to set that up with the internally compiled version.


### Binaries
See <a href="https://github.com/xournalpp/xournalpp/releases">releases</a> for Debian (x86_64 only at this time) binaries.