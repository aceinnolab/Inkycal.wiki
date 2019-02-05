# Custom Icon
To replace an existing icon, follow the steps below. Please note that since v1.5 the default image extension is JPEG. With a few exceptions, you'll only be able to find JPEG files. The exceptions are icons (in BMP format) which __require__ a transparency mask so they don't cover up the image below them. For example, the squares which mark the current day, days on which you have events and the current weekday are all in BMP format. 

## Preparation
The first thing you'll need is a graphics software which is capable of doing some graphical functions. For this software, Gravit-Designer [available from here](https://www.designer.io/#download) was used for the entire process. Go get started, download and install Gravit-Designer. Next, download the source file of this project [(from here)](https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/raw/master/developers/E-Paper-v1.5.gvdesign) and open it with Gravit-Designer. Now you can start working on your icons.

You can replace an existing icon when you have the following information from the existing icon:
* Icon size (can be found by accessing properties of the image or Gravit-file)
* Image extension (take a look at the image name. It has to be JPEG or BMP)
* Image name (can be found in the icon_positions_locations.py file or Gravit-file)

Once done, proceed to 'Replacing JPEG image' when you want to replace a JPEG file or 'Replacing BMP image' if you want to replace a BMP file.

## Replacing JPEG image
First, double-click on the icon you wish to replace in the Gravit-Designer file. Modify it as you see fit. Keep in mind that the image should have the same dimensions and name as the image you want to replace. Also, avoid using any colours apart from pure black, pure white and pure red. 

Export the icon as JPEG, copy it to the Raspberry and replace it with the existing icon. The programm will now use the new icon.

## Replacing BMP image
Replacing a BMP file requires some more advanced functions, which are not available in Gravit-Designer. For that reason, you have to rely on a image-manipulation software to complete this task. I'm using GIMP [available from here](https://www.gimp.org/downloads/) to do the additional tasks. Once you have downloaded and installed GIMP, you can start on replacing the BMP file.

Follow the step from 'Replacing JPEG image' until exporting. Export the file as JPEG and open it with GIMP.

On GIMP, do the following:
Colours->invert
file->Export as ->filename.bmp

Select additional options when saving and choose '16-bit R5 G6 B5'. Then save the image. 

After that, copy the .BMP file to the Raspberry and replace it with the existing icon. The programm will now use the new icon.

# Changing the Icon position
You can also choose different positions to display images. A lot of the icon-positions are stored in the 'icon_position_location.py' file, but for some icons, the position is declared in the main (E-Paper.py) file. The icon position contains an x- and a y-coordinate. The co-ordinates can be found in the Gravit-file when you place the icon on the position you want it to be. For example, in the image below, the icon position is 165, 225, whilst the icon size is 54x63 pixels. The image position is added in the E-Paper software as a tuple, like this: (165, 225). By changing the 2 values, you can assign the image any position on the display.

<img src="https://github.com/aceisace/E-Paper-Calendar-with-iCal-sync-and-live-weather/blob/master/Gallery/gravit-positions.jpg" width="900">
