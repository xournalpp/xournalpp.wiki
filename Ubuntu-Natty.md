# OUTDATED

### Install from Source

This is done in the same manner as <a href="http://github.com/xournalpp/xournalpp/wiki/Mint-15-%28Ubuntu-Raring%29/">Mint-15 (Ubuntu Raring)</a>, but with some minor roadblocks. For the initial apt-get command you may need to update your sources.list file to use the old-releases instead of the standard archive.ubuntu.com because this release is no longer supported. If you are space-conscious, just remove the ```mathtex``` package from apt-get and configure without ```--enable-mathtex```.

```bash
sudo apt-get install libopenjpeg-dev libgtk2.0-dev libfontconfig-dev libpng-dev libjpeg-dev \
                     automake git mathtex libglade2-dev librsvg2-dev liblcms-dev intltool
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
git checkout addpoppler
./configure --enable-mathtex && make
sudo make install
```

There is some problem with libtool in this Ubuntu variant that causes mathtex not to automatically compile. You can manually compile and install it with the following:

```bash
cd xournalpp/src/mathtex
cc mathtex.c -DLATEX=\\"$(which latex)\\"  \
              -DDVIPNG=\\"$(which dvipng)\\"  \
              -o mathtex-xournalpp.cgi
sudo cp mathtex-xournalpp.cgi /usr/local/bin/
```

### Binaries
Currently we have no precompiled binaries. These are coming soon, however.