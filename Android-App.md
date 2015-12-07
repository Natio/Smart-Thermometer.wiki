# Overview
The Android app features mostly the same functionalities as its iOS counterpart plus a few welcome additions.

The most notable difference is how the UI is structured.
It is divided in 3 screens (screenshots below):
* Chart
* Settings
* Statistics

In the Chart screen you can see how temperature changed throughout the day both inside and outside your home.

The Settings screen allows you to change the location of your sensors. This is needed for expected temperature calculations for the next day based on weather forecast.

The Statistics screen shows min and max temperatures experienced during the day both inside and outside. Moreover, you can see the expected temperature outside in 24 hours. Based on that we compute as well the one expected inside.

In order to refresh data, you can swipe down in both Chart and Statistics screens.

As for the iOS version, the forecast relies on OpenWeatherMap API.

You can find the chart library used for this version of the app at the following link: https://github.com/PhilJay/MPAndroidChart

Push Notifications is a work in progress. They are sent whenever inside and outside temperatures go over ordinary ranges.

<img src="https://scontent-ams2-1.xx.fbcdn.net/hphotos-xft1/v/t35.0-12/12325755_1100743643270038_1206296625_o.jpg?oh=3614b53718e7bd67ab42e43a6d368642&oe=565CEE0B" width="200">
<img src="https://scontent-ams2-1.xx.fbcdn.net/hphotos-xpa1/v/t35.0-12/12315052_1100743573270045_1097754471_o.jpg?oh=0fcbd3f336fb6b92207dde2441bde5c8&oe=565DFF10" width="200">
<img src="https://scontent-ams2-1.xx.fbcdn.net/hphotos-xaf1/v/t35.0-12/12333664_1100743646603371_336159890_o.jpg?oh=fe7ad399c8b48de739c3ac1c3732dfa4&oe=565D35F5" width="200">
