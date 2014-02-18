### Binaries
Check the [releases](https://github.com/xournalpp/xournalpp/releases) page for Saucy binaries.


### Install from Source

First, prepare the operating system with the necessary packages needed. The initial apt-get command will probably take quite a while and use about 500Mb of space (this is because we are installing mathtex, which requires latex, which is quite a large package). If you are space-conscious, just remove the ```mathtex``` package from apt-get and configure without ```--enable-mathtex```.

```bash
sudo apt-get install libgtk2.0-dev libfontconfig-dev libpng-dev libjpeg-turbo8-dev \
                     automake git mathtex libglade2-dev librsvg2-dev liblcms-dev intltool libtool
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
git checkout glib_new

autoreconf
./configure --enable-mathtex
```
At this point you will have to edit the line in ```src/pdf/popplerdirect/workaround/workaround.sh.in``` that contains the command ```--enable-libopenjpeg```. Remove those words from that command. Then,
```
autoreconf
./configure --enable-mathtex
make
```
Note that this OS provides a choice only between libjpeg-dev and libjpeg-turbo8-dev. There is no libopenjpeg-dev. I tried using libjpeg-turbo8-dev in order to simulate some systems which don't have a libjpeg-dev (independent JPEG) library package (i.e. Arch).


You may launch the program by running ```xournalpp``` from the src directory, or you may perform ```sudo make install``` to install the program into your search path.

If the Add/Edit Tex command doesn't work because you haven't done a ```sudo make install``` you can build it from scratch with:

```bash
sudo apt-get remove mathtex
cd xournalpp/src/mathtex
cc mathtex.c -DLATEX=\\"$(which latex)\\"  \
              -DDVIPNG=\\"$(which dvipng)\\"  \
              -o mathtex.cgi
sudo cp mathtex.cgi /usr/bin/mathtex-xournalpp.cgi
```

I haven't tested mathtex on this install, so if you find discrepancies let me know!