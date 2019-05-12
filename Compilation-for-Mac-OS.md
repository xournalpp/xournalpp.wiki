**Note: this document is outdated. Instead, see [`readme/MacBuild.md`](https://github.com/xournalpp/xournalpp/blob/master/readme/MacBuild.md).**

Worked on master branch, thanks to [Istarnion](https://github.com/Istarnion) ([#189](https://github.com/xournalpp/xournalpp/issues/189)):
* undef ENABLE_NLS in xournal-thumbnailer.cpp and XournalMain.cpp
* ~in InputHandler.cpp add a handcrafted abs function and replace all the calls to std::abs to that one~
* Install compiler dependences as you find them via either `brew` or `mac ports`