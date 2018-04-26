# Fonts and colors
## Fonts
In the interest of making _Lokasenna_GUI_ as straightforward as possible, and since Reaper's API
does the opposite, fonts are handled by way of presets. 

    1   -- Title
    2   -- Header
    3   -- Label
    4   -- Value
```lua
GUI.font(2)
```
Most classes will have one or two font parameters:
```lua
GUI.elms.my_label.font = 3
```
Presets can be overridden or added to at any point:
```lua
                font     size  flags
GUI.fonts[4] = {"Calibri", 12, "bi"}
GUI.fonts[5] = {"Arial",   10}
GUI.fonts["meme"] = {"Impact", 20, "b"}
```
_GUI.font_ will also directly accept a table in the same format.

## Colors
Colors are dealt with in a similar fashion.

    wnd_bg      -- Window BG
	tab_bg      -- Tabs BG
    elm_bg      -- Element BG
	elm_frame   -- Element Frame
	elm_fill    -- Element Fill
    elm_outline -- Element Outline
	txt         -- Text
```lua
GUI.color("elm_fill")
GUI.elms.my_label.color = "cyan"
```
As with fonts, the color presets can be added to or amended:
```lua
                     R   G    B    A
GUI.colors["red"] = {16, 103, 192, 255}
GUI.colors["my_ugly_button"] = {96, 128, 192, 255}
```
And _GUI.color_ can likewise be given a color table directly.

The 16 standard web colors are also available, by name: ```GUI.color("magenta")```

**Important:** Prior to calling _GUI.Init_, the color presets are stored as 0-255 values. _Init_ 
converts them to 0-1, since that's what REAPER's _gfx_ functions use. Be aware of this if you need 
to work with any color values _directly_ after the script has started. In all honesty, though,
you probably won't need to.

### Setting the color yourself
Some scripts may need to tinker with the _gfx_ color values directly, for instance to create the
Label class' _:fade_. This is perfectly fine, but make sure you set ```gfx.a = 1``` when you're
finished. _GUI.Main_ checks it a couple of times, but forgetting to reset _a_ can mess up the
appearance of the entire GUI.