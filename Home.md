# Frequently asked questions

### At a glance
---
* [Documentation](https://inkycal.readthedocs.io/en/main/)
* [Web-UI](https://aceisace.eu.pythonanywhere.com/inkycal-config-v2-0-0)
* [Create SSH File](https://aceisace.eu.pythonanywhere.com/create_ssh)
* [Create Wifi-config file](https://aceisace.eu.pythonanywhere.com/setup_wifi)
* [Manual installation](https://github.com/aceisace/Inkycal/wiki/Manual-installation)


### Supported E-Paper Displays
---
The following E-Paper displays from waveshare/GoodDisplay are supported:
* 4.2" E-Paper (all variants)
* 5.83" E-Paper (all variants)
* 7.5" E-Paper (all variants)
* 9.7" E-Paper (all variants)

### Help! I installed Inkycal but my E-Paper is not showing anything
---
Sorry to hear that. You can get more detailed answers on Discord, but try the following first:
* Double check you have selected the correct e-paper model from the web-ui. If you are in doubt, double check the resolution of the E-Paper display
* Issue with wiring, e.g. Ribbon cables. Please double check if everything is connected properly. If in doubt, use Discord to ask for help.

### Troubleshooting iCalendars
---
Below is a clip on how to get the iCalendar link in iCal format on Google Calendar:
<img src="https://raw.githubusercontent.com/aceisace/Inkycal/development/Gallery/wiki/ical_get_url.webp" width="800">

Use the link from [Secret address in iCal format]. If you are having troubles, please check if your iCalendar link is valid here:
[iCalendar Validator](https://icalendar.org/validator.html)

### Debugging help
---
Inkycal logs events and errors on both the console and a log file.

Inkycal can be run manually with:
```
python3 /home/pi/inky_run.py
```
which will show logs and errors directly.

The log file can be found here:
```
Inkycal/logs/inkycal.log
```


### I found a bug or issue, what do I do?
---
If you are on Github, you can report the issue via the [ISSUES](https://github.com/aceisace/Inkycal/issues) button. Create a new Issue stating what went wrong and what you expected.

### I get errors with numpy: numpy is not installed
This is a known issue, but it's not related to Inkycal, but the Raspberry Pi OS itself. If you encounter this issue, please run:
```bash
pip3 uninstall numpy
```


