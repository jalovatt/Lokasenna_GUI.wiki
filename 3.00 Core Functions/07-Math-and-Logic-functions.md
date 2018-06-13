# Math and Logic functions

### GUI.round(num[, places])
Rounds a number to the nearest integer.

#### Required
    num         A number
    
#### Optional
    places      How many decimal places to round to. Defaults to 0.
    
Returns a number.

### GUI.nearestmultiple(val, snap)
Rounds a number to the nearest multiple of another.

#### Required
    num         A number
    snap        Number to "snap" to multiples of.
    
Returns a number.

### GUI.clamp(num, min, max)
Used to limit a value to a specified range, hence the function name. The order of arguments 
doesn't actually matter.

#### Required
    num         A number
    min
    max

Returns a number.

### GUI.ordinal(num)
Returns an ordinal - "1st, 2nd, 3rd", etc.

#### Required
    num         A number
    
Returns a string.

### GUI.polar2cart(angle, radius[, ox, oy])
Converts an angle from polar coordinates to Cartesian.

#### Required
    angle       An angle in radians. Omit Pi, i.e.  pi/4 -> 0.25
    radius      A number.
    
#### Optional
    ox          Origin point. Defaults to 0, 0.
    oy

Returns _x, y_ relative to the origin.

### GUI.cart2polar(x, y[, ox, oy])
Converts a point from Cartesian to polar coordinates.

#### Required
    x           A point.
    y
    
#### Optional
    ox          Origin point. Defaults to 0, 0.
    oy

Returns _angle, radius_. As above, the angle is given without reference to Pi, 
i.e. ```pi/4 -> 0.25```.

### GUI.xor(a, b)
Compares two values using a boolean exclusive or.

#### Required
    a,b         Values. 
    
Returns ```true``` if one value is true, but _not_ both.
