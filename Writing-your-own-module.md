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