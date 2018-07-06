***What's with the name Fantastically Useful Weather Utility?***  
  The Fantastically Useful Weather Utility (or FUWU for short) is designed to be
a front-end for the Dark Sky Weather API.  I didn't want to call the plugin 
"Dark Sky Plugin" because I didn't want to infer any relationship between me and 
the most excellent Dark Sky company (or run the risk of misusing a trademark.)

  That the acronym 'FUWU' might also stand for something else is entirely
coincidental.

***Why doesn't my API call counter reset at midnight?***  
  Dark Sky resets the API counter at midnight UTC. Because the plugin
obtains the current call count directly from Dark Sky, the call counter 
won't be reset until the first successful API call of the "new day".

***What does UTC mean?***  
  UTC stands for 
[Universal Coordinated Time](https://en.wikipedia.org/wiki/Coordinated_Universal_Time). 
(the acronym itself is a compromise such that the acronym is the same in all languages.)
