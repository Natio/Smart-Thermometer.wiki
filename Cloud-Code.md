# Overview

Our backend saves inside and outside temperatures retrieved via sensors connected to Arduino in two different MongoDB tables:
* One for houry samples
* The other one for samples acquired every 5 minutes or so

There is also an initial work for unifying forecast requests and embedding them in our cloud code (on top of Parse.com), but it's still in progress. Indeed, at this time, iOS and Android apps autonomously grab forecast info from OpenWeatherMap.

# Push Notifications
Push notifications are sent when the inside or outside temperature reaches a threshold values. Notifications are sent using the IFTTT web API