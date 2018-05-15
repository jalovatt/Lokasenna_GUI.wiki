# Textbox class

Provides a single-line textbox.

- Forces a monospace font, because it makes things _way_ easier.
- Supports most common commands - copy, paste, selections,
navigation, etc.
<br><br>
![A textbox](images/classes/Textbox.png)

## Parameters
### z, x, y, w, h[, caption, pad]

#### Required
    z               Element depth, used for hiding and disabling layers. 1 is the highest.
    x, y            Coordinates of top-left corner
    w, h            Width and height of the textbox

#### Optional
    caption         Label shown to the left of the textbox
    pad             Padding between the label and the textbox

## Additional parameters
    bg              Color to be drawn underneath the label. Defaults to "wnd_bg"
    shadow          Boolean. Draw a shadow beneath the label?
    color           Text color
    font_a          Label font
    font_b          Text font
    cap_pos         Position of the text box's label.
                    "left", "right", "top", "bottom"

    focus           Boolean. Whether the textbox is "in focus" or not, allowing users to
                    type. This setting is automatically updated, so you shouldn't need to
                    change it yourself in most cases.
    

## Methods
### GUI.Val("my_txt")
Returns the contents of the textbox.
### GUI.Val("my_txt", "Hello, world!")
Sets the contents of the textbox.