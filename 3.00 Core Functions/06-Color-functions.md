# Color functions

### GUI.hex2rgb(num)
Converts a hex color to 8-bit RGB.

#### Required
    num         A color in hex format - RRGGBB or 0xRRGGBB

Returns _R, G, B_ as values from 0-255.

### GUI.rgb2hsv(r, g, b[, a])
Converts from _RGB_ (optionally _A_) to _HSV_. Arguments and returns are values from 0-1.

#### Required
    r, g, b     Color values from 0-1.
    
#### Optional
    a           Alpha value from 0-1. Defaults to 1.
    
Returns _H, S, V, A_ as values from 0-1.

### GUI.hsv2rgb(h, s, v[, a])
And back the other way.

#### Required
    h, s, v     Color values from 0-1.

#### Optional
    a           Alpha value from 0-1. Defaults to 1.
    
Returns _R, G, B, A_ as values from 0-1.

### GUI.gradient(col_a, col_b, pos)
Accepts two RGB color tables and calculates the color at a specified position on a gradient between
them.

#### Required
    col_a       Color tables: {R, G, B[, A]}, values from 0-1
    col_b
    pos         Position along the gradient from 0 (col_a) to 1 (col_b)
    
Returns _R, G, B, A_ as values from 0-1.