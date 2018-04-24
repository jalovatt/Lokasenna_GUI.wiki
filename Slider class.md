# Slider class

Provides a slider with one or more handles for the user to select values.

- Adjustable via mouse-drag or mousewheel
- Ctrl+click for finer control
- Doubleclick to reset it to its default value(s)

<br><br>
![A slider](images/classes/Slider.png)

## Parameters
### z, x, y, w, caption, min, max, steps, handles[, dir]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.
    x, y            Coordinates of top-left corner
    w               Width of the slider track. Height is fixed.
    caption         Label shown above the slider track.
    min, max        Minimum and maximum values
    steps           The number of steps the slider can be set to. The value is non-inclusive,
                    i.e. a slider from 0 - 30 would have 30 steps.
    handles         Table of default values (in steps, as per above) of each slider handle:

                        {5, 10, 15, 20, 25} would create a slider with five handles.
                        
                    If only one handle is needed, it can be given as a number rather than a table.

                    Examples:
                    
                        A pan slider from -100 to 100, defaulting to 0:
                            min		= -100
                            max		= 100
                            steps	= 200
                            handles	= 100

                        Five sliders from 0 to 30, defaulting to 5, 10, 15, 20, 25:
                            min		= 0
                            max		= 30
                            steps	= 30
                            handles = {5, 10, 15, 20, 25}

#### Optional
    dir             "h"	    Horizontal slider (default)
                    "v"	    Vertical slider

## Additional parameters
    bg              Color to be drawn underneath the label. Defaults to "wnd_bg"
    font_a          Label font
    font_b          Value font
    col_txt         Text color
    col_hnd         Handle color
    col_fill        Fill bar color
    show_handles    Boolean. If false, will hide the slider handles.
                    i.e. displaying a VU meter
    show_values     Boolean. If false, will hide the handles' value labels.
    cap_x, cap_y    Offset values for the slider's caption

    output          Allows the value labels to be modified; accepts several different types:
                    
                    table       Replaces each value label with output[step], with the steps
                                being numbered as above
                                
                                Useful for a slider with named settings:
                                {"Clean", "Dirty", Aggressive", "XXXTREME"}
                                
                    functions   Replaces each value with the returned value from
                                output(step), numbered as above
                                
                                Useful for appending text to the slider values:
                                output(step) = function return step.."db" end
                                
                    Output will always count steps starting from 0, so you'll have to account for minimum
                    values in the final string yourself. 
    

## Methods
### GUI.Val("my_slider")
Returns a table of values for each handle, sorted from smallest to largest
### GUI.Val("my_slider", {8, 12, 16})
Accepts a table of values for each handle, as above
