### What's with the name Fantastically Useful Weather Utility?  
  The Fantastically Useful Weather Utility (or FUWU for short) is designed to be
  a front-end for the Dark Sky Weather API.  I didn't want to call the plugin 
  "Dark Sky Plugin" because I didn't want to infer any relationship between me and 
  the most excellent Dark Sky company (or run the risk of misusing a trademark.)

  That the acronym 'FUWU' might also stand for something else is entirely
  coincidental.

### Why doesn't my API call counter reset at midnight?  
  Dark Sky resets the API counter at midnight UTC. Because the plugin
  obtains the current call count directly from Dark Sky, the call counter 
  won't be reset until the first successful API call of the "new day".

### What does UTC mean?  
  UTC stands for 
  [Universal Coordinated Time](https://en.wikipedia.org/wiki/Coordinated_Universal_Time). 
  (the acronym itself is a compromise such that the acronym is the same in all languages.)

### How does Dark Sky determine the value for the icon property on daily data points?
  Dark Sky's system is presently very simple: it finds the “worst” weather condition 
  that will happen during the day (4AM to 4AM), and uses the icon for it. The only 
  case where a daily icon will show a *-night value is partly-cloudy-night, and this 
  is done to match the daily summary text. They say they have intentions to  change 
  this behavior, because it is confusing. In the meantime, you can assume that  if 
  partly-cloudy-night is the worst weather condition that was found, that it was clear 
  during the day. So you can just treat partly-cloudy-night as an alias for clear-day.

### What's with the moonPhase Data?  
  Dark Sky presents the moon phase in terms of the fractional part of the lunation 
  number during the given day. The ranges in between these represent waxing 
  crescent, waxing gibbous, waning gibbous, and waning crescent moons, 
  respectively.)
  
  | lunation   | phase              |
  |:----------:|--------------------|
  | 0.00       | new moon           |
  |            | waxing crescent    |
  | 0.25       | first quarter moon |
  |            | waxing gibbous     |
  | 0.50       | full moon          |
  |            | waning gibbous     |
  | 0.75       | last quarter moon  |
  |            | waning crescent    |
  
  There are three device states that can be used which relate to the moon
  phase data:  
  <kbd>moonPhase</kbd> (float)  
  <kbd>moonPhaseIcon</kbd> (integer) - use this value for displaying custom control page
  images. The value will always be an integer which should work best with Indigo's
  image selection heuristics.  
  <kbd>moonPhaseName</kbd> (string) - The text-based representation from the table above.
