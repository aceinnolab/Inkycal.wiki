The programm is written especially for the Waveshare 7.5" (B) E-Paper display and requires the driver board:
https://www.waveshare.com/product/7.5inch-e-paper-hat-b.htm

It is driven via the SPI from the Raspberry Pi Zero W. Since E-Paper displays work differently than LCDs, the refresh time is much longer. The refresh time is proportional to the number of pixels (i.e. the larger the display, the longer the refresh time). The 7.5" 3-coloured (Black-White-Red) E-Paper display from waveshare requires about 30s to fully update itself. The Raspberry Pi Zero W also needs time to prepare and send the data. In total, for a full refresh of the display, about 1min and 40s are required. 

The Display is refreshed every hour, syncronising data from all sources before it refreshes. At given intervalls (usually 3 times a day), the display runs a colour calibration to prevent 'ghosting. This helps retain a nice and bright colour.

