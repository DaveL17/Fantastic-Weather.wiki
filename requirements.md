The Fantastic Weather plugin requires system resources that should be available with basic OS X 
installations, and should run "out of the box". I can't guarantee compatibility with newer 
versions of the resources listed below, but will do my best to keep on top of any changes to 
OS X or Indigo that might affect the plugin's operation.

| Resource | Version|
|:---:|---|
| Indigo | the plugin requires Indigo 7.<br>It is not compatible with prior versions. |
| Internet | the plugin requires Internet access.
| Python | the plugin requires v2.7. |

#### Framework
The framework of the entire plugin environment as it relates to Indigo is very 
straightforward. Indigo talks through the plugin to the Dark Sky servers 
which return formatted JSON data pertaining to individual geographic 
locations. Communication is bi-directional, and presently happens through 
routine calls using common Python communication protocols. Plugin users 
choose a predefined polling interval through a standard plugin configuration 
setting, the plugin reaches out to the WU servers and requests data, 
interprets the results and passes the results back to user-defined Fantastic 
Weather devices (Indigo Custom Devices.)

