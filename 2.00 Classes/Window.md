# Window class

Allows scripts to open subwindow for preferences, dialog messages, etc.

<br><br>
![A window](images/classes/Window.png)

## Parameters
### z, x, y, w, h, caption, z_set[, center]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.	
    x, y, w, h      Coordinates of top-left corner, width, and height.
    caption	        Label
    z_set           A table of z layers to display. Must include the window's own layer.
    
                    i.e. {4, 5, 6}
    
#### Optional
    center          Boolean. If true, will center the window element in the script window,
                    ignoring the window's given x,y coordinates. Defaults to true.

## Additional parameters
    title_height    Height, in pixels, of the window's title bar. Defaults to 20.
    

## Methods
### :open()
Opens the window. Any arguments given are passed directly to _:onopen_
### :onopen(?)
Hook for a function to perform when the window is opened. This is where you might have the
window's elements populated with information from the main script, for instance.
### :close()
Closes the window. Any arguments given are passed directly to _:onclose_
### :onclose(?)
Hook for a function to perform when the window is closed. This is where you might apply or
revert values from the window to the main script, depending on what argument is given.
### :adjustelm(elm)
Accepts a GUI element. The element is repositioned with its given x,y coordinates relative to
the window element, i.e. a button created at ```48,48``` will be adjusted to 
```Window.x + 48, Window.y + Window.title_height + 48```. The original coordinates are stored as
elm.ox, elm.oy.
