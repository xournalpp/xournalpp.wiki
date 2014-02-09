### Binaries
See <a href="https://github.com/xournalpp/xournalpp/releases">releases</a> for Debian binaries.

### Install from Source

#### Debian Live CD
Since the live CD has a few packages already installed by default, we only need to do the following:
```bash
sudo apt-get install git automake intltool libgtk2.0-dev librsvg2-dev libglade2-dev liblcms-dev libjpeg-dev libopenjpeg-dev libtool
git clone https://github.com/xournalpp/xournalpp
cd xournalpp
git checkout glib_new
autoreconf
./configure
make
sudo make install
```
This will install the version without mathtex. Use ```./configure --enable-mathtex``` to get mathtex support (you will need a working texlive install).