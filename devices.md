  Fantastic Weather devices are where most of the plugin’s magic happens and 
  there are several device types that the plugin supports. Each weather 
  device type has a custom-tailored configuration dialog that contains 
  settings specific to the implementation for that individual device. As 
  usual, we start by creating a new Indigo device, selecting 
  Fantastic Weather as the Device Type. Next, select the Device Model 
  drop-down menu, and the list of currently supported devices will appear. 
  The list of devices is arranged alphabetically. Once you have selected 
  the appropriate device type, you should select Edit Device Settings… 
  Selecting the Edit Device Settings… button will cause the device’s 
  custom-tailored configuration dialog to appear. The available options 
  will vary based on the type of device selected. The following devices 
  are presently supported within the Fantastic Weather Plugin:

![Weather Device Configuration Dialog](img/img_weather_config_dialog.png)
#### Weather  
  The Weather Device is probably the most common type of 
  device that you will use within the plugin. The location setting controls 
  how the associated data will be sourced. The Timezone setting determines 
  whether certain time-based properties are set by the local timezone (Indigo 
  Server time) or the location timezone (the timezone of the location being 
  monitored). There are additional settings for Display Units and Severe 
  Weather Alerts.

![Daily Device Configuration Dialog](img/img_daily_config_dialog.png)
#### Daily Forecast
  The Daily Forecast Device is much like the Hourly Forecast 
  Device. The Daily Forecast Device displays forecast data for the next 
  8 days. In this context, Day 1 is typically today 
  and Day 2 is tomorrow. However, at some point throughout the day, we’re 
  no longer interested in the forecast for today, in which case Day 1 
  becomes tomorrow. Nonetheless, each is managed internally by Pirate Weather, so we 
  needn’t worry about that. Like the Hourly Forecast Device, the Daily 
  Forecast device maintains data about temperature, humidity, wind, 
  precipitation, etc. The location setting controls how the associated 
  data will be sourced, and there are additional settings for display units. 
  Lastly, if you would like to receive an email each day with a summary of the 
  day's forecast, tick the "Receive Email Summary" checkbox. You can choose the 
  time that the summary will be sent--this allows you to get the most 
  current data related to the time you expect to read the email each day. There
  is no timezone setting for the daily weather device type. The optional 
  "Site Name" field lets you label the location for a device--useful if you 
  have more than one Daily Forecast device--and, when filled in, its value is 
  displayed at the top of that device's forecast summary email.

  The email's High and Low rows also show the time each temperature is 
  expected to occur. The same times are available for each forecast day from 
  the `temperatureHighTime` and `temperatureLowTime` device states (for 
  example, `d01_temperatureHighTime`). These times use the timezone of the 
  forecast location and the plugin's time format setting. The high is the 
  daytime high (6:01 am to 6:00 pm) and the low is the overnight low that 
  follows it (6:01 pm to 6:00 am), so the low can occur on the following 
  morning. When it does, the email adds "tomorrow" to the time; the device 
  state shows only the time.

![Hourly Device Configuration Dialog](img/img_hourly_config_dialog.png)
### Hourly Forecast
  The Hourly Forecast Device provides weather forecast 
  information for the next 24 hours. The 24-hour cycle begins with the 
  time the data are downloaded, and proceed forward for 24 1-hour 
  increments. The data begin at the top of the hour when the data are retrieved. 
  In other words, if the data are downloaded at 16:10, the 
  first observation will be for 16:00 and proceed in 1-hour increments 
  for the next 24 hours. The forecast information includes 
  data on forecast conditions, humidity, chance of precipitation, 
  temperatures, and wind (among others.) The Timezone setting determines 
  whether certain time-based properties are set by the local timezone (Indigo 
  Server time) or the location timezone (the timezone of the location being 
  monitored). There are settings for display units.

![Astronomy Device Configuration Dialog](img/img_astronomy_config_dialog.png)
### Astronomy
  The Astronomy Device provides information on the phase of 
  the moon, sunrise, sunset, and associated values. The location setting 
  controls how the associated data will be sourced. There are also controls for
  display units. The moon phase data is presented as a factor of the fractional 
  part of the lunation number during the given day: a value of 0 corresponds to 
  a new moon, 25 to a first quarter moon, 50 to a full moon, and 75 to a 
  last quarter moon. (The ranges in between these represent waxing crescent, 
  waxing gibbous, waning gibbous, and waning crescent moons, respectively.) The 
  Timezone setting determines whether certain time-based properties are set by 
  the local timezone (Indigo Server time) or the location timezone (the 
  timezone of the location being monitored).

![Image Downloader Configuration Dialog](img/img_satellite_image_downloader_config.png)
### Image Downloader (for satellite imagery)
  The Satellite Image Downloader Device is a bit different from the 
  other devices. The purpose of this device is to manage the use of weather 
  radar images in control pages. You might ask yourself, “Self, why would I 
  want to use the Satellite Image Downloader Device?” to which you would 
  answer, “In instances where the image source might not always be 
  available, the control page would then be able to display the last 
  successfully downloaded image file.” In other words, to ensure that you 
  always have a satellite image to display on your weather control page. 
  The Source Location setting is where the desired image comes from, and the 
  Destination Location controls where the image will be saved. You should then 
  link to this image file on the local server using the format 
  specified in the example dialog text. The construction of the image 
  Destination Location is: `/path/to/image/folder/imagename.png`
