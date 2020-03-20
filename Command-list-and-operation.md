Data sources require command list and operation to work. An operation, is a command to send to a server: it contains information the command to send and how answer are managed. A command list, is a group of operation that WebRenamer send to send in order to complete a task. 

## Command lists
Command lists (or simply commands) are groups of operations necessary to complete a task: this version of WebRenamer, can manage three different type of command lists
* **Authentication command list**: this command list is used to authenticate to a server but is not necessary for all servers
* **Query candidate command lists**: this type of command list is used to execute a search in a server and retrieve an answer with all possible candidate for the search executed
* **Query info command lists**: this type of command list is used to retrieve details about a TV Show

## Operation
Operations are the smallest units in the dialog between software and servers: an operation contain several information used to execute a command list. An operation manage several fields:
* **URL**: this is the url where the software send an information (a message). An URL, can contain one or more [parameters](https://github.com/mrwinch/WebRenamer/wiki/Data-sources-introduction#parameters) used to send information to a server.
* **Data**: this field contains additional information that can be necessary to send request to a server. In particular, this field can contain additional data and/or [parameters](https://github.com/mrwinch/WebRenamer/wiki/Data-sources-introduction#parameters) send with POST method or [parametric headers](#parametric-headers) necessary to send a message. For more information, take a look to [data field and his format](#data-field-and-his-format)
* **Answer manager**: this field contains data on how answer must be analized from WebRenamer. For more information, read [Manage servers answers](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation#manage-servers-answer)
* **Expected answer**: this field contain expected answer code from server. If answer code is different from this value, an error is generated: this field with value = 0, means that all answer are acceptable
* **Method**: this field explain the method use to send information to a server

### Data field and its format
Data are additional information send to a server (with an URL) to obtain a certain answer: it can be a fixed text or mix [parameters or information](https://github.com/mrwinch/WebRenamer/wiki/Data-sources-introduction#parameters) and fixed text. Remember that parameter and information must be put between "<<...>>". A typical data field, is data for authentication to TheTVDB server (this is not the complete command)<br>
```JSON
{"apikey": "<<apikey>>", "userkey": "<<userkey>>",  "username": "<<username>>"}
```

software will replace parameters name (text between "<<...>>") with their values before sending request to server.

### Parametric headers
A server may need particular header for correctly send an answer: WebRenamer allow user to add custom header in commands send. <br>
Custom headers, can be added to Data field of an operation: a custom header is composed by a header name and a value. Name and value are separated by character "|": a pair of header name and value are surrounded by "%#...#%". For example, considering always TVDB authentication commands: full data field is this
```
`%#Content-Type|application/json#%%#Accept|application/json#%
{"apikey": "<<apikey>>", "userkey": "<<userkey>>",  "username": "<<username>>"}`
```
Second part of the command has been explained in the above paragraph ([Data field and its format](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation/_edit#data-field-and-its-format)). Here, we consider the first part: it's composed by 2 custom header and the table below will show them in details

<table>
  <tr>
    <td colspan="2" align=center><b>Custom headers</b></td>
  </tr>
  <tr>
    <td><b>Header name</b></td>
    <td><b>Header value</b></td>
  </tr>
  <tr>
    <td>Content-Type</td>
    <td>application/json</td>
  </tr>
  <tr>
    <td>Accept</td>
    <td>application/json</td>
  </tr>
</table>

Parametric headers can contain also parameter or information: for an example, take a look to TVDB operation queries.

### Manage servers answer
Probably, this is the most important part of operation: using this field (Answer Manager), WebRenamer will manage servers answer and retrieve information from them. At the moment, WebRenamer can manage two type of answer format: JSON (for example TVDB and TheMovieDB) and XML (AniDB) format. In future, software will be able to analize also HTML page.
This field is organized in pairs of name=value separated by a semicolon: value are considerated as string.
For example,<br> 

`ARRAY_ID=data;ARRAY_SHOW_NAME_ID=episodeName`

an answer manager like above, will create two element as table below show

<table>
  <thead>
    <tr>
      <td colspan="2" align=center><b>Elements</b></td>
    </tr>
  </thead>
  <tr>
      <td><b>Element name</b></td>
      <td><b>Element value</b></td>
  </tr>
  <tr>
      <td>ARRAY_ID</td>
      <td>data</td>
  </tr>
  <tr>
      <td>ARRAY_SHOW_NAME_ID</td>
      <td>episodeName</td>
  </tr>
</table>

WebRenamer can manage different elements name: JSON and XML elements, so table below will show all accepted elements.

<table>
  <thead>
    <tr>
      <td colspan="2" align=center><b>JSON answers elements</b></td>
    </tr>
  </thead>
    <tr>
      <td><b>Element</b></td>
      <td><b>Meaning</b></td>
    </tr>
    <tr>
      <td>SAVE_INFORMATION</td>
      <td>Save the value as an information (see <a href="https://github.com/mrwinch/WebRenamer/wiki/Data-sources-introduction#informations">Information</a>)</td>    
    </tr>
    <tr>
      <td>ARRAY_ID</td>
      <td>Name of element with data organized as an array</td>    
    </tr>
    <tr>
      <td>ARRAY_TITLE_ID</td>
      <td>Name of element with title of a candidate</td>    
    </tr>
    <tr>
      <td>ARRAY_SHOW_ID</td>
      <td>Name of element with ID of a candidate (only TV Show)</td>    
    </tr>
    <tr>
      <td>ARRAY_MOVIE_ID</td>
      <td>Name of element with ID of a candidate (only Film)</td>    
    </tr>
    <tr>
      <td>ARRAY_SUMMARY_ID</td>
      <td>Name of element with summary of a candidate</td>    
    </tr>
    <tr>
      <td>ARRAY_AERIAL_ID</td>
      <td>Name of element with of TV Show aerials date</td>    
    </tr>
    <tr>
      <td>ARRAY_POSTER_ID</td>
      <td>Name of element with poster URL</td>    
    </tr>
    <tr>
      <td>ARRAY_SHOW_NAME_ID</td>
      <td>Name of element with episode title</td>    
    </tr>
    <tr>
      <td>ROOT_POSTER</td>
      <td>Name of element with URL prefix of posters</td>    
    </tr>
    <tr>
      <td>ARRAY_MOVIE_NAME_ID</td>
      <td>Name of element with film title</td>    
    </tr>
    <tr>
      <td>ARRAY_RELEASE_ID</td>
      <td>Name of element with film release date</td>    
    </tr>
</table>

At the moment, XML support is limited to AniDB answers.

<table>
  <thead>
    <tr>
      <td colspan="2" align=center><b>XML Answer element</b></td>
    </tr>
  </thead>
  <tr>
    <td><b>Element</b></td>
    <td><b>Meaning</b></td>
  </tr>
    <tr>
      <td>ARRAY_ID</td>
      <td>Name of element with data organized as an array</td>    
    </tr>
    <tr>
      <td>ARRAY_SHOW_ID</td>
      <td>Name of element with ID of a candidate (only TV Show)</td>    
    </tr>
    <tr>
      <td>SHOW_TITLE</td>
      <td>Name of element with name of a candidate (only TV Show)</td>    
    </tr>
    <tr>
      <td>SHOW_EPISODE_ID</td>
      <td>Name of element with array of episode title</td>    
    </tr>
</table>