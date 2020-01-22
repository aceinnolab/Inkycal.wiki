# Calendar module (inkycal_calendar)
Location: `home/pi/Inky-Calendar/modules/inkycal_calendar.py`

The calendar module generates the image for the middle section. It creates a monthly calendar, marks days with events (from your iCalendar), marks the current day and shows events from today and tomorrow.

## Adjusting preferences
Below are the customisations which can be done on the Calendar module.

| Option | Explanation |
| ------ | ----------- |
| `print_events` | prints all filtered events from your iCalendar/s. **Default Value:**  `False`. Set to `True` to print all filtered events |
| `show_events` | displays the events on the E-Paper display. **Default Value:**  `True`. Set to `False` to hide events |
| `today_in_your_language`  | Choose a word in your language to be used in place of 'today'. **Default Value:**  `'today'`. Set to any other string to change the word for 'today' |
| `tomorrow_in_your_language`  | Choose a word in your language to be used in place of 'tomorrow'. **Default Value:**  `'tomorrow'`. Set to any other string to change the word for 'tomorrow' |
| `at_in_your_language` | Choose a word in your language to be used in place of 'at'. **Default Value:**  `'at'`. Set to any other string to change the word for 'at' |
| `event_icon` | Choose a style to highlight days with events.  **Default Value:**  `'square'`. Set to `'dot'` to use a dot to highlight days with events. The dot will be displayed just below the day of month. |
| `fontsize` | Change the fonsize used by the Calendar module. **Default value:** `16`. Increase or decrease to change the fontsize|


## Adding birthdays to your Google Calendar
If you want to import birthdays from your contacts to your google Calendar, please follow these instructions: [Adding Birthdays to an iCalendar](https://github.com/aceisace/Inky-Calendar/wiki/Adding-Birthdays-to-an-iCalendar)