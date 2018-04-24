# Knob class

I really hope we all know what a Knob is.  

- Adjustable via mouse-drag or mousewheel
- Ctrl+click for finer control
- Doubleclick to reset it to its default value

<br><br>
![A knob](images/classes/Knob.png)

## Parameters
### z, x, y, w, caption, min, max, steps, default[, vals]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.	
    x, y, w	        Coordinates of top-left corner, width. Height is fixed.
    caption	        Label
    min, max        Minimum and maximum values
    steps           How many steps between min and max (inclusive, i.e. 0 -> 11 = 12 steps)
                                                                       -3 -> 12 = 16 (0 is a step)
    default         What step the knob should start on (as above, a default of 12 would start at value 11)

#### Optional
    vals            Boolean. Display value labels?
                    For knobs with a lot of steps, i.e. Pan from -100 to +100, set this
                    to false and manually update the Knob's caption instead                  

## Additional parameters
    bg              Color to be drawn underneath the label. Defaults to "wnd_bg"
    font_a          Caption font
    font_b          Value font
    col_txt         Text color
    col_head        Knob head color
    col_body        Knob body color    
    output          Allows the value labels to be modified; accepts several different types:
                    
                    table       Replaces each value label with output[step], with the steps
                                being numbered as above
                                
                                Useful for a knob with named settings:
                                {"Clean", "Dirty", Aggressive", "XXXTREME"}
                                
                    functions   Replaces each value with the returned value from
                                output(step), numbered as above
                                
                                Useful for appending text to the knob values:
                                output(step) = function return step.."db" end
                                
                    Output will always count steps starting from 0, so you'll have to account for minimum
                    values in the final string yourself.  
    

## Methods
### GUI.Val("my_knob")
Returns the current value of the knob. i.e. for a Pan knob, -100 to +100, _Val_ will return 
an integer from -100 to +100.
### GUI.Val("my_knob", -28)
Sets the value of the knob, as above.	
