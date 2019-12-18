# Configuration
This is a short documentation of the configuration file.

The configuration file contains as the name suggests, some configuration options, which are not included in the settings file. Additionally, it also contains some custom-made functions for several purposes, see below.

## Configuration parameters

### Colours
There are two main colours used to create the image. The first one is the background colour, which defaults to white. The next one is the text-colour, which sets the colour for the text. You can change these to either black, red or white.
```python
"""Set the image background colour and text colour"""
background_colour = 'white'
text_colour = 'black'
```

### Layout
The layout of each section is also defined here. For more details, please see the [Layout page](https://github.com/aceisace/Inky-Calendar/wiki/Layout) on the wiki.
```
"""Set the display height and width (in pixels)"""
display_height, display_width = 640, 384

"""Create 3 sections of the display, based on percentage"""
top_section_width = middle_section_width = bottom_section_width = display_width

top_section_height = int(display_height*0.11)
middle_section_height = int(display_height*0.65)
bottom_section_height = int(display_height - middle_section_height -
                            top_section_height)

"""Find out the y-axis position of each section"""
top_section_offset = 0
middle_section_offset = top_section_height
bottom_section_offset = display_height - bottom_section_height
```

### Paths 
The Inky-Calendar software needs to know the path of the Inky-Calendar software for several purposes. For this reason, a variable named 'path' is used to store the path of the Inky-Calendar software:

```python
"""Get the relative path of the Inky-Calendar folder"""
path = os.path.dirname(os.path.abspath(__file__)).replace("\\", "/")
if path != "" and path[-1] != "/":
  path += "/"
while not path.endswith('/Inky-Calendar/'):
  path = ''.join(list(path)[:-1])
```

* **Image path**

After each module has generated an image, it is then stored in the image path. The image path is the 'images' folder within the Inky-Calendar folder:

```python
"""Select path for saving temporary image files"""
image_path = path + 'images/'
```

* **Font path**

To write text, fonts are required. These fonts are stored in the 'font' folder within the Inky-Calendar directory. To make it easier dealing with the font folder path, the 'fontpath' stores the path to the fonts. There are 3 main types of fonts that the Inky-Calendar software deals with; a font for 'non-japanese-chinese-korean' languages, a font for 
japanese-chinese-korean languages and lastly a font for weather icons:

```python
"""Fonts handling"""
fontpath = path+'fonts/'
NotoSansCJK = fontpath+'NotoSansCJK/NotoSansCJKsc-'
NotoSans = fontpath+'NotoSans/NotoSans-SemiCondensed'
weatherfont = fontpath+'WeatherFont/weathericons-regular-webfont.ttf'

"""Automatically select correct fonts to support set language"""
if language in ['ja','zh','zh_tw','ko']:
  default = ImageFont.truetype(NotoSansCJK+'Light.otf', 18)
  semi = ImageFont.truetype(NotoSansCJK+'DemiLight.otf', 18)
  bold = ImageFont.truetype(NotoSansCJK+'Regular.otf', 18)
  month_font = ImageFont.truetype(NotoSansCJK+'DemiLight.otf', 40)
else:
  default = ImageFont.truetype(NotoSans+'Light.ttf', 18)
  semi = ImageFont.truetype(NotoSans+'.ttf', 18)
  bold = ImageFont.truetype(NotoSans+'Medium.ttf', 18)
  month_font = ImageFont.truetype(NotoSans+'Light.ttf', 40)

w_font = ImageFont.truetype(weatherfont, 10)
```


### Image
As the image parameters are now set, we can finally create the image. We are creating an RGB (red-green-blue) image (without transparency) with a width of the display-width and height of the display-height. For the colour of the image, we are choosing the background-colour from above, which in this case is white.

```python
"""Create image with given parameters"""
image = Image.new('RGB', (display_width, display_height), background_colour)
```

# Custom functions
There are several custom made options for several purposes. Let's cover them all:

## Writing text
The following function allows adding text on the image. It has a few parameters which are required, but also contain some optional parameters for addtional actions:

```python
def write_text(space_width, space_height, text, tuple, font=default, alignment='middle', autofit = False, fill_width = 1.0, fill_height = 0.8, text_colour = text_colour, rotation = None):
```

Looks long and complicated, right? But using it is pretty easy:

`write_text(100, 50, 'Hello World!', (10 ,50))`

Let's break things down. We are:
* Creating a text box with a width of 100 and height of 50 pixels
* Adding the text 'Hello World!' in the box
* Pasting the image at the position (10,20) (you probably remember grid co-ordinates, which look like this: (x,y)).

The text box will then be pasted 10 pixels right and 20 pixels down if you look at the top left corner of the image:
<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/text%20box.png" width = 384>

