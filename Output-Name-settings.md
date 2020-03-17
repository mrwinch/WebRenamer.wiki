This page will explain output name settings of configuration dialog


|![Output name Settings](./Images/OutputName.png)|
|---|
|**Output name settings window**|

WebRenamer can rename TV Show and Film in different way: this section will explain how software can rename files. The panel is composed by two box: TVShow and Film name. This means that TVShow and Film can be renamed in different way and with different settings. WebRenamer has some available values for renaming TV Show and Film: they are different between the two type of files and the table below show all available values. Read next paragraph for more details.

### Values
Analizing a TV Show or a film, WebRenamer can found some parameters that depends from input filename: for example, episode or season of a TV Show or release year of a film; title of a TV show/film is also a value. This elements change from a file to another and can be used for renaming a file: in WebRenamer, this element are called values.
Values found in input file, can be used in output file: WebRenamer has some fixed values (different from TV Show and film), that can be used in different way (for example upper/lowercase, 2/3 fixed digits...) to obtain output file name. To recognize a value, it must be put between "<<" and ">>": for example, "\<\<Showname>>", "\<\<Moviename>>", "\<\<season>>"... 
To see how many values are supported and how, please refer to the table at the end of next paragraph

### TV Show
This box, allow you to choose how TV show will be renamed: it contains an edit text (Name format), where user can insert a personal output format for TV Show. After complete, you can add to available name format, pushing the button Add on the right of panel: in this way, your format will add to the available and became also prefered output format. Instead, if you want to delete an output format, you have to use the button Remove always on the right.
In the lower part of the box, you can see the available output format applied to an example TV Show: changing format from the combo box, you will see the result changing following the output format choose.
Edit format can also be inserted using popup menu: selecting a value and its format, this will be added to current format so you haven't to write it.

<table>
  <tbody>
    <tr>
      <td><img src="./Images/Popup_01.png"></img></td> 
      <td><img src="./Images/Popup_02.png"></img></td>
    </tr>
    <tr>
      <td colspan="2"><b>Available popup for TV Show</b></td> 
    </tr>
  </tbody>
</table>

Next table, will show all available values for TV Show: remember to put values between "<<...>>" otherwise WebRenamer will not recognize them.

<table>
  <thead>
    <tr align=center>
       <td colspan="4"><b>Values available for TV Show</b></td>
    </tr>
    <tr align=center>
      <td><b>Value</b></td>
      <td><b>Meaning</b></td>
      <td><b>Possible combination</b></td>
      <td><b>Result</b></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Showname</td>
      <td rowspan="5">Name of the TV Show</td>
      <td>Showname as source</td>
      <td>Same as data source</td>
    </tr>
    <tr>
      <td>Uppercase</td>
      <td>Name uppercase</td>
    </tr>
    <tr>
      <td>Lowercase</td>
      <td>Name lowercase</td>
    </tr>
    <tr>
      <td>First letter uppercase</td>
      <td>The first letter uppercase, lowercase all the other</td>
    </tr>
    <tr>
      <td>First word letter uppercase</td>
      <td>The first letter of each word uppercase, lowercase other letters</td>
    </tr>
    <tr>
      <td rowspan="3">Season</td>
      <td rowspan="3">Number of season</td>
      <td>Season number</td>
      <td>Number of season with zeros before</tr>
    </tr>
    <tr>
      <td>Season in 2 digits</td>
      <td>If season has less than 2 digits, a zero will be added</td>
    </tr>
    <tr>
      <td>Season in 3 digits</td>
      <td>If season has less than 3 digits, one or two zero will be added</td>
    </tr>
    <tr>
      <td rowspan="3">Episode</td>
      <td rowspan="3">Number of episode</td>
      <td>Episode number</td>
      <td>Number of episode with zeros before</tr>
    </tr>
    <tr>
      <td>Episode in 2 digits</td>
      <td>If episode has less than 2 digits, a zero will be added</td>
    </tr>
    <tr>
      <td>Episode in 3 digits</td>
      <td>If episode has less than 3 digits, one or two zero will be added</td>
    </tr>
    <tr>
      <td rowspan="5">TV Show title</td>
      <td rowspan="5">Title of the TV Show episode</td>
      <td>Title as source</td>
      <td>Same as data source</td>
    </tr>
    <tr>
      <td>Uppercase</td>
      <td>Title uppercase</td>
    </tr>
    <tr>
      <td>Lowercase</td>
      <td>Title lowercase</td>
    </tr>
    <tr>
      <td>First letter uppercase</td>
      <td>The first letter uppercase, lowercase all the other</td>
    </tr>
    <tr>
      <td>First word letter uppercase</td>
      <td>The first letter of each word uppercase, lowercase other letters</td>
    </tr>
  </tbody>
</table>

### Film
This box, will allow you to select how your film will be renamed: it is organized as TV Show box, with an edit for adding a new name format. To delete an existing format, select it from combo box and then delete using the button on the right. 
The lower part of this box, contain an example as TV Show box. Format can be written using popup menu: films value are different from TV Show. Refer to below popup and table for more information.

|![Film format popup](./Images/Popup_03.png)|
|---|
|**Film format popup**|

And next table will show available values and their meaning
<table>
  <thead>
    <tr align=center>
       <td colspan="4"><b>Values available for film</b></td>
    </tr>
    <tr align=center>
      <td><b>Value</b></td>
      <td><b>Meaning</b></td>
      <td><b>Possible combination</b></td>
      <td><b>Result</b></td>
    </tr>
  </thead>
  <tbody>
     <tr>
       <td rowspan="5">Movie name</td>
       <td rowspan="5">Title of the movie</td>
        <td>Title as source</td>
        <td>Same as data source</td>
     </tr>
    <tr>
      <td>Uppercase</td>
      <td>Name uppercase</td>
    </tr>
    <tr>
      <td>Lowercase</td>
      <td>Name lowercase</td>
    </tr>
    <tr>
      <td>First letter uppercase</td>
      <td>The first letter uppercase, lowercase all the other</td>
    </tr>
    <tr>
      <td>First word letter uppercase</td>
      <td>The first letter of each word uppercase, lowercase other letters</td>
    </tr>
    <tr>
       <td>Year</td>
       <td>Release year</td>
       <td>Year</td>
       <td>Release year</td>
    </tr>
    <tr>
       <td>Disc number</td>
       <td>Number of disc/DVD</td>
       <td>DiscNumber</td>
       <td>Number of disc</td>
    </tr>
  </tbody>
</table>