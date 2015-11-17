# Intro

The iOS app (along with the Apple Watch companion app) is a quick mean of monitoring how outside temperature affects in-house temperature, and allows the user to strategically set up their heating by providing statistics and temperature forecasts.

![Smarter-Thermometer_iOS](http://i.imgur.com/yKqEEwh.png?2)

# Parse

The iOS app communicates with the MongoDB-powered [Parse](www.parse.com) for retrieving data related to inside/outside temperature, in particular:

* last detected inside temperature
* last detected outside temperature

Both data are uploaded by the Arduino device every 5 minutes, so every temperature displayed is at most 5 minutes old.

If the user wants to refresh the data to the latest updates, a **Refresh** button is provided for fetching the latest inside/outside data.

# OpenWeatherMap APIs

Furthermore, data related to the current weather in the city the house is in is displayed accessing [OpenWeatherMap APIs](http://openweathermap.org/).

# Forecast
OpenWeatherMap is also used to estimate the temperature in the house in 24 hours. Given the collected inside-outside temperature pairs, at a given hour, and looking at the foreseen temperature outside in 24 hours, the system can estimate the in-house temperature, so that the user can apply adjustements to the heating accordingly.