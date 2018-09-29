# Custom icons
You may wish to change the icons displayed on the E-Paper Display. It's a little bit complicated, but nonetheless easy if you follow the instructions below. 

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


## Automating the converison
Since it takes a lot of time and effort to create a single icon, I'm working on a functional converter that will do all the following automatically:
* Convert jpeg or png to a 16-bit bmp
* Reduce the colours to just 3 (red, black and white)
* Rotate the bmp by 90° degrees clockwise
* Invert the colours of the bmps so they are displayed correctly

**info:** Currently, there is a 3-colour to 2-colour bmp converter in the repo which can be used to add support for 2-colour E-Paper displays. The one for _creating_ the icons is still in progress.