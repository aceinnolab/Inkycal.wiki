# Display Layout
The Display is split similarly to sections of a chess-board. 
* The upper section (above the 3 red lines) of the E-Paper is used to display the current date, a weather icon, the temperature and humidity. 
* Below that section, the month name and number of month (8 for August) is shown. 
* Below that, the weekdays are shown. The red circle automatically moves to the current day of the week.
* Next comes the Calendar section. It's split in a matrix of 7x6 rectangles and extends to the end of the display. The current day of the month (e.g. 28th) is marked with a black square. Any events in your calendar will be marked with a red circle.

# Bitmaps
The E-Paper Calendar software uses pre-made bitmap-images to display them on the screen. The Imagedraw module of the Pillow library could also be used but there are 2 main reasons no to:
1. Processing speed. Using the Imagedraw module to create text on the display requires more cpu usage than simply 'pasting' bitmaps. The script becomes more lightweight.
2. The waveshare E-Paper driver library for python interprets colours a little different. Black is shown as White, White is shown as Black and any other colour is displayed as red on the E-paper. If you write a single letter with Imagedraw, it will be displayed in Black and Red as nearly all fonts have several levels of gray. It makes it difficult to read the letter. Decreasing the colours is an option but doesn't look as good either.

## Why do the bitmaps in the Calendar folder look weird?
Point 2 is also the reason why the bitmaps are inverted in the Calendar folder. They are displayed correctly on the calendar though. It's just how the software wants to use things. 

The Bitmaps are also rotated. The reason being is that the calendar actually is supposed to be used horizontally instead of vertically. I did try fitting everything horizontally but it looked a lot better vertically. 

Can the current Bitmaps be replaced with custom Bitmaps? 
The answer is yes, but it is difficult. These things need to be done first:
1. The new Bitmap must have the same dimensions as the one you want to replace. 
2. The Bitmaps must only contain 3 colours (Black, white red) and have to be in 16-bit format.
3. The Bitmaps must be rotated and inverted so they are shown correctly on the E-Paper Calendar.
4. The New Bitmap must have the same name as the old one. Replace the old one or delete it first.

## Positions
If you want to create different icons and icon sizes, below is a short info on how to place them on the correct position:
--> coming soon