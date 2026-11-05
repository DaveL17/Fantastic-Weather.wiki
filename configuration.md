  All settings that affect the plugin’s overall operations are found in the 
  Plugin Configuration dialog. The settings are divided into five sections: 
  Plugin Settings, Download Settings, Value Precision  Settings, Alert Logging 
  Settings, Update Notification Settings, and Debug Settings. Let’s look at 
  each of these in turn.

![Plugin Configuration Dialog](img/img_plugin_config_dialog.png)

### Plugin Settings  
  Fantastic Weather Plugin Settings control the main aspects of plugin 
  functionality. 
  #### API Key
  The API key is obtained from Pirate Weather directly, through its 
  developer portal. Users must obtain their own key, and enter it into the 
  API Key textfield. 
  #### Daily Limit
  Enter the daily limit for API calls. The plugin will not
  exceed this limit. (More on that later.) Note that Pirate Weather's quotas 
  are monthly rather than daily, and calls may be refused once an API key 
  reaches its quota for the month. See 
  [Pirate Weather's plans](https://pirate-weather.apiable.io/products/weatherdata/plans) 
  for current limits.
  #### Last Successful Poll
  This read-only value displays the time and date of
  the last successful poll.
  #### Next Scheduled Poll
  This read-only value displays the time and date of the
  next schedule data call.
  #### API Calls Today
  Despite its name, this read-only value shows the number of calls your API key 
  has made this month, as reported by Pirate Weather.
  #### Call Interval
  This setting controls how often the plugin reaches out to
  the Pirate Weather service for new data. The value is in minutes.
  #### Language
  Select the preferred language setting. Language is an API 
  setting; the Fantastic Weather Plugin does not implement languages on its 
  own—all plugin menus, settings and device states are in English—the setting 
  only affects the data returned.
  #### Units
  This setting is added to the API call and determines the data units
  that Pirate Weather will return. For more information about the various settings, see
  the [Pirate Weather documentation](https://docs.pirateweather.net/en/latest/API/).

### Value Display  
  The value precision settings affect how select information is displayed 
  throughout the Indigo user interface. For example, these settings control the 
  number of decimal places that will be displayed within the Indigo Item List and 
  on Control Pages. There are two settings for temperature values—one for the 
  Indigo Item List and one for the User Interface (UI). Changing these values 
  does not affect the underlying value of the data; it only affects how the 
  data are displayed.

### Alert Logging  
  The alert logging settings control whether the Fantastic Weather plugin will 
  print out severe weather alerts to the Indigo Log. There are two alert 
  logging settings. The Log Active Alert Messages setting controls whether 
  severe weather alerts are written to the log. Checking the box will display 
  alerts in the log. The Hide “No Alert” messages setting will suppress log 
  messages when there are no active alerts. Checking the box will suppress the 
  No Alert messages. For example, to log severe weather alerts but hide 
  messages when there are no active alerts, check both boxes. Regardless of the 
  option selected, data on severe weather alerts will be retained within the 
  custom device states for each appropriate device.

### Update Notifications  
  The plugin update notification settings tell the plugin to alert you when a 
  new version of the plugin is available. To enable notifications, check the 
  appropriate box and enter a valid email address. This facility also requires 
  that the user enable Indigo’s ability to send and receive email messages. The 
  plugin does not send messages on its own or collect any information about 
  usage. All personal information is stored on the user’s machine.

### Debugging  
  If things aren't working the way that you expect them to, 
  turning on the debugging facility within the plugin can help 
  us isolate the cause, and the output is tremendously useful 
  when reporting bugs. There are five levels of debug 
  logging messages:  
  - **Debugging Messages** - step by step plugin logging.
  - **Informational Messages** - Useful information about plugin health.
  - **Warning Messages** - Typically temporary conditions.
  - **Error Messages** - Conditions you might want to address.
  - **Critical Errors Only** - errors that should probably be reported.

  ***Note!*** Always use caution when posting debug output to a public place
  as usernames, passwords, API keys and other sensitive 
  information may be included.
