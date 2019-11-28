# Autosaves
## Where are autosaves located?

There are two possible places. If you were working on an already-existing file, it should be in the same folder as the file, with the same name but `~` added to the end (example: `foo.xopp` is autosaved as `foo.xopp~`. Otherwise, the autosave will be located in `~/.xournalpp/autosave`.

# Crashes
## Why is Xournal++ crashing on Kubuntu when I open a file dialog?

Try installing `gnome-icon-theme`. See [this issue](https://github.com/xournalpp/xournalpp/issues/1347) for more information.

# Files and icons
## Why aren't thumbnails appearing?

If you are using the Nautilus file manager, you may be a [victim of a bug in Nautilus](http://www.bernaerts-nicolas.fr/linux/74-ubuntu/360-ubuntu-nautilus-external-thumbnailer-failure).