# Graphics functions

### GUI.roundrect(x, y, w, h, r[, antialias, fill])
Draws a rounded rectangle. This function is an improved version of ```gfx.roundrect```, adapted 
from an EEL example by _mwe_.

#### Required

    x,y,w,h     Coordinates and dimensions of the roundrect
    r           Radius of the corners

#### Optional
    antialias   Boolean. Whether to antialias the corners. Defaults to true.
    fill        Boolean. Whether to fill in the roundrect.
    
### GUI.triangle(fill, x1, y1, x2, y2, x3, y3, ...)
Draws a triangle (or any polygon), with optional fill.

#### Required

    fill        Boolean. Whether to fill in the triangle.
    x1,y1       Each point of the triangle.
    x2,y2
    x3,y3
    
#### Optional
    
    x4,y4       Additional points, for larger polygons. The last point will always be connected
    ...         back to the first point.

### GUI.GetBuffer(num)
Assigns one or more image buffers, so elements have their own space to draw without inteference.

#### Required
    num         Number of buffers required
    
Returns either a buffer number, or a table of buffer numbers: ```{1020,1021,1022}```.

### GUI.FreeBuffer(num)
Lets the GUI know that a given buffer, or buffers, are no longer in use.

#### Required
    num         A buffer number, or a table of buffer numbers as above.