# Getting Started

## Installation
Just download all of these files, or clone the repository, etc. Not much to it.

## Usage
A basic GUI script consists of opening the library and element classes:
```lua
loadfile("/whatever_path_you_want/Core.lua")()
loadfile("/whatever_path_you_want/Classes/Class - Textbox.lua")()  
loadfile("/whatever_path_you_want/Classes/Class - Slider.lua")()      
loadfile("/whatever_path_you_want/Classes/Class - Button.lua")()
```
Setting up the window:
```lua
GUI.name = "My script's window"
GUI.x, GUI.y = 128, 128
GUI.w, GUI.h = 384, 96
```
Adding a few elements to it:
```lua
GUI.New("my_txtbox", "Textbox", 1, 96,  28, 96, 20, "Track name:")
GUI.New("my_slider", "Slider",  1, 256, 32, 48,     "Track number:", 1,   10,  10,    1)
GUI.New("my_button", "Button",  1, 160,  64, 64, 24, "Set name", set_track_name)
```
Making the elements do something. _set_track_name_ would, in this case, be a function declared 
earlier in the script:
```lua
local function set_track_name()

    local name = GUI.Val("my_txtbox")
    local num =  GUI.Val("my_slider")

    -- Do something with that information. Presumably renaming a track.

end
``` 
Opening the script window:
```lua
GUI.Init()
```
And starting the main loop:
```lua
GUI.Main()
```
That's it - not even two dozen lines of code and you've got a window, it has things in it, 
and you can get the values from those things for your script to work with.