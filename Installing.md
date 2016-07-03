On this page you can find **the most recent** installation manual.

# Installing from source
In general it's probably the most frequent way you'll install Xournal++, as there are pretty much no recent packages in repositories.

First of all you should clone this repository:
```bash
git clone http://github.com/xournalpp/xournalpp.git
cd xournalpp
```

Now you probably have to choose correct branch. It'd be excellent if there was one single version for every configuration, but we're working on it :)

Currently making any kind of branch list is pretty much impossible, as it's in real mess at the moment. This section will be filled after some cleanup in this matter.

## CMake
Newest version (for now `development`) of Xournal++ is built using CMake, as it has very convenient and transparent structure comparing with AutoTools. It can still have some issues, but in general it should compile flawlessly.

Here is the process of building with CMake:

1. Create build directory – here will be placed all build files (except of poppler) without making mess in main repo:

   ````bash
   mkdir build
   cd build
   ````

2. For basic configuration it's all what you have to do:

   ````bash
   cmake ..
   ````

   This command will generate all needed Makefiles in `build` directory.

3. If you'd like to customize Xournal++ configuration you can tinker with cmake `-D` parameter, but it's much more convenient to execute:

   ````bash
   cmake-gui ..
   ````

   Here you can configure all aspects of Xournal++ build.
   ![cmake-gui](http://i.imgur.com/EYwXMuL.png)

   There are few configuration categories (grouping can be activated with `Grouped` checkbox):
   - **ENABLE** – basic stable features support
   - **UNSTABLE** – unstable, in development features
   - **DEV** – development options, which in most cases should be leaved as they are
   - **TEST** – optional features of CppUnit tests
   - **BUILD** – build dependency libraries and link them statically
   - **EXT** – add dependency basing on precompiled deb packages (UNIX only)
   - **PATH** – here you can specify alternative location of these binaries

   Some of these categories, or some single settings can be unavailable from beginning – they may depend on some other config flags (ie. to enable entire `TEST` group, first of all you have to enable `ENABLE_CPPUNIT`)

   It's worth mentioning, that there are also some hidden options, which are shown when `Advanced` is checked. However they shouldn't be modified, if you don't know what you're really changing – it can result in unexpected behavior – please don't report bugs if you've made such changes.

   All custom options are listed in `README` file under `cmake` directory.

   After making all changes you should click `Generate` button to generate Makefiles. In console you can see all configuration steps and at the ending some general info about used features.

   Now you can close cmake-gui.

4. Now it's time for real building :)

   To do this you have just to execute ````make```` in build directory. You can also specify single target:
   - **xournalpp** – main executable (found in `build/src` dir)
   - **xournal-thumbnailer** – thumbnailer used to extract thumbnails from .xoj files (found in `build/src/xoj-preview-extractor`)
   - **xournalpp-test** – CppUnit testing binary, which should be executed after any kind of source edit (found in `build/test`)
   
   Other binary targets are used for internal building support:
   - **xournalpp-core** – used by `xournalpp` and `xournalpp-test` targets
   - **util** – util static library (from path `src/util`) used by `xournalpp` and `xournalpp-test` targets
   - **poppler** – static poppler library
   - **mathtex-xournalpp.cgi** – when `ENABLE_MATHTEX`; binary used by Xournal++ to generate MathTeX images

   If you have multicore processor you can build with `make -jN` where N is number of simultaneous jobs. Please keep in mind, that building poppler with this setting may lead to some errors, so it's better to do it this way:

   ````bash
   make poppler
   make -jN
   ````

5. To install entire package execute:
   
   ````bash
   sudo make install
   ````

   It'll install all needed files (of course without `xournalpp-test`) including translations, all needed resources and mathtex if enabled.

   To install Xournal++ desktop files (including thumbnail generator) execute:

   ````bash
   sudo make desktop-install
   ````

## Autotools
TODO