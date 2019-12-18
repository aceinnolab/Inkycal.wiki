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

## Initialising
```python
"""Set the optional parameters"""
decimal_places_temperature = None if round_temperature == True else 1 # Set decimal places for temperature
decimal_places_windspeed = None if round_windspeed == True else 1 # Set decimal places for windspeed

print('Initialising weather...', end=' ')
owm = pyowm.OWM(api_key, language=language) # Set up weather using the provided api-key and chosen language
print('Done')
```

## Setup
```python

"""Icon-code to unicode dictionary for weather-font"""
weathericons = {
  '01d': '\uf00d', '02d': '\uf002', '03d': '\uf013',
  '04d': '\uf012', '09d': '\uf01a', '10d': '\uf019',
  '11d': '\uf01e', '13d': '\uf01b', '50d': '\uf014',
  '01n': '\uf02e', '02n': '\uf013', '03n': '\uf013',
  '04n': '\uf013', '09n': '\uf037', '10n': '\uf036',
  '11n': '\uf03b', '13n': '\uf038', '50n': '\uf023'
  } # dictionary for looking up weather icon codes

"""Add a border to increase readability"""
border_top = int(top_section_height * 0.05) # Create a border at the top (and bottom) which is 5% of the top-section height
border_left = int(top_section_width * 0.02) # Create a border left and right which is 2% of the top-section width

"""Calculate size for each weather sub-section"""
row_height = (top_section_height-(border_top*2)) // 3  # Create 3 rows in the top-section with equal heights
coloumn_width = (top_section_width-(border_left*2)) // 7 # Create 7 coloumns with equal width

"""Calculate paddings"""
x_padding = int( (top_section_width % coloumn_width) / 2 ) # Use padding to center everything on the x-axis
y_padding = int( (top_section_height % row_height) / 2 ) # Use padding to center everything on the y-axis

"""Allocate sizes for weather icons"""
icon_small = row_height # Weather icons have 2 sizes. The size of the smaller icon is the size of one row
icon_medium = row_height * 2 # Weather icons have 2 sizes. The size of the larger icon is the size of two rows

"""Calculate the x-axis position of each coloumn"""
coloumn1 = x_padding                 # Find the x-axis position of coloumn 1 (left)
coloumn2 = coloumn1 + coloumn_width  # Find the x-axis position of coloumn 2 
coloumn3 = coloumn2 + coloumn_width  # Find the x-axis position of coloumn 3 
coloumn4 = coloumn3 + coloumn_width  # Find the x-axis position of coloumn 4 
coloumn5 = coloumn4 + coloumn_width  # Find the x-axis position of coloumn 5 
coloumn6 = coloumn5 + coloumn_width  # Find the x-axis position of coloumn 6 
coloumn7 = coloumn6 + coloumn_width  # Find the x-axis position of coloumn 7 (right)

"""Calculate the y-axis position of each row"""
row1 = y_padding          # Get the y-axis position of the first row
row2 = row1 + row_height  # Get the y-axis position of the second row
row3 = row2 + row_height  # Get the y-axis position of the third row

"""Allocate positions for current weather details"""
# With the newly created table-like structure of rows and coloumns, set positions for specific information.
text_now_pos = (coloumn1, row1)         # Position of title of current weather
weather_icon_now_pos = (coloumn1, row2) # Current weather icon position

temperature_icon_now_pos = (coloumn2, row1)        #Position for temperature icon
temperature_now_pos = (coloumn2+icon_small, row1)  #Position for current temperature 
humidity_icon_now_pos = (coloumn2, row2)           #Position for humidity icon
humidity_now_pos = (coloumn2+icon_small, row2)     #Position for current humidity
windspeed_icon_now_pos = (coloumn2, row3)          #Position for windspeed icon
windspeed_now_pos = (coloumn2+icon_small, row3)    #Position for current windspeed

moon_phase_now_pos = (coloumn3, row1)              #Position for moon phase (icon)
sunrise_icon_now_pos = (coloumn3, row2)            #Position for sunrise icon
sunrise_time_now_pos = (coloumn3+icon_small, row2) #Position for sunrise time
sunset_icon_now_pos = (coloumn3, row3)             #Position for sunset icon
sunset_time_now_pos = (coloumn3+ icon_small, row3) #Position for sunset time

"""Allocate positions for weather forecast after 3 hours"""
text_fc1_pos = (coloumn4, row1)           #Position of the title for the first forecast
icon_fc1_pos = (coloumn4, row2)           #Position of the weather icon for the first forecast
temperature_fc1_pos = (coloumn4, row3)    #Position of temperature for the first forecast

"""Allocate positions for weather forecast after 6 hours"""
text_fc2_pos = (coloumn5, row1)           #Position of the title for the second forecast
icon_fc2_pos = (coloumn5, row2)           #Position of the weather icon for the second forecast
temperature_fc2_pos = (coloumn5, row3)    #Position of temperature for the second forecast

"""Allocate positions for weather forecast after 9 hours"""
text_fc3_pos = (coloumn6, row1)           #Position of the title for the third forecast
icon_fc3_pos = (coloumn6, row2)           #Position of the weather icon for the third forecast
temperature_fc3_pos = (coloumn6, row3)    #Position of temperature for the third forecast

"""Allocate positions for weather forecast after 12 hours"""
text_fc4_pos = (coloumn7, row1)           #Position of the title for the forth forecast
icon_fc4_pos = (coloumn7, row2)           #Position of the weather icon for the fourth forecast
temperature_fc4_pos = (coloumn7, row3)    #Position of temperature for the fourth forecast

"""Windspeed (m/s) to beaufort (index of list) conversion"""
# Use the following list to calculate the beaufort wind speed. The index shows the beaufort scale value.
windspeed_to_beaufort = [0.02, 1.5, 3.3, 5.4, 7.9, 10.7, 13.8, 17.1, 20.7,
  24.4, 28.4, 32.6, 100]
```

## Additional functions
```python
""Function to convert tempertures from kelvin to celcius or fahrenheit"""
def to_units(kelvin):
  degrees_celsius = round(kelvin - 273.15, ndigits = decimal_places_temperature)
  fahrenheit = round((kelvin - 273.15) * 9/5 + 32,
                     ndigits = decimal_places_temperature)
  if units == 'metric':
    conversion = str(degrees_celsius) + '°C'
      
  if units == 'imperial':
    conversion = str(fahrenheit) + 'F'

  return conversion
```
The above function converts Kelvins to either degrees Celcius or Fahrenheit, whichever unit is specified in the settings file (metric or imperial). It also returns the value with the correct number of decimal places or rounds the value if specified in the preferences.

```python
def red_temp(negative_temperature):
  if display_type == 'colour' and negative_temperature[0] == '-' and units == 'metric':
    colour = 'red'
  else:
    colour = 'black'
  return colour
```
The function red_temp is pretty handy in cold conditions. It changes the colour of the temperature to red if the temperature is negative. This will help you make the necessary preparations in case there is ice.


```python
def to_hours(datetime_object, simple = False):
"""Function to convert time objects to specified format 12/24 hours"""
"""Simple means just the hour and if 12 hours, am/pm as well"""
  if hours == '24':
    if simple == True:
      converted_time = datetime_object.format('H') + '.00'
    else:
      converted_time = datetime_object.format('HH:mm')
  else:
    if simple == True:
      converted_time = datetime_object.format('H a')
    else:
      converted_time = datetime_object.format('hh:mm')
  return str(converted_time)
```
Since the software supports 12-hour and 24-hour format, a function was required that could manage the conversion of the time to the correct hour format. Additionally, it also offers a 'simple' option, which will omit the minutes from a time object and replace them with (.00). For the 12-hour format, if the 'simple' option is activated, it omits the minutes and adds a 'am / pm ' sign after the hour.


```python
"""Choose font optimised for the weather section"""
fontsize = 8
font = ImageFont.truetype(NotoSans+'.ttf', fontsize)
fill_height = 0.8

while font.getsize('hg')[1] <= (row_height * fill_height):
  fontsize += 1
  font = ImageFont.truetype(NotoSans+'.ttf', fontsize)
```
The above snippet selects the NotoSans font and sets up the font with a fontsize of 8 (which is the smallest font readable on the E-Paper displays). Then, it keeps increasing the fontsize until it can utilise all of the specified height. AThe fill height is specified to ensure that letters don't touch each other from the top or bottom. In this case, the maximum fill height is 80% of the row height.

## Main programm

* Weather setup:
```python
 """Connect to Openweathermap API and fetch weather data"""
  if top_section == "Weather" and api_key != "" and owm.is_API_online() is True: # do some checks
    try:
      print('Weather module: Connectivity check passed, Generating image...', # print message
        end = '')
      current_weather_setup = owm.weather_at_place(location)                  # Set up weather for the given location
      weather = current_weather_setup.get_weather()                           # Grab the weather details for the location

      """Set-up and get weather forecast data"""                              
      forecast = owm.three_hours_forecast(location)                           # Set up weather forecast for the location
```

* Timings and forecasts setup

```python
      """Round the hour to the nearest multiple of 3"""
      now = arrow.now(tz=get_tz())        # Get the current time and timezone
      if (now.hour % 3) != 0:
        hour_gap = 3 - (now.hour % 3)
      else:
        hour_gap = 3                      # Find the hour gap until the next multiple of three

      """Prepare timings for forecasts"""
      fc1 = now.replace(hours = + hour_gap)        # Set up first forecast time (within 3 hours form now)
      fc2 = now.replace(hours = + hour_gap + 3)    # Set up second forecast time (within 6 hours form now)
      fc3 = now.replace(hours = + hour_gap + 6)    # Set up third forecast time (within 9 hours form now)
      fc4 = now.replace(hours = + hour_gap + 9)    # Set up fourth forecast time (within 12 hours form now)

      """Prepare forecast objects for the specified timings"""
      forecast_fc1 = forecast.get_weather_at(fc1.datetime)     # Get weather details for forecast 1
      forecast_fc2 = forecast.get_weather_at(fc2.datetime)     # Get weather details for forecast 2
      forecast_fc3 = forecast.get_weather_at(fc3.datetime)     # Get weather details for forecast 3
      forecast_fc4 = forecast.get_weather_at(fc4.datetime)     # Get weather details for forecast 4
```

* Getting forecast information

```python
      """Get the current temperature and forcasts temperatures"""
      temperature_now = to_units(weather.get_temperature()['temp'])
      temperature_fc1 = to_units(forecast_fc1.get_temperature()['temp'])
      temperature_fc2 = to_units(forecast_fc2.get_temperature()['temp'])
      temperature_fc3 = to_units(forecast_fc3.get_temperature()['temp'])
      temperature_fc4 = to_units(forecast_fc4.get_temperature()['temp'])

      """Get current and forecast weather icon names"""
      weather_icon_now = weather.get_weather_icon_name()
      weather_icon_fc1 = forecast_fc1.get_weather_icon_name()
      weather_icon_fc2 = forecast_fc2.get_weather_icon_name()
      weather_icon_fc3 = forecast_fc3.get_weather_icon_name()
      weather_icon_fc4 = forecast_fc4.get_weather_icon_name()
```