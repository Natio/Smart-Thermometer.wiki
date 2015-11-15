The iOS app communicates with the MongoDB-powered [Parse](www.parse.com) for retrieving data related to inside/outside temperature, in particular:

* last detected inside temperature
* last detected outside temperature

Both data are uploaded by the Arduino device every 5 minutes, so every temperature displayed is at most 5 minutes old.

If the user wants to refresh the data to the latest updates, a **Refresh** button is provided for fetching the latest inside/outside data.

Furthermore data related to the current weather in the city the house is in is displayed, accessing [OpenWeatherMap APIs](http://openweathermap.org/).