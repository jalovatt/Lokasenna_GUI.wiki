# Options class

This class provides two separate, but very similar, element classes:

#### Radio
A list of radio buttons from which the user can select one.

#### Checklist
A list of check boxes from which the user can select all, one, some, or none.
<br><br><br>
Both classes take the same parameters on creation, and offer the same parameters afterward - their
usage only differs when it comes to how their _:val()_ methods behave.

## Parameters
### z, x, y, w, h, caption, opts[, dir, pad]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.
    x, y            Coordinates of top-left corner
    caption         Element title. Feel free to just use a blank string: ""
    opts            Accepts either a table* or a comma-separated string of options.

                    Options can be skipped to create a gap in the list by using "__":
                    
                    opts = "Alice,Bob,Charlie,__,Edward,Francine"
                    ->
                    Alice
                    Bob
                    Charlie
                    
                    Edward
                    Francine


                    * Must be indexed contiguously, starting from 1.

#### Optional
    dir             "h"		Options will extend to the right, with labels above them
                    "v"		Options will extend downward, with labels to their right
    pad             Separation in px between options. Defaults to 4.

## Additional parameters
    bg              Color to be drawn underneath the caption. Defaults to "wnd_bg"
    frame           Boolean. Draw a frame around the options.
    size            Width of the unfilled options in px. Defaults to 20.
                    * Changing this might mess up the spacing *
    col_txt         Text color
    col_fill        Filled option color
    font_a          List title font
    font_b          List option font
    shadow          Boolean. Draw a shadow under the text? Defaults to true.
    swap            Causes the options and their text to swap places. Purely visual.
    

## Methods - Radio
### GUI.Val("my_radio")
Returns the current option, numbered from 1.
### GUI.Val("my_radio", 3)
Sets the current option, numbered from 1.
<br><br>
## Methods - Checklist
### GUI.Val("my_check")
Returns a table of boolean values for each option. Indexed from 1.
### GUI.Val("my_check", {1 = true, 4 = true})
Accepts a table of boolean values for each option. Indexed from 1.
