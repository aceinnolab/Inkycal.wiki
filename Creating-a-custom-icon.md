# Attention: outdated since v1.5


# Custom icons
You may wish to change the icons displayed on the E-Paper Display as you see fit (maybe by adding a support for different languages?). The first step is actually creating the icon. To successfully use that icon though, it has to be converted so that it's displayed correctly on the E-Paper display.

## Creating the icon
I personally use [Gravit Designer](https://www.designer.io/) to create a icon. First, create a new _canvas_ with the same dimensions as the one you wish to replace. Then, rotate the canvas by 90 Degrees (as the Calendar is also turned by 90 degrees). Then, you can add the number or text in any font and size you like. Smaller fonts are fine but they'll be difficult to read. Keep in mind to use only black, white and red.

Export the icon and save it as a jpeg or png or bmp file. Then, follow the instructions below on converting.

## 1) The easy method
It works by using the converter from the [developers-only folder](https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/blob/master/For-developers-only/2-Colour-converter.py). The converter works by transforming all pixels to either black and white and red pixels, without any levels in between. The usage is pretty easy. After generating your icons with a graphics software, copy the jpeg, png or bmp files to the Raspberry Pi and paste them inside a folder. Next, specify the input folder folder (where your images currently are) and an output folder (where the converted images can be found). Lastly, execute the script and you can find all converted images in your output folder.

## 2) Legacy method
The legacy method was used to create nearly all icons shown on the E-Paper display. If the easy method should not work for any reason, please use this method. Keep in mind that this method is much more time-consuming than the first one. On the other hand, you have much more configuration options.

## Things to consider
Before creating an icon, remember the following:
* The E-Paper can only display three colours, black, white and red. Any other colour will be shown as red (Use gimp to posterise (reduce) the colours to 3
* The icon has to be in a 16-Bit BMP format (use GIMP to **export as**, then rename the file to **.bmp**. From the options, select **16-Bit**)
* The icon's colours have to be inverted (use GIMP to invert colours from the Colours option)
* The icon must be rotated bz 90 Degrees clockwise (use GIMP to rotate the image)
* Your icon should have the same dimensions as the icon you wish to replace