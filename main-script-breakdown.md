## Libraries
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
`calendar.setfirstweekday(calendar.MONDAY)` can be set to `Sunday` or `Monday`, whichever you prefer.


