This page will cover Data Source information of configuration dialog

|![Data source information](./Images/SourceDetails_1.png)|![Data source information](./Images/SourceDetails_2.png)|
|---|---|
|Data source information - Part 1|Data source information - Part 2|

This panel contains several information, so to complete it, could be necessary scroll it using the right scroll bar.
Here a description of the fields:
* **Name**: the name of the source data
* **Description**: (optional) a short description of the source
* **Auth. required**: if check, an authentication is required to retrieve information from the source. In this case, authentication command is required
* **Prefered language**: favorite language to retrieve data
* **Source type**: it can be TV Show or Movie source
* **Use preferences**: if check, WebRenamer will remember the file you rename and next time you rename the same TV Show episode, will remember information for a faster seach of episodes data (see [preferences](https://github.com/mrwinch/WebRenamer/wiki/Preferences)). <u>It works only for TV Show</u>.

### Parameters
This grid contains parameters used in comunication with server: for more information about parameter, read [parameters](https://github.com/mrwinch/WebRenamer/wiki/Data-sources-introduction#parameters). Parameters, are organized with their name (Parameter column) and their value (Value column): to change one of them, simpley go in one row, select and then edit the contenent as you want. With the right buttons, you can add a parameter or remove it, after select one parameter.
Order of parameter is not important.

## Commands
This group box, contains data about commands manage by the source of data: for more information, check section [command lists](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation#command-lists). 
On the left side of this box, you will see a three with all commands available for the source: you can add or remove a command, with the button in the bottom left corner. Selecting a command, all information about it will showed: in particular, all the operation managed by the command, will be showed in the tab control. 
Regarding commands, this box contain two important fields:
* **Name**: the name of command list
* **Type**: type of command list

A command list can test tested to check how it work: for do that, you have to activate popup menu (right mouse button in Command panel area) that will show the test command

|![Popup for test command list](./Images/TestCommand.png)|
|---|
|Popup for test command list|

After execution of the command, a windows will show command results.

## Operation
This paragraph, will cover explanation about operations tab: for information about operation, see [operation](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation#operation). Operation, can be added or removed, using the bottom right buttons.
Tabs contains this fields:
* **Url**: URL of the request
* **Data**: additional data required to complete comunication with server
* **Answer manager**: instruction for WebRenamer on how answer must be managed
* **Expected answer**: expected answer number (if 0, all answer will be accepted)
* **Method**: method used for comunication with a server

As command, also operation can be tested: right mouse click on the operation panel, will show the popup menu with test function.

|![Popup for test command list](../Images/TestOperation.png)|
|---|
|Popup for test operation|

As command list, after execution, a window will show server answer.
