# Summary first
In a few sentences, this is what actually happens in the script;
1) On start of the script, a calendar template of the current month is created.
2) After checking your iCal url, the script fetches any Events from your Calendar and displays them as red circles.
3) Fresh weather-data is fetched from openweathermap using your api key for the location you specified
4) After getting a response, a matching icon is displayed on the Calendar.
5) The temperature and humidity are also fetched and displayed from openweathermap.
6) The calendar sleeps until the next full hour, then repeats the steps form 1-5.
7) 3 times a day, at midnight, 12 am and 6 pm, the Calendar 'flushes' all pixels, maintaining crisp colours on the screen

## Breakdown of libraries
* `epd7in5b` waveshare's library for driving the E-Paper Display
* `PIL` (Pillow, a Python imaging library) is used to create the picture to be displayed.
* `calendar` as the name suggests, it handles calendar operations 
* `Pyowm` A python wrapper for openweathermap's api. Used to get real-time weather data from openweathermap
* `ics` A library for parsing icalendar data. Ics handles events from your icalendar url
* `datetime` Creates a datestamp on the upper left corner of the E-Paper is the following format: 'Wed 28 Aug 18'
* `time` is used to create a countdown, triggering a refresh at every full hour
* `urllib.request` allows calendar urls to be read.
* `calibration' (module). A simple script written to 'flush' all pixels every once in a while to prevent 'ghosting'

## Fetching data from a icalendar url
* `url = "https://some-website/some-calendar.ics"` This url is 'read', and passed on to the ics module for pasrsing the calendar.

## Full month calendar
* `calendar.setfirstweekday(calendar.MONDAY)` 
can be set to `Sunday` or `Monday`, whichever you prefer. The E-Paper calendar will automatically adapt your settings and show the correct layout. This also serves as the template.

## Fetching Events
* `c = Calendar(urlopen(url).read().decode('UTF-8'))` and `e = Event()`
Parse the calendar from your iCal url.

## Parameters
* `open = Image.open` and` EPD_WIDTH = 640` and `EPD_HEIGHT = 384`

Image.open is a shortcut, the rest specifies the dimensions of the E-Paper-Calendar in pixels.

## Icons and fonts
* `path = '/home/pi/E-Paper-Master/Calendar/'`
* `wpath = path+'weather-icons/'`
* `mpath = path+'months/'`
* `dpath = path+'days/'`
* `font = ImageFont.truetype(path+'Assistant-Bold.ttf', 18)`
* `weekday =               open(path+'other/weekday.bmp')`
* `eventicon =             open(path+'other/event.bmp')`
* `dateicon =              open(path+'other/today.bmp')`
* `tempicon =              open(path+'other/temp-icon.bmp')`
* `humicon =               open(path+'other/hum-icon.bmp')`
* `weekmon =               open(path+'other/week-mon.bmp')`
* `weeksun =               open(path+'other/week-sun.bmp')`
* `bar =                   open(path+'other/bar.bmp')`

All of these are simply paths to icons. The font specifies the font to write the date, temperature and humidity.

## A bit of complex stuff
* `weekdaysmon = {'Mon': (416,3), 'Tue': (416,57), 'Wed': (416,111), 'Thu': (416,165), 'Fri': (416,219), 'Sat': (416,273), 'Sun':(416,327)}`
* `weekdayssun = {'Sun': (416,3), 'Mon': (416,57), 'Tue': (416,111), 'Wed': (416,165), 'Thu': (416,219), 'Fri': (416,273), 'Sat':(416,327)}`
* `positions = {'a1': (351, 3), 'a2': (351, 57), 'a3': (351, 111), 'a4': (351, 165),  'a5': (351, 219), 'a6': (351, 273), 'a7': (351, 327),
'b1': (284, 3), 'b2': (284, 57), 'b3': (284, 111), 'b4': (284, 165), 'b5': (284, 219), 'b6': (284, 273), 'b7': (284, 327),
'c1': (217, 3), 'c2': (217, 57), 'c3': (217, 111), 'c4': (217, 165), 'c5': (217, 219), 'c6': (217, 273), 'c7': (217, 327),
'd1': (150, 3), 'd2': (150, 57), 'd3': (150, 111), 'd4': (150, 165), 'd5': (150, 219), 'd6': (150, 273), 'd7': (150, 327),
'e1': (83, 3), 'e2': (83, 57), 'e3': (83, 111), 'e4': (83, 165), 'e5': (83, 219), 'e6': (83, 273), 'e7': (83, 327),
'f1': (16, 3), 'f2': (16, 57), 'f3': (16, 111), 'f4': (16, 165), 'f5': (16, 219), 'f6': (16, 273), 'f7': (16, 327)}`
* `weathericons = {'01d': 'wi-day-sunny', '02d':'wi-day-cloudy', '03d': 'wi-cloudy',
'04d': 'wi-cloudy-windy', '09d': 'wi-showers', '10d':'wi-rain',
'11d':'wi-thunderstorm', '13d':'wi-snow', '50d': 'wi-fog',
'01n': 'wi-night-clear', '02n':'wi-night-cloudy',
'03n': 'wi-night-cloudy', '04n': 'wi-night-cloudy',
'09n': 'wi-night-showers', '10n':'wi-night-rain',
'11n':'wi-night-thunderstorm', '13n':'wi-night-snow',
'50n': 'wi-night-alt-cloudy-windy'}`

The Python Image library, Pillow (a fork of PIL), uses pixel positions to assign a place. For example, (416,3) means 416 pixels to the right (x-coordinate) and 3 pixels down (y-coordinate). Since the Calendar is used vertically, but intended to be used horizontally, it leads to a bit of confusion with the correct co-ordinates. Simply ignore this section

Next, we have a `positions` dictionary. 




