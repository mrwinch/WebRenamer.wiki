WebRenamer use source of data to retrieve information about tv show and film. Usually, users don't have to care about them: anyway, if you want, you can implement your own source of data to grab information from a certain server.<br>
A source of data, is a group of information used to connect to a server, sending informations, retrieving answers and manage them. Details about informations send and answers received from/to a server, are maintained by a source of data: these details, can be organized and changed in the [Data source information panel](https://github.com/mrwinch/WebRenamer/wiki/Data-source-information).<br>
All information about data sources are save in xml file grabber.xml.

## Parameters
A data source, usually require some parameters to work: parameters are datas used for sending information to a server. For example, a server may require username/password in order to execute a search: these fields can be stored in two parameters. <br>
A parameter is composed by a name and a value: the name is an identifier used operations URL or data (see [Operations](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation#operation) and when software find a parameter name, will replace it with its value. Parameters name must be put between "<<...>>".<br>
For example, you have to connect to a server with the following parameters

|Name|Value|
|---|---|
|Username|Albert|
|Password|Einstein|

In the same example, the servers URL is this **`https://myserver.com/login?user=<<Username>>;pass=<<Password>>`**<br>
WebRenamer will connect to the following URL: **`https://myserver.com/login?user=Albert;pass=Einstein`**<br>

## Informations
Data sources managed also informations: an information works like a parameter but works only for actual session. Usuallly, an information are lost (or changed) after software restart. So, for example, a session token sent from a server is managed as an information.<br>
Informations, are managed internally so user don't have access to information.

## Command lists and operations
A page is cover this arguments (see [Command lists and operations](https://github.com/mrwinch/WebRenamer/wiki/Command-list-and-operation)): in this paragraph, I want to explain the relationship between them and data sources.<br>
Data sources manage command lists in order to send and receive data to a server: without command lists, a data source is an empty box. Information to send and answer received from/to a server, are managed by data sources: it manage also error in communications. 

## Info Grabber
The main element in WebRenamer chain, is the info grabber: it maintains data sources and organized their answer.<br> 
For example, you have to find title of a film and you have 2 different data sources for films: suppose the first data source don't find any information. The info grabber will understand the situation and search the same film with the second data sources.
