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
`url = "https://some-website/some-calendar.ics"` This url is 'read', and passed on to the ics module for pasrsing the calendar.

## Full month calendar
`calendar.setfirstweekday(calendar.MONDAY)` can be set to `Sunday` or `Monday`, whichever you prefer. The E-Paper calendar will automatically adapt your settings and show the correct layout. This also serves as the template.

## Fetching Events
`c = Calendar(urlopen(url).read().decode('UTF-8'))` and `e = Event()`
Parse the calendar from your iCal url.

## Parameters
`open = Image.open` and` EPD_WIDTH = 640` and `EPD_HEIGHT = 384`

Image.open is a shortcut, the rest specifies the dimensions of the E-Paper-Calendar in pixels.

`path = '/home/pi/E-Paper-Master/Calendar/'`
wpath = path+'weather-icons/'`
mpath = path+'months/'`
dpath = path+'days/'`
font = ImageFont.truetype(path+'Assistant-Bold.ttf', 18)`



