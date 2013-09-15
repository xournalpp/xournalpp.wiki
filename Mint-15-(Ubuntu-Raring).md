## Install from Source

First, prepare the operating system with the necessary packages needed. The initial apt-get command will probably take quite a while and use about 500Mb of space (this is because we are installing mathtex, which requires latex, which is quite a large package). If you are space-conscious, just remove the ```mathtex``` package from apt-get and configure without ```--enable-mathtex```.

```bash
sudo apt-get install libopenjpeg-dev libgtk2.0-dev libfontconfig-dev libpng-dev libjpeg-dev \
                     automake git mathtex libglade2-dev librsvg2-dev liblcms-dev intltool
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
git checkout addpoppler
./configure --enable-mathtex && make
```