# Agenda module (inkycal_agenda)
Location: `home/pi/Inky-Calendar/modules/inkycal_agenda.py`

The agenda module creates an agenda-like image showing events from the next days. In comparison of the calendar module, it supports displaying event names and timings over a larger range. It is therefore more suitable if you have several events on a single day.

## Adjusting preferences
Below are the customisations which can be done on the Agenda module.

| Option | Explanation |
| ------ | ----------- |
| `fontsize` | Choose the desired fontsize for text. **Default Value:**  `14`. Set to any intgeter (e.g. `18`) to increase or decrease the font size. |
| `show_events` | displays the events on the E-Paper display. **Default Value:**  `True`. Set to `False` to hide events |
| `print_events` | prints all filtered events from your iCalendar/s. **Default Value:**  `False`. Set to `True` to print all filtered events |
| `all_day_str`  | Choose a word in your language to be used in place of 'All day'. **Default Value:**  `'All day'`. Set to any other string to change the word for 'All day' |


## Adding birthdays to your Google Calendar
If you want to import birthdays from your contacts to your google Calendar, please follow these instructions: [Adding Birthdays to an iCalendar](https://github.com/aceisace/Inky-Calendar/wiki/Adding-Birthdays-to-an-iCalendar)