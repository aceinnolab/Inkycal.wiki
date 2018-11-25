# Summary first
In a few sentences, this is what actually happens in the script;
1) On start of the script, a calendar template of the current month is created.
2) After checking your iCal url, the script fetches any Events from your Calendar and displays them as red circles.
3) Fresh weather-data is fetched from openweathermap using your api key for the location you specified
4) After getting a response, a matching icon is displayed on the Calendar.
5) The temperature and humidity are also fetched and displayed from openweathermap.
6) The calendar sleeps until the next full hour, then repeats the steps form 1-5.
7) Thrice a day, at midnight, 12 am and 6 pm, the Calendar 'flushes' all pixels, maintaining crisp colours on the screen

## Attention: 
**The following breakdown and explanations are based on v1.1. The latest version of this script is v1.3. Some things have changed but more than 90% of the initial script is as it was before. Therefore, not everything below might be up to date.**

A short description of the code and functions are now provided in the main script (v1.3), before each function.

## Breakdown of libraries
* `epd7in5b` waveshare's library for driving the E-Paper Display
* `PIL` (Pillow, a Python imaging library) is used to create the picture to be displayed.
* `calendar` as the name suggests, it handles calendar operations 
* `Pyowm` A python wrapper for openweathermap's api. Used to get real-time weather data from openweathermap
* `ics` A library for parsing icalendar data. Ics handles events from your icalendar url
* `datetime` Creates a datestamp on the upper left corner of the E-Paper is the following format: 'Wed 28 Aug 18'
* `time` is used to create a countdown, triggering a refresh at every full hour
* `urllib.request` allows calendar urls to be read.
* `calibration` (module). A simple script written to 'flush' all pixels every once in a while to prevent 'ghosting'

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

Next, we have a `positions` dictionary. This one does a clever job. Instead of re-typing (416, 3), we store this as a name. The naming is derived from a chess board. For 'a5', it means first row, 5th coloumn. It's used as the template on where the days of the month go.

`weathericons` is yet another dictionary. Openweathermap sends a response (like `01d`, which means it's sunny and daytime). Through this dictionary, the Calendar understands what the values mean. Each of these names (`wi-day-sunny`) presents an icon. 

## Main Loop
* `def main():
*    while True:`
After all parameters have been stored nicely, the main loop starts. It also means that it won't stop by itself unless there is a good reason to (invalid openweathermap api key, invalid location, invalid iCal url or network loss).

## Timer and Calibration
* `time = datetime.now()
        hour = int(time.strftime("%-H"))
        for i in range(1):
            if hour is 0:
                calibration()
            if hour is 12:
                calibration()
            if hour is 18: #change to 18
                calibration()`
Here, the hour integer is found and parsed. the program checks if it's midnight, midday or 6 pm. If it is, it starts the Calibration. During the calibration process, the screen will display a single colour throughout the screen (first black, then red and lastly white). If the calibration is not performed, the screen starts to show 'ghosting'. A few pixels will then not show the desired colour, making the screen look a bit dull.

## The Template 
* `image = Image.new('L', (EPD_WIDTH, EPD_HEIGHT), 255)
            draw = (ImageDraw.Draw(image)).bitmap           
            draw(monthplace, Image.open(mpath+str(time.strftime("%B"))+'.bmp'))
            if calendar.firstweekday() == 0:
                draw(weekplace, weekmon)                
            if calendar.firstweekday() == 6:
                draw(weekplace, weeksun)      
            draw(barplace, bar) `
First, we create a new, white image. Then we paste the name of the month (e.g. November) to the correct place. Next, the weekday's names are displayed. If you set Sunday as the first weekday, it will show the correct icon as well.

* `            for i in cal[0]:
                draw(positions['a'+str(cal[0].index(i)+1)] ,open(dpath+str(i)+'.bmp'))
            for i in cal[1]:
                draw(positions['b'+str(cal[1].index(i)+1)] ,open(dpath+str(i)+'.bmp'))
            for i in cal[2]:
                draw(positions['c'+str(cal[2].index(i)+1)] ,open(dpath+str(i)+'.bmp'))
            for i in cal[3]:
                draw(positions['d'+str(cal[3].index(i)+1)] ,open(dpath+str(i)+'.bmp'))
            for i in cal[4]:
                draw(positions['e'+str(cal[4].index(i)+1)] ,open(dpath+str(i)+'.bmp'))
            try:
                for i in cal[5]:
                    draw(positions['f'+str(cal[5].index(i)+1)] ,Image.open(dpath+str(i)+'.bmp'))
            except IndexError:
                pass `
In this part, the calendar generated in python is displayed on the E-Paper. 'a' refers to the chess-board like layout.

## Openweathermap API
*  `        owm = pyowm.OWM('Your Openweathermap API')
            observation = owm.weather_at_place('Your City, Your Country Name')
            weather = observation.get_weather()
            weathericon = weather.get_weather_icon_name()
            Temperature = str(int(weather.get_temperature(unit='celsius')['temp']))
            Humidity = str(weather.get_humidity()`
Parses the data from openweathermap's api, storing the 'usable' information.
* `         draw(wiconplace, open(wpath+weathericons[weathericon]+'.bmp'))`
Finds the correct weather icon and displays it at the correct poition

*           space1=Image.new('1', (115,25), color=255)
            measure1= ImageDraw.Draw(space1)
            date = ImageDraw.Draw(space1)
            date.text((2, 3), (time.strftime('%a %-d %b %y')),  font=font, fill=0)
            rotate1 = space1.rotate(270,  expand=1)
            image.paste(rotate1, (595,20))
This section handles the date and displays it in a nice format. It looks a little more complex as it as to be rotated.

*           space2 = Image.new('1', (50,35), color=255)
            measure2= ImageDraw.Draw(space2)
            temperature = ImageDraw.Draw(space2)
            temperature.text((2, 8), (Temperature + " °C"),  fill=0 ,font=font)
            rotate2 = space2.rotate(270,  expand=1)
            image.paste(rotate2, (605,334))
This section handles the temperature and displays it on the top right corner. It looks a little more complex as it as to be rotated.

*          space3 = Image.new('1', (50,35), color=255)
            measure3= ImageDraw.Draw(space3)
            humidity = ImageDraw.Draw(space3)
            humidity.text((4, 8), (Humidity +'%'),  fill=0 ,font=font)
            rotate3 = space3.rotate(270,  expand=1)
            image.paste(rotate3, (570,334))
And again, here the humidity is fetched from openweathermap and displayed just below the temperature.

# Weekday handling
*           if calendar.firstweekday() == 0:
                draw(weekdaysmon[(time.strftime("%a"))], weekday)
            if calendar.firstweekday() == 6:
                draw(weekdayssun[(time.strftime("%a"))], weekday)
Handle the current weekday (e.g. mon)
*           print('It is currently:',time.strftime('%a %-d %b %y'))
            print('The current time is:', time.strftime('%H:%M'))
Just for confirming that the time and date are correct. If the calendar displays a wrong date (e.g. 4th April when in your country it's still the third) this can help debug the issue. 

# Parsing Events
*           elist = []
            for events in c.events:
                if str(time.year) in str((events.begin).format('YYYY')):
                    if str(time.month) in str((events.begin).format('M')):
                        elist.append(int((events.begin).format('D')))
            print('In this month, you have',len(elist),'Events')
We create a list, find out when you events are taking place and prepare a list for later use. At the end of the loop, it's deleted since events can also be deleted from any icalendar.

*           for x in elist:
                if x in cal[0]:
                    draw(positions['a'+str(cal[0].index(x)+1)] ,eventicon)
                if x in cal[1]:
                    draw(positions['b'+str(cal[1].index(x)+1)] ,eventicon)
                if x in cal[2]:
                    draw(positions['c'+str(cal[2].index(x)+1)] ,eventicon)
                if x in cal[3]:
                    draw(positions['d'+str(cal[3].index(x)+1)] ,eventicon)
                if x in cal[4]:
                    draw(positions['e'+str(cal[4].index(x)+1)] ,eventicon)
                try:
                    if x in cal[5]:
                        draw(positions['f'+str(cal[5].index(x)+1)] ,eventicon)
                except IndexError:
                    pass
Here, the list with your events is processed further. Using the chess layout from before, it displays a red circle on any day/ days which contain an event.

# Day of the month handler
*           today = time.day
            if today in cal[0]:
                draw(positions['a'+str(cal[0].index(today)+1)] ,dateicon)
            if today in cal[1]:
                draw(positions['b'+str(cal[1].index(today)+1)] ,dateicon)
            if today in cal[2]:
                draw(positions['c'+str(cal[2].index(today)+1)] ,dateicon)
            if today in cal[3]:
                draw(positions['d'+str(cal[3].index(today)+1)] ,dateicon)
            if today in cal[4]:
                draw(positions['e'+str(cal[4].index(today)+1)] ,dateicon)
            try:
                if today in cal[5]:
                    draw(positions['f'+str(cal[5].index(today)+1)] ,dateicon)
            except IndexError:
                    pass
So far, python has created a calendar but doesn't yet know what day it is (xD). The above section handles that.

# Final part
*           draw(tempplace, tempicon)
            draw(humplace, humicon)
            epd.display_frame(epd.get_frame_buffer(image))
In the last part, a temperature and a humidity icon are displayed on the top right corner of the E-Paper.
Then, the finished image, which only existed in memory, is passed on to the E-Paper. It converts black to white, white to black and grey to red. This is also the reason why all icons have inverted colours. After transmission, it takes about 30s to fully update the screen with the latest info.
*           del elist[:]
The list containing the events and their dates is deleted so everything's fine even if you delete an event from your iCal calendar.
*           for i in range(1):
                nexthour = ((60 - int(time.strftime("%-M")))*60) - (int(time.strftime("%-S")))
                sleep(nexthour)
Finally, the E-Paper is put to sleep until the next full hour. As it takes some time to finish all these processes, the screen starts updating exactly 1min and 40 seconds past each full hour.

That's all there is. Thanks for reading until the very end :)

Unfortunately, I'm by no means an expert in Python. If you have any suggestions or improvement ideas, please try them out first (to confirm they work) and lastly send the suggestion (via issues for now). Thanks for contributing.
