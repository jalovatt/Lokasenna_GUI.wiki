# Element methods

All elements have the following methods available for scripts to work with. When overriding a 
method, be aware of the whether or not the class is doing anything with it - if it is, you'll 
have to include a call to the base class' method:
```lua
function GUI.elms.my_slider:onmouseup()
    
    -- Add your own code here...
    
    GUI.Slider.onmouseup(self)
    
    -- ...or here
    
end
```
## Basic methods
### init
Called when a) GUI.Init opens the script window or b) once the window is open, immediately after an
element is created. Elements that use blitting should open a buffer and draw whatever they need here.
### draw
Called when _GUI_ asks the element's z layer to redraw itself.
### onupdate
Called on every update loop. Return ```true``` if the element doesn't need to check for user input
(i.e. an overlay that doesn't do anything on its own and shouldn't "intercept" the mouse or 
keyboard).
### ondelete
Runs when an element is deleted, either automatically by _GUI_ if its _z_ has been set to _-1_, or 
if a script calls ```my_element:delete()```.
### onresize
Runs for each element if the script window has been resized on a given update loop, allowing for
elements that automatically redraw themselves to scale up and down with the window.


## Input methods
### onmouseover
Called on every update loop, if the mouse is over this element.
### onmousedown
Called when the left mouse button is first pressed down on this element.
### onmouseup
Called when the left mouse button is released, if it was originally clicked on this element and
is still over it.
### ondoubleclick
Called when a left double-click is detected on this element. (Time is hard-coded at 100ms)
### ondrag
Called on each update loop if the left mouse button was pressed down on this element and the mouse
is moved. Will continue being called on each loop even if the mouse moves elsewhere.
### onmouser_down
### onmouser_up
### onr_doubleclick
### onr_drag
Right mouse button methods.
### onmousem_down
### onmousem_up
### onm_doubleclick
### onm_drag
Middle mouse button equivalents of the above.
### onwheel(inc)
Called when the mousewheel is scrolled over this element. Passes a positive integer if the wheel
was scrolled up, and a negative integer if the wheel was scrolled down.
### ontype
Called if this element currently has focus (was clicked, or given ```.focus = true```) and keyboard
input is detected.
### lostfocus
Called when the element loses focus (mouse was clicked elsewhere, or given ```.focus = false```,
or by Textbox if Return is pressed).

## Script methods
### redraw
Redraws the element's z layer on the next round of drawing. Generally needs to be called if a script
makes any changes to an element's visual properties, or if an element's value is changed directly
rather than via ```GUI.Val```.
### delete
Deletes the element.
### val(newval)
Gets or sets the element's value. Normally accessed via ```GUI.Val```, but can be called directly
if you want, I suppose.
### Msg("property1", "property2", ...)
For development/debugging purposes. Returns a string with the specified properties. If 
called with no arguments, returns **all** of the Element's properties.