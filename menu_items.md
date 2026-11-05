![Menu Items](img/img_menu_items.png)  

  In addition to the standard plugin menu items, the Fantastic Weather plugin 
  also provides:

#### Enable/Disable All Fantastic Weather Devices
  Selecting either of these two menu items will turn communication on or off 
  for all Fantastic Weather devices at once. This is useful when trying to 
  isolate problems. For example, making it easier to disable all devices 
  and then re-enable them one-by-one.

#### Check for Plugin Updates
  Use this function to manually check for plugin updates. This option doesn't 
  require you to enable email notification on the Plugin Configuration 
  menu or have email features turned on within Indigo. The results of 
  this check will be printed to the Indigo log. This feature does not require
  a call to the Fantastic Weather API.

#### Refresh Data Now
  Use this function to immediately initiate a weather data refresh cycle. 
  This is essentially equivalent to allowing the plugin to update on its 
  own. Selecting this function will not affect the timing of the next 
  scheduled data refresh cycle, but it requires a call to the API for each 
  weather location.

#### Write Weather Data to File
  Use this function to write a full copy of the Pirate Weather API data to a log 
  file. Selecting this option will reach out to Pirate Weather’s servers, and the 
  resulting JSON data will be written to the following location:

    /Library/Application Support/Perceptive Automation/Indigo 7/Logs/YYYY-MM-DD FUWU Plugin.txt

  This feature will likely not be needed very often, but can help in 
  tracking down bugs. Selecting this function will not affect the timing 
  of the next scheduled data refresh cycle, but it requires a call to the API 
  for each weather location.
