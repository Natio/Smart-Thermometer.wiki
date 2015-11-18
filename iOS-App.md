## Intro

The iOS app is a quick mean of monitoring how outside temperature affects in-house temperature, and allows the user to strategically set up their heating by providing statistics and temperature forecasts.

![Smarter-Thermometer_iOS](http://i.imgur.com/yKqEEwh.png?2)

## Parse

The iOS app communicates with the MongoDB-powered [Parse](www.parse.com) for retrieving data related to inside/outside temperature, in particular:

* last detected inside temperature
* last detected outside temperature

Both data are uploaded by the Arduino device every 5 minutes, so every temperature displayed is at most 5 minutes old.

If the user wants to refresh the data to the latest updates, a **Refresh** button is provided for fetching the latest inside/outside data.

## OpenWeatherMap APIs

Furthermore, data related to the current weather in the city the house is in is displayed accessing [OpenWeatherMap APIs](http://openweathermap.org/).

## Forecast
OpenWeatherMap is also used to estimate the temperature in the house in 24 hours. Given the collected inside-outside temperature pairs on the Parse backend, and, in particular, those around the time the user accesses the app, by confronting the mean difference between inside and outside temperatures and looking at the foreseen temperature outside in 24 hours, the system can estimate the in-house temperature, so that the user can apply adjustments to the heating accordingly.

## Temperature Graphs

Furthermore, the user is displayed the inside-outside temperature data in a double-line chart. 
The user can select the timeframe of the statistics, i.e.:
* Daily
* Weekly
* Monthly

## User Preferences
In order to provide the user with the best-fitting experience, the app ships with Settings, which include:
* Appearance
    * Preferred Time Window (_Daily_, _Weekly_, _Monthly_)
    * Measure Unit (_Celsius_, _Fahrenheit_)
* Notifications
    * Push Notifications (_Enabled_, _Disabled_) *

![Smarter-Thermometer_Pref](http://i.imgur.com/mMVnBXi.png?3)

*Push Notifications are not yet enabled on the Parse backend due to certificate requirements.

## Apple Watch app

To fully take advantage of this system on the go, an Apple Watch app has been developed, which anytime of the day shows the current inside/outside temperature by connecting to the Parse backend.