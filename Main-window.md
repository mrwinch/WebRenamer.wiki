WebRenamer is composed of a main window where user can drag or open files and some minor windows: the most important of them, is the configuration window. In this page, we will see the main window and how it works.
WebRenamer can works in two modes: in TV Show mode, the software will search and rename files that contain TV Shows.
In Film mode, WebRenamer will search and rename files that contain movies. The modes is clearly showed with different background color and different bottom right icon.[Go to How it works](#how-it-works)
|TV Show mode|Film mode|
|---|---|
|![TV Show](./Images/TVShowMode.png)|![Film](./Images/FilmMode.png)|


In both mode, software will show the same buttons: this buttons are enabled/disabled depending on the task executed. 

## Main window buttons
Below, you will find the buttons and their function
|Button|Function|
|---|---|
|![New scan](./Images/GUI/NewScan_64x64.png)|Prepare software for a new scan|
|![Scan directory](./Images/GUI/OpenDir_64x64.png)|Open a directory and scan for all compatible files inside it|
|![Scan files](./Images/GUI/OpenFiles_64x64.png)|Open a dialog in which choose some files to rename|
|![Rename all files](./Images/GUI/Rename_64x64.png)|Rename all the files following indication in grid|
|![Configuration](./Images/GUI/Conf_64x64.png)|Open the configuration window (see [Configuration](https://github.com/mrwinch/WebRenamer/wiki/Configuration))|
|![Credits](./Images/GUI/Info_64x64.png)|Open the information/credits window|
|![Exit](./Images/GUI/Exit_64x64.png)|Exit software|


***

## How it works?
Well, after some words on the main window, the question is: how can I rename my files? First of all, you have to decide if you want to rename a TV show or a film and set WebRenamer in the right mode: to do this, you have only to click on the big icon on the right bottom corner to switch from a mode to the other.

After that, you can rename your files. You have two way to do it:
* selecting them in other software and dragging them in main window
* opening a directory or selecting same files

After executed one of this operation, you will move to the rename grid where the software will do its work

|![Rename grid](./Images/RenanmeTest.png)|
|---|
|**Rename grid**|

As you can see, this grid will show some column: each column has a meaning

* source file: show the file you move or choose to rename
* check box column: this column is used to select a file. When a box is checked, the row with the box is selected
* image/status column: this column show an icon for the status of renaming process about this row (for more details see [Icon status](#icon-status-for-files))
* renamed file: show the final name for the file

## Too many choices?
A server can offer several choices for the same search: what should WebRenamer do? Well, it ask your help: a dialog will appear with the candidates for the search done
|![Candidate](./Images/Candidate1.png)|![Candidate big](./Images/Candidate2.png)|
|---|---|
|**Search candidates**|**Bigger image of a candidate**|

You can choose a candidate or refuse them with the button on the bottom of the window: if you refuse the candidates, WebRenamer will search with another data source if available or it show a dialog (if no other source is available). Some information about the candidate is showed for each ones: if move the mouse the candidates poster, the image became bigger so you can see better the candidates poster.

## Icon status for files
Software pass several step in order to rename a file: this step is showed using an icon in the file row. Below, you will find the possible icons and an explanation about them

|Icon|Meaning
|:---:|---|
|![Error](./Images/GUI/Error.png)|An error is occured during file renaming|
|![Ok](./Images/GUI/Ok.png)|Renaming process completed successfully|
|![Wait](./Images/GUI/Pause.png)|Renaming process in execution|
|![Question](./Images/GUI/Question.png)|Retrieving information from server (data ID)|
|![Undo](./Images/GUI/Undo.png)|The original file name has been restored|
|![Execute](./Images/GUI/Play.png)|~~Renaming operation executed~~|
|![Attention](./Images/GUI/Attention.png)|There's another file with the same name: the software will not rename the source file|




