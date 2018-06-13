# Script hooks
_GUI_ provides several hooks for user functions, to be run at appropriate times as part of the
update loop. All of them are set the same way: ```GUI.func = my_func```

### GUI.func
Called on every update loop, after updating elements and checking for user input but prior to
redrawing the elements and window. For functions that would be CPU-heavy if run on every loop, 
it can be set to run every _X_ seconds by adding ```GUI.freq = X```.

### GUI.onresize
Called whenever the window has been resized. Can be used to reposition elements (i.e. "glueing" them to
the right side) or to simply force the window to stay at a certain size:
```lua
local function force_size()
    gfx.quit()
    gfx.init(GUI.name, GUI.w, GUI.h, GUI.dock, GUI.x, GUI.y)
    -- So .onresize isn't called again on the next loop
    GUI.cur_w, GUI.cur_h = GUI.w, GUI.h
end
GUI.onresize = force_size
```

### GUI.onmousemove
Called whenever the user moves the mouse. I had a cool reason for doing this once, but I'll be 
damned if I can remember what it was now.
