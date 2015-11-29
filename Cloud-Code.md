# Overview

Our backend saves temperatures retrieved via sensors connected to Arduino in two different MongoDB tables: one for houry samples (inside and outside temperatures) and the other one for samples acquired every 5 minutes or so.


There is also an initial approach for unifying forecast requests and embedding them in this system, but it's still in progress. Indeed, at this time, iOS and Android apps autonomously grab forecast info from OpenWeatherMap.