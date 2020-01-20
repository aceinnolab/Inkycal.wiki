# Settings file
The settings file contains all personal details. After each install/update, these details have to be re-inserted. Simce there are quite a few settings, let's go over each one:

| Preference | Explanation |
| ------ | ----------- |
| `ical_urls` | A list containing url/s of your iCalendar/s. Example of single URL list: `['URL1']`. Example of multiple URL list: `[URL1, 'URL2']`|
| `rss_feeds` | A list containing url/s of your iCalendar/s. Example of single URL list: `['URL1']`. Example of multiple URL list: `[URL1, 'URL2']`|
| `update_interval` | How frequently (in minutes) should the E-Paper display be updated with fresh content? **Default Value:** `'60'` (once every hour). Choose from either `'10'`, `'15'`, `'20'` or `'30'` for more frequent updates.|
| `api_key` | Enter your secret openweathermap api-key here. Please head to the weather-module section of the wiki to find out more. Example = `"sm394so4928"` |
| `location` | For which place do you want to fetch live weather data? Please head to the weather-module section of the wiki to find out more. Example: `'London, GB'` |
| `week_starts_on` | When does the week start in your country? **Default Value:** `'Monday'`. Choose `'Sunday'` to change the weekstart to Sunday. |
| `calibration_hours` | At which hours should the display be calibrated? If your're unsure, please don't change this. You can read in homepage of the wiki what calibration does. **Default Value:** `[0,12,18]` (at midnight, 12am and at 6pm).|
| `model` | Which E-Paper model are you using? This will select the correct driver file for your E-Paper. See below for options. |
| `language` | Which language should be used for the software? This option chooses the correct font to display words and letters from other languages correctly.**Default Value:** `"en"` (english). See below for supported languages. |
| `units` | Which units should be used? **Default Value:** `"metric"`. Use `imperial` to use imperial units |
| `hours` | Which format is used for the time in your local area? 24 hours or 12 hours? **Default Value:** `"24"`. Change to `'12'` to set 12-hour format. |
| `top_section` | Which module should be used to render the image for the top section? **Default Value:** `'inkycal_weather'`. Use `''` to leave the top-section empty.|
| `middle_section` | Which module should be used to render the image for the middle section? **Default Value:** `'inkycal_calendar'` (monthly calendar). Choose `'inkycal_agenda'` to show upcoming events in chronological order or use `''` to leave the middle-section empty.|
| `bottom_section` | Which module should be used to render the image for the bottom section? **Default Value:** `'inkycal_rss'`. Use `''` to leave the top-section empty.|


### models
To select the correct driver file, the 'model' parameter is used. It refers to the E-Paper model you are using.
Use the list below to select the correct one:
```python
epd_7_in_5_v2_colour # 7.5" high-res black-white-red/yellow
epd_7_in_5_v2        # 7.5" high-res black-white
epd_7_in_5_colour    # 7.5" black-white-red/yellow
epd_7_in_5           # 7.5" black-white
epd_5_in_83_colour   # 5.83" black-white-red/yellow
epd_5_in_83          # 5.83" black-white
epd_4_in_2_colour    # 4.2" black-white-red/yellow
epd_4_in_2           # 4.2" black-white
```

### languages
Use one of the following options to set the language:
```python
"en" # English
"de" # German
"ru" # Russian
"it" # Italian
"es" # Spanish
"fr" # French
"el" # Greek
"sv" # Swedish
"nl" # Dutch
"pl" # Polish
"ua" # Ukrainian
"nb" # Norwegian
"vi" # Vietnamese
"zh_tw" # Chinese-Taiwanese
"zh" # Chinese
"ja" # Japanese
"ko" # Korean


```