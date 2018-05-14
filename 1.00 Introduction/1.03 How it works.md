# How It Works

## The main loop
- All of the elements you create are stored in a table, _GUI.elms_. 
- On each update cycle for the script, _GUI.Main_ gets the state of the mouse and keyboard and 
compares them with all of your elements to see if the user has done anything and, if so, what they
did it to.
- Assuming the user did do something, the appropriate element is told "hey, the mouse is being
dragged on you", and the element does its thing.
- If the parent script has asked to run its own function on each update, it gets a turn now.
- _Main_ then checks to see if any of the elements have asked to have their layer redrawn, and 
does so.
- All of the elements are copied to the script window.
- Life continues.

## The library
All of the core functionality for _Lokasenna_GUI_ lives in, er, _Core.lua_. Strictly speaking it's
the **only** file that's necessary for a GUI script, although it would be a pretty boring script
if it just opened a window and couldn't do anything with it.

The various bells and whistles are provided by classes in the - duh - _/Classes_ folder. Labels,
text boxes, sliders, even a Slurpee machine - they're all there. Your script can include all of 
them just for the hell of it, or only the classes you actually use if you want to save a few
precious kilobytes and CPU cycles. You can also go without the stock classes entirely and write
your own instead; a blank template is provided.

## Z-layers

_z_ is used to establish a front-to-back hierarchy for the various elements. This concept will be
familiar to most as "layers", in Photoshop for instance. A _z_ value of 1 would be "front", with
no practical limit (okay, roughly a thousand) on how many layers are allowed.

When _GUI.Main_ checks for user input, it updates the elements on each z-layer from front to back
so that elements in front will always catch the input first.


Likewise, when elements have changed and request a redraw, they use their z-layer. Scripts can also call for
redraws on either specific layers or all the visible ones.

## _GUI.elms_
All of the elements are stored in a table, _GUI.elms_. Basic scripts may be perfectly fine just
using _GUI.Val_ here and there to get things done, but all of the classes have additional properties
and methods that can be accessed directly if necessary.
```lua
GUI.elms.my_slider.caption = "Pan"
GUI.elms.my_button:exec()
```
Any visual changes, such as to fonts or colors, will probably necessitate a redraw for that
element. _Lokasena_GUI_ only redraws them when asked, either by the element itself or manually:
```lua
GUI.redraw_z[ GUI.elms.my_slider.z ] = true
```
Also, it's best to avoid tinkering with an element's value directly. _GUI.Val_ will prompt a
redraw, make sure the element updates various internal values, etc, so it should be used unless
absolutely necessary.