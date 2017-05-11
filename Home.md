Welcome to the xournalpp wiki! Follow the links for specific installation guides or see below for a general quick install.

<a href="https://github.com/xournalpp/xournalpp/wiki/Ubuntu-13.10-Saucy-Salamander">Installation on Ubuntu Saucy</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Mint-15-(Ubuntu-Raring)">Installation on Mint 15/Ubuntu Raring</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Ubuntu-Natty">Installation on Ubuntu Natty</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Debian-Jessie">Installation on Debian Jessie</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Linux-Mint-Debian-Edition-(Debian-Jessie)-amd64">Installation on Linux Mint Debian Edition (Debian Jessie) amd64</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Debian-Wheezy">Installation on Debian Wheezy</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Debian-Squeeze">Installation on Debian Squeeze</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Arch-20131101">Installation on Arch Linux</a>

<a href="https://github.com/xournalpp/xournalpp/wiki/Compilation-for-Mac-OS">Installation on Mac OS</a>

### Screenshots

<a href="http://i.imgur.com/awHSGG9.png"><img src="http://i.imgur.com/awHSGG9s.png">    </a> 
<a href="http://i.imgur.com/Muc4nmw.png"><img src="http://i.imgur.com/Muc4nmws.png">    </a>
<a href="http://i.imgur.com/3uxu40d.png"><img src="http://i.imgur.com/3uxu40ds.png">    </a>

### Generic Install
For now, the easiest way to compile is to clone the source:

```bash
git clone http://github.com/xournalpp/xournalpp
cd xournalpp
autoreconf && ./configure && make
./src/xournalpp
```

In order to enable the Mathtex feature, to insert LaTeX objects into your documents, you will need to add a compile flag as follows. Ensure that you have mathtex as an executable on your system (i.e. which mathtex should return something).

```
./configure --enable-mathtex && make
```

If you encounter poppler errors on compile, it's probably because your Unix system's install has a newer package of poppler (>0.12). Experimentally, you can use the branch of xournalpp with included poppler-0.12.4. You'll need to grab some dependencies, like

```bash
libpng-dev libjpeg-dev libopenjpeg-dev zlib-dev liblcms-dev
```

Then, after cloning the repository,

```bash
cd xournalpp
git checkout addpoppler
./configure --enable-mathtex && make
./src/xournalpp
```

If this returns the missing config.sub error, you have a different version of automake and should perform this:

```bash
cd src/pdf/popplerdirect/poppler-0.24.1/
autoreconf
automake --add-missing
```

### Development

Currently the main endeavour will be to port Xournalpp to GTK3 and eventually produce Mac OS/Windows builds (which may be easier then, because GTK3 contains a lot of things like GTKBuilder, a libglade alternative, that were previously separate). Please refer to [issue #4](https://github.com/xournalpp/xournalpp/issues/4) for details and TODO.