# Getting the iCalendar URL from Google Calendar:

Below is a clip on how to get the iCalendar link in iCal format on Google Calendar:
<img src="https://raw.githubusercontent.com/aceisace/Inkycal/assets/Wiki/ical_get_url.webp" width="800">

Use the link from [Secret address in iCal format]. If you are having troubles, please check if your iCalendar link is valid here:
[iCalendar Validator](https://icalendar.org/validator.html)

# Adding Birthdays to an iCalendar
## Google Calendar and birthdays
Google Calendar automatically fetches birthdays from your contacts if they are stored in the contact details. Unfortunately, the stored birthdays are not stored in the iCalendar format, but rather an html page and therefore cannot be synced with an iCalendar. A way to fix this is by executing a script that converts birthday dates to an iCalendar. 

With the original instructions being written in russian, it would be difficult to follow for non-russian users. Hence, one of the friendly users of this software was kind enough to translate the entire article. I would like to thank Dimka (https://github.com/Crickus) for the translation. That being said, below are the instructions for the procedure.

## Converting birtday data from Google to an iCalendar
All thanks goes to author of original post [original post](https://zen.yandex.ru/media/id/592d2480d7d0a6f37914f386/kak-dobavit-napominaniia-o-dniah-rojdeniia-v-google-kalendar-5aa64db2868b9d602c291866) [**ALL-IN-ONE PERSON**](https://zen.yandex.ru/id/592d2480d7d0a6f37914f386)

**How to add birthday notifications into Google Calendar (and make link to it in iCal format to use it in E-Paper-Calendar project)**

Original birthday calendar in Google calendar are not exactly calendar, but some kind of Google Contacts plug-in that shows us birthday field information from contacts. We need to make script in Google Dev profile that copy all birthday dates information into normal new-made calendar with auto synchronisation for new events.

1) Open [_this link_](https://script.google.com/d/1C5KepbK1yLgFelrcd7S_AdVJguS6rrrP3QZr4bLDaz6FBEvf-x-lbN67/edit?usp=sharing) and copy the contents of the entire script. Next, select File->New Project. In the new project, remove any code that you see, then paste the copied code from the previous script.

![scale_600](https://user-images.githubusercontent.com/22008248/53434200-ba34a700-39fe-11e9-8c64-f37832a49d8c.jpg)

2) In eighth line, change "Birthdays" to "Contacts"

3) Save your script (by selcting File->save) under "Google Birthday Reminder" or give it another name if you like.

4) Select Recources->Advanced Google services, search for 'Calendar API' from the list and anable it. Once anabled, you'll see a message 'These services must also be enabled in the Google Cloud Platform API Dashboard.' at the bottom of the list. Click the link [Google Cloud Platform API Dashboard](https://console.cloud.google.com/project/688102157241/apiui/api) and search for 'Google Calendar API' in the search box. Enable the Google Calendar API.

![scale_600](https://user-images.githubusercontent.com/22008248/53434952-557a4c00-3a00-11e9-984b-0f59e9c31b11.jpg)

5) Close API manager page and confirm changes.

6) On the script, select Run->run Function->addBdayNotifications and wait until the script has executed and finished. The script will ask you to give access to your Google Calendar, which is normal. Allow access and continue.

![scale_600](https://user-images.githubusercontent.com/22008248/53435605-dab23080-3a01-11e9-9481-f43290cfa180.jpg)

7) Open Google Calendar and select settings menu->settings. In the section on the left, you'll find 'Settings for my calendars'. In that list, there should be a newly created Calendar named 'Birthday Notifications'. Untoggle visiblity so the Calendar becomes visible.

![scale_600](https://user-images.githubusercontent.com/22008248/53435862-78a5fb00-3a02-11e9-818a-12db99d82786.jpg)
![scale_600](https://user-images.githubusercontent.com/22008248/53435898-8d828e80-3a02-11e9-8fae-86e9d8e52e76.jpg)

Script will automagically refresh contact's birthday data.