As of version 2.4.1 you can now have the plugin reference either the world time (Local time to the NPC based on the world and location - Default), or you can utilize the OS/Server local time. Edit your [config.yml](https://github.com/Nutty101/NPC_Destinations2/wiki/Config.yml) to change this setting (Requires a server restart) if already running.

To use the real world time you need to do the following:
```
#################################################
# Time Provider to base locations on
#################################################
#default    = Local MC time where the NPC is located
#realworld  = Local computer time / Real world based
timeplugin: realworld
```
Set the timeplugin setting to **realworld** as per the example above. 

```
#################################################
# Realworld time settings
#################################################
# startdate:
#    Base date/time to start the calculation from
# secondsperday:
#    1200 = 20 minutes (Normal MC day length)
realworld:
  startdate: 2020-01-01T00:00:00
  secondsperday: 1200
```

**Startdate** is where you want to base the time in the game. The initial release will not have a calendar in it. Though down the road a plugin is going to be released that allows you to attach dates/day of week to locations. This way a location could be limited to only work on a Wednesday. So this date/time is the start of time for your server. Consider it 1/1/0001. 

**Secondsperday** is how long a day in your world will be in real world seconds. 1200 = 20 minutes (MC Day cycle). If you want it to be based on real world time, set this to 86400 (Seconds in a full day). Want a day to last one minute, set it to 60 seconds.

Keep in mind, whatever you set in the config cannot be modified without restarting the server.