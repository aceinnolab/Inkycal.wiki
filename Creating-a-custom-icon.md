# Custom icons
You may wish to change the icons displayed on the E-Paper Display as you see fit (maybe by adding a support for different languages?).There are currently two methods to do so.

# 1) The easy method
It works by using the converter from the [developers-only folder](https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/blob/master/For-developers-only/2-Colour-converter.py). Currently, it will transform jpeg, png and bmp files to be used by the Calendar software by converting all colours to pure black and white pixels, without any greyscales. It's _the_ recommended option if you want to create pure black and white images which should not have a red component. It's usage is simple. Simply specify an input folder (containing images which need converting) and an output folder (where the converted images are saved) and execute.

# 2) Legacy method
Following the procedure below has been confirmed to work and is still recommended for the 3-Colour E-Paper version.

## Things to consider
Before creating an icon, remember the following:
* The E-Paper can only display three colours, black, white and red. Any other colour will be shown as red (Use gimp to posterise (reduce) the colours to 3
* The icon has to be in a 16-Bit BMP format (use GIMP to **export as**, then rename the file to **.bmp**. From the options, select **16-Bit**)
* The icon's colours have to be inverted (use GIMP to invert colours from the Colours option)
* The icon must be rotated bz 90 Degrees clockwise (use GIMP to rotate the image)
* Your icon should have the same dimensions as the icon you wish to replace

## Creating the icon
I personally use [Gravit Designer](https://www.designer.io/) to create a icon. First, create a new _canvas_ with the same dimensions as the one you wish to replace. Then, rotate the canvas by 90 Degrees (as the Calendar is also turned by 90 degrees). Then, you can add the number or text in any font and size you like. Smaller fonts are fine but they'll be difficult to read. Keep in mind to use only black, white and red.

Export the icon and save it as a jpg file. Then, follow the instructions above (open the image with GIMP, posterise, rotate, invert, and export the image as a 16-bit .bmp file)
