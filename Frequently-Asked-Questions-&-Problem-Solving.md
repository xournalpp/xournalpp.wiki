## Autosaves
### Where are autosaves located?

There are two possible places. If you were working on an already-existing file, it should be in the same folder as the file, with the same name but `~` added to the end (example: `foo.xopp` is autosaved as `foo.xopp~`. Otherwise, the autosave will be located in `~/.xournalpp/autosave`.

## Crashes
### Why is Xournal++ crashing on Kubuntu when I open a file dialog?

Try installing `gnome-icon-theme`. See [this issue](https://github.com/xournalpp/xournalpp/issues/1347) for more information.

## Files and icons
### Why aren't thumbnails appearing?

If you are using the Nautilus file manager, you may be a [victim of a bug in Nautilus](http://www.bernaerts-nicolas.fr/linux/74-ubuntu/360-ubuntu-nautilus-external-thumbnailer-failure).

# Common Problems and how to solve them / workarounds
## Multi Monitor Systems
### My multi monitor system on Xorg does not map my Touch and Pen Pointer to the correct position.   Xournalpp draws with an offset when second monitor is connected.
Try to map your pointer devices to the Monitor xournalpp is working on:
```bash
# get the display name with:
xrandr --query
# get the pointer devices with:
xinput list
# map the pointer devices to the display with:
xinput map-to-output <device_id> <display_name>
```
### On my Windows machine connecting to an WQHD monitor causes Xournalpp to draw on a wrong position.
This is a known issue: [#1801](../../issues/#1801), [#1773](../../issues/#1773)
This seems to caused by a custom zoom factor set in the windows display settings.
Try to set both monitors to the same scaling.
We know, this is only a workaround and we work on a solution.