# OUTDATED

### Binaries
See <a href="https://github.com/xournalpp/xournalpp/releases">releases</a> for Debian binaries.

### Install from Source

#### Debian Live CD
Since the live CD has a few packages already installed by default, we only need to do the following:
```bash
sudo apt-get install git automake intltool libgtk2.0-dev librsvg2-dev libglade2-dev liblcms-dev libopenjpeg-dev libtool
git clone https://github.com/xournalpp/xournalpp
cd xournalpp
git checkout glib_new
autoreconf
./configure --without-libjpeg
make
sudo make install
```
As of February 9 2014, before the autoreconf step you will have to remove libjpeg from the compilation as per issue [#50](https://github.com/xournalpp/xournalpp/issues/50). See [installation on Ubuntu Saucy](https://github.com/xournalpp/xournalpp/wiki/Ubuntu-13.10-Saucy-Salamander) for details. The relevant line is to change ```--enable-libjpeg``` to ```--disable-libjpeg``` in ```src/pdf/popplerdirect/workaround/workaround.sh.in```.
This will install the version without mathtex. Use ```./configure --enable-mathtex``` to get mathtex support (you will need a working texlive install).