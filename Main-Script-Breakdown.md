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


* * * * * * * * * * * * * * * * * 
Sorry, this page is still not finished yet. Please come back later.
* * * * * * * * * *


That's all there is. Thanks for reading until the very end :)

Unfortunately, I'm by no means an expert in Python. If you have any suggestions or improvement ideas, please try them out first (to confirm they work) and lastly send the suggestion (via issues for now). Thanks for contributing.
