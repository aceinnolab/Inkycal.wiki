# Settings file
The settings file contains all personal details. After each install/update, these details have to be re-inserted. Simce there are quite a few settings, let's go over each one:

| Preference | Explanation |
| ------ | ----------- |
| `ical_urls` | A list containing url/s of your iCalendar/s. **Default Value:** `"https://calendar.google.com/calendar/ical/en.usa%23holiday%40group.v.calendar.google.com/public/basic.ics"`. Example of single URL list: `['URL1']`. Example of multiple URL list: `[URL1, 'URL2']`|
| `rss_feeds` | A list containing url/s of your iCalendar/s. **Default Value:** `"http://feeds.bbci.co.uk/news/world/rss.xml#"`. Example of single URL list: `['URL1']`. Example of multiple URL list: `[URL1, 'URL2']`|
| `update_interval` | How frequently (in minutes) should the E-Paper display be updated with fresh content? **Default Value:** `'60'` (once every hour). Choose from either `'10'`, `'15'`, `'20'` or `'30'` for more frequent updates.|
| `api_key` | **Default Value:** |
| `location` | **Default Value:** |
| `week_starts_on` | When does the week start in your country? **Default Value:** `'Monday'`. Choose `'Sunday'` to change the weekstart to Sunday. |
| `calibration_hours` | **Default Value:** |
| `model` | **Default Value:** |
| `language` | Which language should be used for the software? This option chooses the correct font to display words and letters from other languages correctly.**Default Value:** `"en"` (english). Choose from `''` to change accordingly|
| `units` | Which units should be used? **Default Value:** `"metric"`. Use `imperial` to use imperial units |
| `hours` | Which format is used for the time in your local area? 24 hours or 12 hours? **Default Value:** `"24"`. Change to `'12'` to set 12-hour format. |
| `top_section` | Which module should be used to render the image for the top section? **Default Value:** `'inkycal_weather'`. Use `''` to leave the top-section empty.|
| `middle_section` | Which module should be used to render the image for the middle section? **Default Value:** `'inkycal_calendar'` (monthly calendar). Choose `'inkycal_agenda'` to show upcoming events in chronological order or use `''` to leave the middle-section empty.|
| `bottom_section` | Which module should be used to render the image for the bottom section? **Default Value:** `'inkycal_rss'`. Use `''` to leave the top-section empty.|