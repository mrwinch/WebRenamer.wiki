This page will cover Operation History panel of configuration dialog

|![Operation history panel](./Images/OperationHistory.png)|
|---|
|**Operation history panel**|

In WebRenamer, an operation is a single file renaming task: operations are groups and showed in records. A record, reflects your work with WebRenamer: for example, if you rename 4 files in a time, software will create a record with 4 operations. From this panel, you can revert one or more operation to restore original file name.

The upper tree list, shows last records with date and time: selecting a record, you can see how many operations have been executed in that moment. Single operations, are listed in the bottom part of the panel: the grid show original file name (source file) and final name (destination file). Files can be selected using check box at the left side of each row.

Original file name, can be restored using the button Restore selected: this will show a dialog, where user can choose the directory where file (with destination name) are placed. WebRenamer, will search in this directory for files with destination name: if found, software will rename them with original name.

You can also remove record from history: pushing Remove selected button, will show a dialog where user can confirm or not, to delete a single record.

You can also decide to remove record older than some days: to do that, you have to check the "Remove record older..." and choose how many days you want to maintain in history.