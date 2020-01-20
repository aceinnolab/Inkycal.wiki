# F.A.Q (Frequently asked questions)

## Is my E-Paper display supported?
Although this software was written specifically for the 7.5" E-Paper (640x384) display from waveshare/gooddisplay, support for more E-Paper displays has been added. At the moment, the following E-Papers are supported:
* 4.2" E-Paper black-white
* 4.2" E-Paper black-white-red/yellow
* 5.83" E-Paper black-white
* 5.83" E-Paper black-white-red/yellow
* 7.5" E-Paper black-white (640x384px)
* 7.5" E-Paper black-white-red/yellow (640x384px)
* 7.5" E-Paper black-white (800x400px)
* 7.5" E-Paper black-white-red/yellow (800x400px)

## Calendar Errors
```
Traceback (most recent call last):
c = Calendar(urlopen(url).read().decode('UTF-8'))
```
* In 90% of the cases, the Error is caused by an incorrect url. To exclude that this is the case, copy the iCal url from the settings.py file and past it in a iCal-validator, such as the one provided here:
[iCal Validator](https://icalendar.org/validator.html)

* Sometimes, it's possible that the server of your iCalendar (e.g. Yahoo Calendar) is down. This happens quite often for long times with yahoo -> use Google Calendar. Google Calendar has proven to be quite reliable, even in the long-term.

## Nothing is displayed (correctly)

If the software is actually running correctly (use `python3 /home/pi/Inky-Calendar/modules/inkycal.py` to test the programm), but nothing is displayed, the issue usually lies with the following:

* Check if SPI (Serial Port interface) is enabled. Instructions on that are in the README file of this repo.

* Check your connections to see if there are loose cables. The ribbon/flex cables waveshare provides with the kit have to be plugged in in a certain way (metal ends of the cables should face upwards to the connector).

* You have used waveshare's files and methods to set up the hardware and switched to this software later on. There are a few incompatibilities with waveshare's code and my code including software versions, python2/3 support). If you were using this, please use a fresh install of Raspbian and use the simple single-line installer (instructions in the README page).

* Wait. Due to the nature of E-Paper displays, they neeed to be 'flushed' with pixels of the same colour on the entire screen to prevent 'ghosting', an effect where you see parts of the older image along with the new image. To prevent this, at given times the E-Paper will do a 'calibration', where the screen will show black, white and, if available, red/yellow colour. This is nothing special and is required to keep the colours nice and bright. The calibration takes about 20 mins on the Black, White and Red Display and a few minutes on the Black and White display.

## The script is not running anymore without changing anything
Sometimes, it's possible that the openweathermap API servers have invalid SSL certificates or throw some errors. When the issue lies with the SSL certificate, the script will fail until the SSL certificate is fixed. In this case, try rebooting the Raspberry Pi or restarting the script after some while. 

## I want to disable the auto-start feature for the software
If you are developing the software, it's not so ideal if the auto-start script (supervisor) is running. There might be more reasons as to why to you don't want to run the software at boot. In that case, below are a few commands to help you get started:

`sudo service supervisor stop Inky-Calendar` -> stop the software from running. On your next boot, it will start again.

`sudo service supervisor start Inky-Calendar` -> start the software now if you've stopped it.

`sudo service supervisor reload Inky-Calendar` -> any changes made to the software will not be implemented (except after rebooting) or after this command is run.

## My Openweathermap API key isn't working
If you've just recently created an API key, it will take some time before it is activated. Until then, using the non-activated key will not allow you to fetch weather data. This will lead to errors in the software (blank top-section). If that is the case, please wait for at least a few hours before retrying.
