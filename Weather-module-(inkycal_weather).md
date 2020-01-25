# Weather module (inkycal_weather)

Location: `home/pi/Inky-Calendar/modules/inkycal_calendar.py`

This is a documentation of the weather module. The weather module creates an image for the top section and contains weather details: Please note that you will need an openweathermap api-key and your location to fetch live weather. Instructions on how to get your api-key are found below.

<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/weather.png" width=500 >

## Adjusting preferences
Some details of the weather module can be changed to suit personal preferences:

| Option | Explanation |
| ------ | ----------- |
| `round_temperature` | rounds the temperature. **Default Value:**  `True`. Set to `False` to show temperature with 1 decimal place |
| `round_windspeed` | rounds the windspeed. **Default Value:**  `True`. Set to `False` to show windspeed with 1 decimal place |
| `use_beaufort` | Beaufort is a wind scale and used to make it easier to understand the wind speed. [Click here for more info about the beaufort scale](https://simple.wikipedia.org/wiki/Beaufort_scale) **Default Value:**  `True`. Set to `False` to use units set by the settings file (either m/s for `metric` or miles per hour for `imperial` |
| `show_wind_direction` | Shows the wind direction as letters (e.g. NE). **Default Value:**  `False`. Set to `True` to display the wind direction as **letters** |
| `use_wind_direction_icon` | Uses an compass-like icon to visually show the wind angle. **Default Value:**  `False`. Set to `True` to use the wind direction icon |
| `now_str` | Use a self-defined translation of the word 'now' (current weather). **Default Value:**  `'now'` |

## Getting an openweathermap api-key

To get live weather data, you need to add an openweathermap api-key in the settings file (or via the web-interface).

To generate your own api_key, simply [register or sign in at openweathermap here](**https://home.openweathermap.org/users/sign_up**)
<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/openweathermap-login.png?raw=true" width="800">

Next, navigate to the **[api-keys section](https://home.openweathermap.org/api_keys)**. Give your key a name and click on 'generate'.
<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/openweathermap-create-key.png?raw=true" width="800">

Please note that a newly created api-key will take some time (usually a few hours) to activate before it can be used.

## Choosing the correct location
'location' refers to a place near you which provides live weather data. Openweathermap has a large network, but sometimes, weather data might not be available for your city/town. In this case, you can select a place near you (a neighbouring city for example) for fetching live weather data.

To get a location which the openweathermap-api understands, please head to [openweathermap](openweathermap.com) and enter your city name in the search box. After hitting enter, you should get something similar to this:
<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/openweathermap-location.png?raw=true" width=800>

The location in this case is the text marked with the red circle. In this case, it's `London, GB`. Simply copy this and paste it in the settings file so the location is set:
`location = 'London, GB'`

