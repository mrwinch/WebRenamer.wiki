# Main window
WebRenamer is composed of a main window where user can drag or open files and some minor windows: the most important of them, is the configuration window. In this page, we will see the main window and how it works.
WebRenamer can works in two modes: in TV Show mode, the software will search and rename files that contain TV Shows.
In Film mode, WebRenamer will search and rename files that contain movies. The modes is clearly showed with different background color and different bottom right icon.[Go to How it works](#how-it-works)
|TV Show mode|Film mode|
|---|---|
|![TV Show](https://github.com/mrwinch/WebRenamer/blob/master/Images/TVShowMode.png)|![Film](https://github.com/mrwinch/WebRenamer/blob/master/Images/FilmMode.png)|


In both mode, software will show the same buttons: this buttons are enabled/disabled depending on the task executed. 

## Main window buttons
Below, you will find the buttons and their function
|Button|Function|
|---|---|
|![New scan](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/NewScan_64x64.png)|Prepare software for a new scan|
|![Scan directory](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/OpenDir_64x64.png)|Open a directory and scan for all compatible files inside it|
|![Scan files](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/OpenFiles_64x64.png)|Open a dialog in which choose some files to rename|
|![Rename all files](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Rename_64x64.png)|Rename all the files following indication in grid|
|![Configuration](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Conf_64x64.png)|Open the configuration window (see [Configuration](https://github.com/mrwinch/WebRenamer/wiki/Configuration))|
|![Credits](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Info_64x64.png)|Open the information/credits window|
|![Exit](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Exit_64x64.png)|Exit software|


***

## How it works?
Well, after some words on the main window, the question is: how can I rename my files? First of all, you have to decide if you want to rename a TV show or a film and set WebRenamer in the right mode: to do this, you have only to click on the big icon on the right bottom corner to switch from a mode to the other.

After that, you can rename your files. You have two way to do it:
* selecting them in other software and dragging them in main window
* opening a directory or selecting same files

After executed one of this operation, you will move to the rename grid where the software will do its work

|![Rename grid](https://github.com/mrwinch/WebRenamer/blob/master/Images/RenanmeTest.png)|
|---|
|**Rename grid**|

As you can see, this grid will show some column: each column has a meaning

* source file: show the file you move or choose to rename
* check box column: this column is used to select a file. When a box is checked, the row with the box is selected
* image/status column: this column show an icon for the status of renaming process about this row (for more details see [Icon status](#icon-status-for-files))
* renamed file: show the final name for the file


## Icon status for files
Software pass several step in order to rename a file: this step is showed using an icon in the file row. Below, you will find the possible icons and an explanation about them

|Icon|Meaning
|:---:|---|
|![Error](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|An error is occured during file renaming|
|![Ok](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|Renaming process completed successfully|
|![Wait](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|Renaming process in execution|
|![Question](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|Retrieving information from server (data ID)|
|![Undo](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|The original file name has been restored|
|![Execute](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|~~Renaming operation executed~~|
|![Attention](https://github.com/mrwinch/WebRenamer/blob/master/Images/GUI/Attention.png)|There's another file with the same name: the software will not rename the source file|




