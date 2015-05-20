# OUTDATED

### Install from Source

If you are space-conscious, just remove the configure without ```--enable-mathtex```.

```bash
sudo apt-get install pkg-config libgtk2.0-dev libpoppler-dev libpoppler-glib-dev intltool libglade2-dev librsvg2-dev liblcms-dev libopenjpeg-dev libjpeg-dev
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
git checkout addpoppler
./configure --enable-mathtex && make
sudo make install
```

### Binaries
See <a href="https://github.com/xournalpp/xournalpp/releases">releases</a> for Debian Jessie (i386 only at this time) binaries.