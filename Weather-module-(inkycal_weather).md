# Weather module (inkycal_weather)
This is a documentation of the weather module. The weather module creates an image for the top section and contains weather details:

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

