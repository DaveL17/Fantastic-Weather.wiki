  The Fantastic Weather plugin requires system resources that should be available with newer OS X 
  installations (Lion has been found to lack some needed resources) and should run "out of the box". I can't guarantee compatibility with newer 
  versions of the resources listed below, but I will do my best to keep on top of any changes to 
  OS X or Indigo that might affect the plugin's operation.

| Resource | Version                                                                                                   |
|:--------:|-----------------------------------------------------------------------------------------------------------|
|  Indigo  | The plugin currently requires Indigo 2022.1+. Legacy versions of the plugin are available on GitHub.      |
| Internet | The plugin requires Internet access.                                                                      |                                                              
|  macOS   | High Sierra (10.13) or later. While earlier versions of macOS may work, they are not guaranteed.          |
|  Python  | The plugin requires Python v3.10.                                                                         |

#### Framework
  The framework of the entire plugin as it relates to Indigo is very 
  straightforward. The plugin communicates with the Pirate Weather servers 
  which return formatted JSON data pertaining to individual geographic 
  locations. Communication is bidirectional, and presently happens through 
  routine calls using common Python communication protocols. Plugin users 
  choose a predefined polling interval through a plugin configuration 
  setting, the plugin reaches out to the Pirate Weather servers and requests data, 
  interprets the results and passes the results back to user-defined Fantastic 
  Weather devices (Indigo Custom Devices.)

