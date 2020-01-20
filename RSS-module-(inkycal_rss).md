# RSS module (inkycal_rss)
Location: `home/pi/Inky-Calendar/modules/inkycal_rss.py`

The RSS module is responsible for parsing feeds from given RSS-feed URLs. The feeds are then wrapped (to fit in the lines) if they are too long and are finally displayed in the bottom section.

## Adjusting preferences
Below are the customisations which can be done on the RSS module.

| Option | Explanation |
| ------ | ----------- |
| `fontsize` | Choose the desired fontsize for text. **Default Value:**  `14`. Set to any intgeter (e.g. `18`) to increase or decrease the font size. |