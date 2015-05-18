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
Newest version (for now `string_new`) of Xournal++ is built using CMake, as it has very convenient and transparent structure comparing with AutoTools. It can still have some issues, but in general it should compile flawlessly.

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
   - **PATH** – here you can specify alternative location of these binaries

   It's worth mentioning, that there are also some hidden options, which are shown when `Advanced` is checked. However they shouldn't be modified, if you don't know what you're really changing – it can result in unexpected behavior – please don't report bugs if you've made such changes.

4. TODO

## Autotools
TODO