### Using Custom Control Page Images with the Fantastic Weather Plugin

  The Pirate Weather API provides a facility to use weather-based icons on 
  control pages, and it provides several icon values that are designed to help 
  with displaying weather-based information. The plugin provides these values 
  for the Weather, Hourly and Daily devices. The Weather device also provides 
  many additional values that are formatted specifically for display in Indigo. 
  These values are not provided by Pirate Weather, and will not be found in the API 
  data.  

#### Icon Naming Convention
  The Pirate Weather API provides the following names for icons. The plugin changes
  the icon name slightly to conform to Indigo's image naming heuristics by 
  replacing hyphens with underscores (so `clear-day` becomes `clear_day`).
  - clear_day  
  - clear_night  
  - cloudy  
  - fog  
  - partly_cloudy_day  
  - partly_cloudy_night  
  - rain  
  - sleet  
  - snow  
  - thunderstorm  
  - wind  

  The complete list of condition and forecast phrases that Pirate Weather may 
  provide [is located here](https://github.com/Pirate-Weather/translations?tab=readme-ov-file#appendix-a-pirate-weather-summary-format). 

  You can also find lots of icons online that are free to use. 
  - I use [these icons](img/weather_icon_archive.zip) for my setup.
  - [Icon Contribution](img/dark_sky_ckeyes888.zip) from forum user ckeyes888.
  - [Icon Contribution](img/dark_sky_norcoscia.zip) from forum user norcoscia.

  For more information on Indigo Image naming conventions, see the 
  [Indigo Image Heuristics Wiki Page](http://wiki.indigodomo.com/doku.php?id=cp_custom_images).
