# This file will be updated soon.


# Summary first
In a few sentences, this is what actually happens in the script;
1) On start of the script, a calendar template of the current month is created.
2) After checking your iCal url, the script fetches any Events from your Calendar and displays them as red circles.
3) Fresh weather-data is fetched from openweathermap using your api key for the location you specified
4) After getting a response, a matching icon is displayed on the Calendar.
5) The temperature and humidity are also fetched and displayed from openweathermap.
6) The calendar sleeps until the next full hour, then repeats the steps form 1-5.
7) Thrice a day, at midnight, 12 am and 6 pm, the Calendar 'flushes' all pixels, maintaining crisp colours on the screen


## Libraries and files
At the beginning of the file, you have the libraries:
```
print('importing modules')
from settings import *
from icon_positions_locations import *

from PIL import Image, ImageDraw, ImageFont, ImageOps
import calendar,  pyowm
from ics import Calendar, Event
from datetime import datetime
from time import sleep
try:
    from urllib.request import urlopen
except Exception as e:
    print('It seems the network is offline :(')
    pass
import arrow
```
All of these libraries have different functions. The PIL library (Python Imaging Library) is the main one and is required to generate a picture which the display can show. The Calendar library is used to create the full months template. Pyowm refers to python openweathermap and handles all weather related tasks. With the datetime library, python always knows which day and time it is. As this library uses the internal clock of the Raspberry Pi, it's important to set the correct timezone, as written in the README file. The time lib handles time-specific tasks like waiting until the next full hour. The urllib.requests lib handles the urls of the calendar URLs. If for some reason, the network is offline, python will print this on the shell. Lastly, the arrow lib handles time-specific tasks from events of your iCalendar.

Aside from these fully-fledged libraries, the settings file contains all information required to set up the display with your own information. For less advanced users, the settings.py file is the only file that needs to be changed. Next, the icon_positions_locations file is also imported. As the name suggests, it contains all paths to the icons files and the postions as well as the positions of the fixed icons. Unless you want to modify the icons or positions, this file is of less interest.

```
if display_colours == "bwr":
    import epd7in5b
    epd = epd7in5b.EPD()
    from calibration import calibration

if display_colours == "bw":
    import epd7in5
    epd = epd7in5.EPD()
    from calibration_bw import calibration

```
In the snippet above, the python script imports the correct files required to speak with the screen. As there are differences between the 2-colour and the 3-colour E-Paper version, it's required to use the correct files. Calibration is a function I wrote to fix ghosting issues, which appear more or less in all E-Paper screens. Ghosting is a effect where parts of the old picture get mixed up with the new picture, leading to pale colours on the display and making it harder to read small text fonts. Calibration works by flushing the entire display with a single colour, one at a time and reduces ghosting. Through trial-and-error, the best results are achieved by calibrating the screen about 3 times a day (for the 3-Colour version).

```
EPD_WIDTH = 640
EPD_HEIGHT = 384
font = ImageFont.truetype(path+'Assistant-Bold.ttf', 18)
im_open = Image.open
```
Next, the image dimension is set to fit the entire E-Paper display. A suitable font is also selected and a shortcut is used to open stored images.


## Timings and Calibration
```
def main():
    while True:

        time = datetime.now()
        hour = int(time.strftime("%-H"))

        for i in range(1):
            """At the following hours (midnight, midday and 6 pm), perform
               a calibration of the display's colours"""
            if (hour is 0) or (hour is 12) or (hour is 18):
                print('performing calibration for colours now')
                calibration()

            print('Current date:',time.strftime('%a %-d %b %y'))
            print('Current time:', time.strftime('%H:%M')+'\n')

```
As the E-Paper software should continously, a While-loop is created. To make things a bit more simple, the time and hour are given simpler names. The next part contains the code that is run exactly one time (at every full hour). The script first checks if it's time for a calibration or not. By default, the timings for calibration are at midnight, midday and 6 pm. Next, the current date and time are printed on the console. These help with debugging (the time) or finding out when the script encountered an error.


## Creating the Calendar template
```

            """Create a blank page"""
            image = Image.new('L', (EPD_WIDTH, EPD_HEIGHT), 255)
            draw = (ImageDraw.Draw(image)).bitmap

            """Draw the icon showing the current month"""
            draw(monthplace, im_open(mpath+str(time.strftime("%B"))+'.bmp'))

            """Draw the 3 lines that seperates the top section"""
            draw(seperatorplace, separator)

            """Draw the icons with the weekday-names (Mon, Tue...) and
               draw a circle  on the current weekday"""
            if (week_starts_on == "Monday"):
                calendar.setfirstweekday(calendar.MONDAY)
                draw(weekplace, weekmon)
                draw(weekdaysmon[(time.strftime("%a"))], weekday)

            if (week_starts_on == "Sunday"):
                calendar.setfirstweekday(calendar.SUNDAY)
                draw(weekplace, weeksun)
                draw(weekdayssun[(time.strftime("%a"))], weekday)

            """Using the built-in calendar function, draw icons for each
               number of the month (1,2,3,...28,29,30)"""
            cal = calendar.monthcalendar(time.year, time.month)
            #print(cal) #-uncomment for debugging with incorrect dates

```
In this section, a white picture is generated with the size of the display, generating the background. On this layer, the large icon containing the month number and name is pasted. After drawing the separator (3 lines), the weekday names are pasted. There is a 'if' condition here which allows choosing the correct order of weekday. For example, setting the week_starts_on to Sunday in the settings.py file will write Sunday on the first place, then Monday and so on. By choosing Monday, Monday is shown on the first position, then Tuesday and so on. Using the calendar library, a template of the numbers from the current month is generated. It'll be used later.


## Pasting the full month's template on the E-Paper
```
            for i in cal[0]:
                draw(positions['a'+str(cal[0].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            for i in cal[1]:
                draw(positions['b'+str(cal[1].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            for i in cal[2]:
                draw(positions['c'+str(cal[2].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            for i in cal[3]:
                draw(positions['d'+str(cal[3].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            for i in cal[4]:
                draw(positions['e'+str(cal[4].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            try:
                for i in cal[5]:
                    draw(positions['f'+str(cal[5].index(i)+1)] ,im_open(dpath+str(i)+'.bmp'))
            except IndexError:
                pass
```
This snippet is a bit more complex. It basically 'maps' the generated calendar from the previous snippet on given positions of the E-Paper. Since the calendar from the previous section uses a nested list, it's required to map all integers in each list to the correct positions. Since there are places on the Calendar without any numbers from the current month, the IndexError handling is used.

As for the layout, the month uses a similar layout to a chess-board. A1 represent the top left position, B1, the one below that and so on. The icon_positions_locations.py file handles the positions of the chess-board. 

Despite of all the operations in this snippet, it takes about 1 second to finish this task.


## Text-writing function
```
            def write_text(a,b, text, c,d):#a,b box-size  #c,d box position
                w, h = font.getsize(text)
                if (w, h) > (a, b):
                    raise ValueError('Sorry, your text is too big for the box')
                else:
                    x = int((a / 2) - (w / 2))
                    y = int((b / 2) - (h / 2))
                    space = Image.new('1', (a,b), color=255)
                    ImageDraw.Draw(space).text((x, y), text,  fill=0 ,font=font)
                    image.paste(space.rotate(270,  expand=1), (c,d))
```
The above section defines a function to write text on the display without too many lines of code. What it does is create a box with given dimensions, add text in the box, rotate it by 270° and paste the box at a given position. What's more, it also centres the text in the box and also gives a warning if the text is too large for the box. Here is an example on how to use this function:
`write_text(100,35, 'sample text', 570, 334)`
* 100 is the box width, 35 is the box height. These are seperated by a comma.
* the 'sample text' can be anything that is a string (text) you wish to display.
* 570 means that the bottom left corner of the box is placed 570 pixels above the bottom (x-coordinate). 334 represents the distance of the bottom left corner of the box from the left edge of the display. As for finding out the correct positions, take a look at the ['Display Layout and Bitmaps''](https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/wiki/Display-Layout-and-Bitmaps) page.


## Openweathermap API (all weather related data)
```
            """ Handling Openweathermap API"""
            print("Preparing to fetch data from openweathermap API")
            owm = pyowm.OWM(api_key)
            if owm.is_API_online() is True: #test server connection
                observation = owm.weather_at_place(location)
                print("Fetching weather data...")
                weather = observation.get_weather()
                weathericon = weather.get_weather_icon_name()

                Temperature = str(int(weather.get_temperature(unit='celsius')['temp']))
                Humidity = str(weather.get_humidity())
                print('temperature: '+Temperature +' Â°C')
                print('humidity: '+Humidity+'%')
                print('fetched icon code: '+weathericon)
                print('equivalent to icon: '+weathericons[weathericon]+'\n')
                windspeed= str(int(weather.get_wind()['speed']))
                sunrisetime = str(datetime.fromtimestamp(int(weather.get_sunrise_time(timeformat='unix'))).strftime('%H:%M'))
                sunsettime = str(datetime.fromtimestamp(int(weather.get_sunset_time(timeformat='unix'))).strftime('%H:%M'))
                cloudstatus = str(weather.get_clouds())
                weather_description = (str(weather.get_status()))
                print('Current wind speed: '+windspeed+ 'km/h')
                print('The sunrise today took take place place at: '+sunrisetime)
                print('The sunset today will take place place at: '+sunsettime)
                print('The current Cloud condition is: ' + cloudstatus + '%')
                print('Weather: '+ weather_description)

                """Drawing the fetched weather icon"""
                draw(wiconplace, im_open(wpath+weathericons[weathericon] + '.bmp'))

                """Drawing the fetched temperature"""
                draw(tempplace, tempicon)
                write_text(50,35, Temperature + " Â°C", 605, 334)

                """Drawing the fetched humidity"""
                draw(humplace, humicon)
                write_text(50,35, Humidity + " %", 570, 334)

                """Drawing the fetched sunrise time"""
                draw(sunriseplace, sunriseicon)
                write_text(50,35, sunrisetime, 605, 250)

                """Drawing the fetched sunset time"""
                draw(sunsetplace, sunseticon)
                write_text(50,35, sunsettime, 570, 250)

                """Drawing the fetched wind speed"""
                draw(windiconspace, windicon)
                write_text(75, 35, windspeed+" km/h", 605,135)

                """Write a short weather description"""
                write_text(100,35, weather_description, 570, 100)

            else:
                draw(wiconplace, no_response)
                pass
```
Weather data is fetched by using your API key, city name and country code to access the servers from openweathermap. The response contains a lot of information. The parsing of the information is handled by the pyowm library. Specific weather data is further parsed in a way which can be displayed easily on the E-Paper Calendar. For example, when parsing the temperature, there is a min., current, and max. value. Since only the current temp is of interest, this one is filtered. For now, the current temperature, humidity, sunrise- and sunset time, wind speed and a short weather description are displayed on the E-Paper. What's more is that a fitting weather icon is also displayed at the top left corner of the E-Paper. Using the function to write text from the above section, it becomes quite easy to display all the data on the screen. 

Since for 'free' users of Openweathermap API, the availability of the servers is somewhere around 95%, it means that there are times where fetching data will fail, leading to the termination of the loop. As it's quite troublesome having to start the script each time a server is down, the script performs a small check to see if the servers are up. If not, it skips all parts and simply displays an icon of a cloud with a question mark at the top left corner. That way, the loop can continue even if the servers are down. Hooray!

## Filtering the current month's events
```
            """Filter this months events from your iCalendar/s"""
            print('Fetching this months events from your calendar')
            events_this_month = []
            events_today = []

            for icalendars in ical_urls:
                ical = Calendar(urlopen(icalendars).read().decode())
                for events in ical.events:
                    if(time.now().strftime('%-m %Y') == (events.begin).format('M YYYY')): 
                        events_this_month.append(int((events.begin).format('D')))
                        if time.day == int((events.begin).format('D')):
                            if events.begin.format('HH '+'mm') == "00 00": #full day events
                                events_today.append('today: '+events.name)
                            else:
                                events_today.append(events.name+' at '+events.begin.format('HH '+'mm'))

            events = len(events_today)
            if events == 0:
                print('no events today')
            elif events == 1:
                print(events_today[0])
            elif events == 2:
                print(events_today[0])
                print('+ 1 event')
            else:
                print(events_today[0])
                print('+',events -1, 'events')
```
The above snippet takes the events from your iCalendar, filters the events from the current month (and year) and adds them to a list named 'events_this_month'. This list then contains the integers on days you have events. For exmaple, the list may look like this: [3,14,28], indicating you have events in these days of the current month. You may have noticed that there is also another list, the 'events_today' list. As the name suggests, it contains events you have today, but in contrast to the previous list also contains the name and time of the event. As there are also full-day events which run from midnight to midnight, the starting time is irrelevant. For such events, the starting time is not saved in the list, but rather a special formatting is saved. In this case, full day-events will be saved in the list as: 'today: New Year's Eve'. The last section handles multiple events within the same day. As the space on the display is rather limited, explicitly writing all events from today will make it look a bit messy. The solution to this is to display only the first event. For any others, a plus sign will indicate how many events you have today. For example, you have three events today. Event1, Event2 and Event3. This is formatted to: Event1 + 2 more events. Currrently, this feature is not yet implemented (just not shown on the display), but the snippet for this task is ready.

## Adding event 'circles' on the E-Paper.
```
            """Draw circles on any days which include an Event"""
            for x in events_this_month:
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
```
With the list (events_this_month) created, it's time to display the events on the correct positions. The procedure for handling this task is no different from the 'Pasting the full month's template on the E-Paper' section. In short, the mapping from the chess-board-like layout is used to draw circles on days you have events.


## Adding current day 'square' icon on the current day of the month
```
            """Draw a square with round corners on today's date"""
            today = time.day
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
```
Similarly to the snippet in the previous section, this section handles drawing a square (with round corner) on the current day of month. As usual, the chess-board mapping is used to draw the square at the correct position.

## Displaying the picture on the E-Paper
```
            print('\n'+'initialising E-Paper Display')
            epd.init()
            sleep(5)
            print('Converting image to data and sending it to the display...'+'\n')
            epd.display_frame(epd.get_frame_buffer(image))

            # delete the list so deleted events can be removed from the list
            del events_this_month[:]
            del events_today[:]
            print('data sent successfully'+'\n')
            print('letting the display sleep until the next hour')
            epd.sleep()
```
E-Papers work slightly different from standard LCDs due to the different nature of displaying a picture. They are only 'powered on' when the picture needs to be updated. It's therefore required to initialise (wake the E-Paper up) each time the E-Paper needs updating and putting it to sleep when the picture has been updated. After the initialisation, the picture created, existing only in memory until now, is converted to a buffer. With a resolution of 640x384px, it equals to roughly 250k individual pixels. As this is quite a large number and a CPU demanding task, it takes a relatively long time (around 20-30s) to convert all the data. After creating the buffer, the buffer is sent to the E-Paper display via the SPI from the Raspberry Pi. Once again, as the speed of transfer from the SPI is also limited on the Rapsberry Pi, it also takes around 10s to send the entire buffer to the E-Paper. After receiving the buffer, the E-Paper then updated the screen after flashing a few times. On the black-and-white E-Paper it takes around 5 seconds while the 3-colour E-Paper takes around 25 seconds.

In this step, the lists including the events are also emptied. The reason is that if they would not be deleted, the same events would be added in the next loop, leading to incorrect number of events. What's more is the fact that events from your iCal can't only be added, they can also be deleted. Let's say you deleted an event from your iCalendar. If the list is not emptied, that event will also show up on the next update, which would not be desired.


## Preparing for the next screen-update
```
            for i in range(1):
                nexthour = ((60 - int(time.strftime("%-M")))*60) - (int(time.strftime("%-S")))
                sleep(nexthour)

if __name__ == '__main__':
    main()
```
After updating the E-Paper and putting the screen back to sleep, the script waits until the next full hour. The way the script finds out when to update is by calculating the seconds until the next full hour and 'sleeping' until then. Then, the loop is repeated.


That's all there is. Thanks for reading until the very end :)

Unfortunately, I'm by no means an expert in Python. If you have any suggestions or improvement ideas, please try them out first (to confirm they work) and lastly send the suggestion via PR (Pull Requests) or by opening an issue. Thanks for contributing.
