# Note: Outdated

This page has been superceded by [`readme/LinuxBuild.md`](https://github.com/xournalpp/xournalpp/blob/master/readme/LinuxBuild.md).

# Dependencies
To install and compile xournalpp from source you need the following debian packages:

* pkg-config
* libgtk2.0-dev
* libpoppler-dev
* libpoppler-glib-dev
* libpoppler-private-dev (it contains poppler-config.h)
* intltool
* libglade2-dev
* librsvg2-dev
* liblcms2-dev
* libopenjpeg-dev
* libjpeg-dev
* libboost-all-dev
* dvipng
* libglibmm-2.4-dev

```bash
sudo apt-get install pkg-config libgtk2.0-dev libpoppler-dev libpoppler-glib-dev libpoppler-private-dev intltool libglade2-dev librsvg2-dev liblcms2-dev libopenjpeg-dev libjpeg-dev libboost-all-dev dvipng libglibmm-2.4-dev
```
I tried to build poppler and boost from source together with xournalpp but it failed every time. Probably because the sources of poppler and boost are too new and you will get problems with other dependencies.

I am not sure if every package is really needed because I tried a lot. Possibly it is enough to have the libs of poppler and boost installed. Please check it out and edit this page.

# Install
So if you have installed the packages from above you can run `cmake` with the default properties to compile xournalpp.
 
```bash
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
mkdir build
cd build
cmake .. # or use cmake-gui .. to customize your build more comfortable
make
make install
make desktop-install
```

Then you will find the bin in `build/src/xournalpp`. 
The `make desktop-install` command will create a starter in your menu.