  The Fantastic Weather plugin requires system resources that should be available with newer OS X 
  installations (Lion has been found to lack some needed resources) and should run "out of the box". I can't guarantee compatibility with newer 
  versions of the resources listed below, but I will do my best to keep on top of any changes to 
  OS X or Indigo that might affect the plugin's operation.

| Resource | Version                                                                           |
|:--------:|-----------------------------------------------------------------------------------|
|  Indigo  | The plugin requires Indigo 7. It is not compatible with prior versions of Indigo. |
| Internet | The plugin requires Internet access.                                              |
| Mac OS X | High Sierra (10.13) or later.                                                     |
|  Python  | The plugin requires v2.7.                                                         |

#### Framework
  The framework of the entire plugin as it relates to Indigo is very 
  straightforward. The plugin communicates with the Dark Sky servers 
  which return formatted JSON data pertaining to individual geographic 
  locations. Communication is bidirectional, and presently happens through 
  routine calls using common Python communication protocols. Plugin users 
  choose a predefined polling interval through a plugin configuration 
  setting, the plugin reaches out to the Dark Sky servers and requests data, 
  interprets the results and passes the results back to user-defined Fantastic 
  Weather devices (Indigo Custom Devices.)

