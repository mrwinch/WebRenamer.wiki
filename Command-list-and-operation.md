Data sources require command list and operation to work. An operation, is a command to send to a server: it contains information the command to send and how answer are managed. A command list, is a group of operation that WebRenamer send to send in order to complete a task. 

## Command lists
Command lists (or simply commands) are groups of operations necessary to complete a task: this version of WebRenamer, can manage three different type of command lists
* **Authentication command list**: this command list is used to authenticate to a server but is not necessary for all servers
* **Query candidate command lists**: this type of command list is used to execute a search in a server and retrieve an answer with all possible candidate for the search executed
* **Query info command lists**: this type of command list is used to retrieve details about a TV Show

## Operation
Operations are the smallest units in the dialog between software and servers: an operation contain several information used to execute a command list. An operation manage several fields:
* **URL**: this is the url where the software send an information (a message). An URL, can contain one or more [parameters](https://github.com/mrwinch/WebRenamer/wiki/Data-sources:-introduction#parameters) used to send information to a server.
* **Data**: this field contains additional information that can be necessary to send request to a server. In particular, this field can contain addition data send with POST method or [parametric headers](#parametric-headers) necessary to send a message. For more information, take a look to [data field and his format](#data-field-and-his-format)

### Data field and his format


### Parametric headers

