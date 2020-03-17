WebRenamer allow an easy translation of user interface: this page will explain how translation can be made.
First of all, WebRenamer create every time is started, a default language file: this file is located in the software directory, in the subfolder "Language" and it's called "Default.lng". Your translation can be named as you want but it must have the "lng" extension.

Now take a look to "Default.lng":
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration Version="16" Class_creator="TNameValue" Info="TNameValue class backup">
  <Value Name="Short_Language" Value="en" Type="34">ISO639 short identificatin for language</Value>
  <Value Name="MainRectangleLabel" Value="Drop your files here..." Type="34">Text showed in gradient main rectangle</Value>
  <Value Name="NewScanBtn_Hint" Value="Start a new scan..." Type="34">Hint for new scan button</Value>
...
</Configuration>
```
As you can see, it's a xml file with several element called "Value": excluded the one with name "Short_Language", all the other, contains a string used in translation.