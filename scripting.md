The bundle identifier for the Fantastic Weather plugin is:  
`com.fogbert.indigoplugin.fantasticwWeather`

### Refresh Data For All Devices
  You can invoke the Indigo Action item <kbd>Refresh Weather Data</kbd> 
  through a simple Python script:

````python
plugin=indigo.server.getPlugin("com.fogbert.indigoplugin.fantasticwWeather")
plugin.executeAction("refresh_weather_data")
````
<kbd>refresh_data</kbd>

This action accepts no other parameters. It is unlikely that 
calling this Action would result in an error. However, if you 
call this action with no plugin devices enabled, a warning 
message will be written to the Events log.