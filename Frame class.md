# Frame class

This class draws a basic frame for visually organizing the other elements in your GUI. 
It can also display text, wrapped to fit, for things like a Help or About screen.
  
_Frame_ is also a good choice for scripts that want to display information in a way that
isn't covered by the other classes - just overwrite the frame's _:draw()_ method with
your own code.

<br><br>
![A frame](images/classes/Frame.png)

## Parameters
### z, x, y, w, h[, shadow, fill, color, round]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.
    x, y            Coordinates of top-left corner
    w, h            Frame size

#### Optional
    shadow          Boolean. Draw a shadow beneath the frame?	Defaults to False.
    fill            Boolean. Fill in the frame?	Defaults to False.
    color           Frame (and fill) color.	Defaults to "elm_frame".
    round           Radius of the frame's corners. Defaults to 0.

## Additional parameters
    text            Text to be written inside the frame. Will automatically be wrapped
                    to fit (self.w - 2 * self.pad).
    txt_indent      Number of spaces to indent the first line of each paragraph
    txt_pad         Number of spaces to indent wrapped lines (to match up with bullet
                    points, etc)
    pad             Padding between the frame's edges and text. Defaults to 0.				
    bg              Color to be drawn underneath the text. Defaults to "wnd_bg",
                    but will use the frame's fill color instead if Fill = True
    font            Text font. Defaults to preset 4.
    col_txt         Text color. Defaults to "txt".

## Methods
### GUI.Val("my_frame")
Returns the frame's text.  
### GUI.Val("my_frame", "this is a new string")
Sets the frame's text and formats it to fit within the frame, as above.