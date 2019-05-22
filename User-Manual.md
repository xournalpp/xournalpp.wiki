This manual is a draft and a work in progress. If you have the time you can help write some paragraphs ;-)

# Introduction
Xournal++ is a notetaking and PDF annotation tool that is based on Xournal but written from scratch in C++, using GTK3 instead of GTK2.

It supports pressure sensitive pens (e.g. Wacom), text input, image input, LaTeX formula entry as well as a number of other useful features such as shape recognition and layers.

Feel free to report any bugs you encounter or make feature requestss on our [Issue Tracker](https://github.com/xournalpp/xournalpp/issues). You're also welcome to [submit pull requests](https://github.com/xournalpp/xournalpp/pulls).

# General Usage

A typical Xournal++ workflow looks like the following:
1. Use the `File` menu to load an existing Xournal++ project, create a new document, or load a PDF file.
2. Annotate or markup the document using one of the tools in the toolbar, such as the Stroke tool, the Text tool, or the Image tool.
3. Save periodically.
4. If needed, export the document as a PDF file.

# Tools
## Handwriting Tools
### Pen

The **Pen** tool allows you to draw lines on the document. It supports mouse input, as well as pressure-sensitive styluses (e.g. with a graphics tablet).

### Highlighter

### Eraser

The **Eraser** tool can remove strokes or parts of strokes. It has three modes:
1. **Standard**: remove parts of strokes that the cursor moves over.
2. **Whiteout**: paint a white stroke.
3. **Delete Stroke**: remove the entirety of any stroke that the cursor touches.

## Object Tools
### Text

The **Text** tool inserts text (objects) onto the document. To do so, click anywhere on the document to begin editing. Any existing text objects can be altered by clicking on them with the text tool.

A text object's color and font can be customized by clicking the corresponding buttons in the toolbar.

### Image

The **Image** button inserts an image onto the document. Clicking on the Image button will bring up a file dialog, which will allow you to choose which image you want to insert.

An image can be repositioned or resized with one of the selection tools.

### LaTeX

The **LaTeX** button inserts a LaTeX formula onto the document. Note that the LaTeX feature requires a working version of LaTeX to be installed on your computer (specifically, the feature needs to be able to call `pdflatex`).

Clicking on the LaTeX button will bring up a dialog which will allow you to type in a formula. A preview will be displayed in the center of the dialog, which will updating as you type and indicate whether your formula is valid. Once you are done, you can click the OK button to insert the LaTeX onto the document; the rendered formula will appear at the top-left corner of the current page.

## Selection and Movement Tools

### Selection

### Vertical Space

### Hand

## Snapping

# Menu Entries
## File
The **File** menu has the usual entries along with an **Annotate PDF** option which allows you to open a PDF and draw on top, and an **Export PDF** option that allows you to save your document as a PDF.

## Edit
The **Edit** menu is also pretty standard, with a **Find** function that allows you to search in any text, as well as a **Preferences** dialog.

## View

## Navigation

## Journal
The **Journal** menu allows you to configure settings for the document that is currently being edited.

## Tools

## Help

![](https://github.com/xournalpp/xournalpp/blob/string_new/development/documentation/wiki/Xournalpp.png)