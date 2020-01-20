# Writing your own module

## Rules
There are some rules to keep in mind when writing your own module:
* All modules must be saved in `Inky-Calendar/modules`
* A module must be named in a python-readable way (`hello_world.py` and **not** `hello-world.py`)
* A module should be written in a way that can be imported by another module
* The module must generate the image upon import
* A module must only use **one** section (top_section, middle_section or lower_section)
* A module may use functions from the configuration file
* A module must only run when specified in the settings file
* A module must name the generated image (.png) with the same name as the name of the custom module

## Miminum template
Below is a minimal template which can be used as a template. It's a module named 'custom_module' and is located in Inky-Calendar/modules. It's function is to print 'Hello World' at the top-left corner of the bottom section.

It follows all the rules from above:

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

"""
Third-party (custom) module for Inky-Calendar software.
What it does: something
Copyright by yourself
"""
from __future__ import print_function # Required
from configuration import * # Required

# Any static variables go here. For example, the language.


def generate_image(): # Name a function. 
  if bottom_section == "custom_module":  # For which section is this module? In this case it's for the bottom section.
    # Do note that your module will only run when 
    try:                                 # Use a try/except statement to prevent crashing on problems
      clear_image('bottom_section')      # Clear/Erase the previous image. This is required

      # Your code goes here. In this case, 'Hello World! will be printed at the top left corner.'
      write_text(100, 20, 'Hello World!', (0, bottom_section_offset))

      # If you have generated lists or other info which may change, don't forget to delete it
      # For example, if you generated a list named 'list1', use del list1

      custom_image = crop_image(image, 'bottom_section') # Crop the image to the size of the bottom section
      custom_image.save(image_path+'custom_module.png')  # Save the .png image with the same name as the module
      print('Done') # This will help you track the status of the execution. 

    except Exception as e: # If something goes wrong, what should be done?
      """If something went wrong, print a Error message on the Terminal"""
      print('Failed!')
      print('Error in Custom module!')
      print('Reason: ',e)
      pass

def main():        # Anything in the main() function will be executed when this module is imported by another one.
  generate_image() # In this case, the function 'generate_image()' wil be executed, which will generate the image

main() # Required

```



## Useful built-in functions
The following functions are included in the configuration file by default and can be used by any module. These serve to make certain things a lot easier:

* `get_tz()`

This function grabs the timezone set by raspi-config (system timezone). This is useful if you're tinkering with any date/time related applications e.g. iCalendar or a normal monthly calendar.

Example:
Current time: `arrow.now()`
Current time with timezone: `arrow.now(tz = get_tz())`

* `write_text(parameters)`

As the name suggests, this function allows writing text on the Image. While this function does look complicated, it's normal usage is not at all complicated. Let's take a look at the full function:

`def write_text(space_width, space_height, text, tuple, font=default, alignment='middle', autofit = False, fill_width = 1.0, fill_height = 0.8, colour = text_colour, rotation = None)`

To make it simpler to understand, let's omit the optional stuff:

`def write_text(space_width, space_height, text, tuple)`

What this function really does is creating an empty (white) text-box of given width and height. Then, it adds the text you want to add inside that box. If anything does not fit, it'll be made to fit in the text box by chopping letters off from the end of that word/sentence. At the moment, the function doesn't know where to add your text. Therefore, the last parameter that is required is the position on the display. The position is a tuple representing the coordinates (x,y), where (0,0) is the top left corner of the E-Paper.

Here's an example:
You want to add 'Hello World' at the top left corner of the E-Paper:
`write_text(100, 20, 'Hello World!', (0,0))`
This will create a text-box with a width of 100 and height of 20, add the text and place it at the top-left corner of the display.

* `internet_available()`

This function is checks if the internet is available at the moment. It returns `True` if internet is available and `False` if the internet could not be reached. This is pretty useful when you're making a module that uses something from the internet as it can be used to prevent code executions if the internet is not available.

* `clear_image(section)`

As the Inky-Calendar software does not use a blank image every time, it is required to 'erase' the current image. Image having just one page of paper. If you want to re-use the paper, you'd have to erase what you wrote on it before. This function does the same. Please head to the section *writing your own module* for more information.
Usage:
section refers to either `'top section'` or `'middle_section'` or `'bottom section'`, whichever one you're using.
`clear_image('middle_section')`
will erase the current contents of the middle section.

* `crop_image(input_image, section)`

As the software starts off with an image having the same size as the display, a function was required to 'cut' the image into pieces (or in this case, sections). After you've finished adding content on the section you've been working with, this function will crop the image to the dimensions of the section. Please head to the section *writing your own module* for more information.

Usage:
section refers to either `'top section'` or `'middle_section'` or `'bottom section'`, whichever one you're using.
`crop_image(image, 'top_section')`

Will crop the image to the size of the top-section. 