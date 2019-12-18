## Layout
This document shows how the Inky-Calendar software creates the page layout and calculates the section sizes.

## Page size
First of all, we need the display-height and display-width. Since for all supported E-Paper displays, the height and width are the same, this is defined in the configuration file:
```
"""Set the display height and width (in pixels)"""
display_height, display_width = 640, 384
```

## Sections
The Inky-Calendar software uses 3 sections:
1) Top-section
2) Middle-section 
3) Bottom section

Each section has a fixed height and width, which is calculated automatically by the configuration file.

### Top section
This section is positioned at the top and looks like a banner. By default, this is used to show the weather. It's height is 11% of the display height:

`top_section_height = int(display_height*0.11)`

The calculation is converted to an integer as positions are always given in full numbers.


### Middle section
The middle section starts just below the top section and is also the largest section of the display. By default it It's height is 65% of the display height:

`middle_section_height = int(display_height*0.65)`

The calculation is converted to an integer as positions are always given in full numbers.


### Bottom section
The bottom section is positioned below the middle section and goes all the way down to the edge of the display. It's larger than the top section but smaller than the middle one. It's height is whatever is left from the display (the non-occupied) space.

`bottom_section_height = int(display_height - middle_section_height - top_section_height)`

### Offsets (what is the y-axis position for each section)
As the height of each section has been set, the y-axis (height) position of each section can be calculated. This helps setting a reference point for each section.

```
"""Find out the y-axis position of each section"""
top_section_offset = 0
middle_section_offset = top_section_height
bottom_section_offset = display_height - bottom_section_height
```

### Section width
As the height and y-axis position has been set, all that is left is the section width. The section width is the same as the width of the display, hence all sections have the same width:

```
"""Create 3 sections of the display, based on percentage"""
top_section_width = middle_section_width = bottom_section_width = display_width
```

Once everything is set, this is how our layout of sections looks like:

<img src="https://github.com/aceisace/Inky-Calendar/blob/master/Gallery/wiki/layout.png" width=384>