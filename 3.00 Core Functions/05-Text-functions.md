# Text functions

### GUI.init_txt_width()
Creates a table with the widths of every character in every font specified in _GUI.fonts_.

### GUI.get_txt_width(str, font)
Uses the table above to measure a given string at a given font size. For scripts that need to work
with a lot of text, this can be more than ten times faster than _gfx.measurestr_.

#### Required
    str         A string
    font        A GUI font preset
    
Returns a width in pixels.

### GUI.fit_txt_width(str, font, w)
Measures a string to see how much of it will fit in the given width.

#### Required
    str         A string
    font        A GUI font preset
    w           Width in pixels
    
Returns two strings - the text that will fit, and the excess.

### GUI.word_wrap(str, font, w[, indent, pad])
Measures a string and adds line breaks where appropriate to fit within a specified width.

#### Required

	str         String. Can include line breaks/paragraphs; they should be preserved.
	font        A GUI font preset
	w           Pixel width
    
#### Optional

	indent      Number of spaces to indent the first line of each paragraph. Defaults to 0.
    
                *The algorithm skips tab characters and leading spaces, so
                use this parameter instead*
	
	i.e.        Blah blah blah blah		-> indent = 2 ->	  Blah blah blah blah
                blah blah blah blah		            					blah blah blah blah

	
    pad         Indent wrapped lines by the first __ characters of the paragraph. Defaults to 0.
    
                (For use with bullet points, etc)
			
	i.e.        - Blah blah blah blah	-> pad = 2 ->	- Blah blah blah blah
blah blah blah blah		        		  	 	  blah blah blah blah

Returns a string.

(This function expands on the "greedy" algorithm found here:
https://en.wikipedia.org/wiki/Line_wrap_and_word_wrap#Algorithm)

### GUI.shadow(str, col1[, col2])
Draws a string with a shadow effect.

#### Required

    str         A string
    col1        Text color
    
#### Optional
    col2        Shadow color. If not specified, will use "shadow".
    
### GUI.outline(str, col1, col2)
Draws a string with a colored outline.

#### Required
    str         A string
    col1        Text color
    col2        Outline color
    
### GUI.textbg(str, col)
Draws a string over a solid background, slightly larger than the string itself. This is necessary
if drawing on an "empty" buffer where antialiasing will cause the text to look thin and pixellated.
This should be called with gfx.x/y, GUI.font, and GUI.color already set appropriately for the text.

#### Required
    str         A string
    col         Background color
