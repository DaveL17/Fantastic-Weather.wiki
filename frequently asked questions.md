### What's with the name Fantastically Useful Weather Utility?  
  The Fantastically Useful Weather Utility (or FUWU for short) is designed to be
  a front-end for the Dark Sky Weather API.  I didn't want to call the plugin 
  "Dark Sky Plugin" because I didn't want to infer any relationship between me and 
  the most excellent Dark Sky company (or run the risk of misusing a trademark.)

  That the acronym 'FUWU' might also stand for something else is entirely
  coincidental.

### Why doesn't my API call counter reset at midnight?  
  Pirate Weather counts API calls by the month rather than by the day. Because 
  the plugin obtains the current call count directly from Pirate Weather, the 
  call counter shows the number of calls for the month and won't reset at midnight.

### What does UTC mean?  
  UTC stands for 
  [Universal Coordinated Time](https://en.wikipedia.org/wiki/Coordinated_Universal_Time). 
  (the acronym itself is a compromise such that the acronym is the same in all languages.)

### How does Pirate Weather determine the value for the icon property on daily data points?
  Pirate Weather considers the day as a whole (4AM to 4AM local time). The icon 
  will generally be whichever condition comes first, so if the morning is foggy 
  and the evening is windy, the fog icon will be shown. Cloud cover icons are only 
  shown when no other conditions are forecast for the day. The complete rules are 
  in the [Pirate Weather documentation](https://docs.pirateweather.net/en/latest/API/data-blocks/).

### What's with the moonPhase Data?  
  Pirate Weather presents the moon phase in terms of the fractional part of the lunation 
  number during the given day. The ranges in between these represent waxing 
  crescent, waxing gibbous, waning gibbous, and waning crescent moons, 
  respectively.
  
| lunation | phase              |
|:--------:|--------------------|
|   0.00   | new moon           |
|          | waxing crescent    |
|   0.25   | first quarter moon |
|          | waxing gibbous     |
|   0.50   | full moon          |
|          | waning gibbous     |
|   0.75   | last quarter moon  |
|          | waning crescent    |
  
  There are three device states that can be used which relate to the moon
  phase data:  
  <kbd>moonPhase</kbd> (float)  
  <kbd>moonPhaseIcon</kbd> (integer) - use this value for displaying custom control page
  images. The value will always be an integer which should work best with Indigo's
  image selection heuristics.  
  <kbd>moonPhaseName</kbd> (string) - The text-based representation from the table above.
