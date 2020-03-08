This page will explain general settings of configuration dialog.

|![General Settings](./Images/GeneralSetting.png)|
|---|
|**General settings window**|

When configuration dialog is opened, the windows show this panel as first: you can navigate in the section you want, selecting it on the left side of the dialog.

### Debug
This box allow you to select if create a debug file and what kind of information add to it: a debug file contains information about program execution and can be very helpfull in finding error or any kind of other problems.
* **Debug level**: in this box, you can choose what kind of information you will see in debug file and can have one of this value
  *  __None__: no debug is done
  *  __Error__: only errors are reported in debug file
  *  __Warning__: error and warning are inserted in file
  *  __Info__: error, warning and information on executed instructions are saved in file
  *  __Total__: all available information are inserted in file
 
  For a normal usage, "None" is a correct value for debug but for report information or any kind of other issue, a deeper debug must be selected

* **Debug in multi files**: with this option, every session of WebRenamer is saved in a different file. You can choose multi files or single file
* **Debug in single file**: a new debug file, is created every time the software is start
* **Incremental debug**: selecting this option (enabled only when single debug file is selected), debug file is not created every time WebRenamer is started. In this way, in a single file, you have log of several session of the software

### User interface
In this box, you can choose several options regard software appearance and operations
* **Remember last mode**: in this way, software will remember last mode choosen (TV mode or Film mode). Without this option, WebRenamer will start in Film mode
* **Prefered language**: this box allow user to change prefered language used in search of film and show
* **Window language**: this box allow user to change language showed in user interface. This changes, will reflect also in language used by sources to rename files (check [Software translation](https://github.com/mrwinch/WebRenamer/wiki/Software-translation) for more details about translation)
* **Automatic rename**: with this option, software will automatic rename files after found all necessary information. Without this option, user must rename files using [button](https://github.com/mrwinch/WebRenamer/wiki/Main-window#main-window-buttons) or popup menu.

