# Element creation

### GUI.New(name, type, params...)
Creates a new GUI element, overwriting any existing element of the same name. Can be used in two
different ways:

#### Function Arguments
The element's required and/or optional parameters are passed as function arguments:

            name        type     z  x   y   caption  shadow font
    GUI.New("my_label", "Label", 2, 16, 16, "Hello!", true, 1)
    
These parameters, and any parameters listed as Additional, can be accessed afterward via 
```GUI.elms.my_label.parameter```.

#### Keyed table
The element's required, optional, and any additional parameters are given as a table:

    GUI.New({
        name = "my_label",
        type = "Label"
        z = 2,
        x = 16,
        y = 16,
        caption = "Hello!",
        shadow = true,
        font = 1
    })
    
### GUI.CreateElms(elms)
Allows for the creation of multiple elements from a set of keyed tables at once. First, a table
containing the element tables described above is created:

    local elements = {}
    elements.my_label = {
        type = "Label"
        z = 2,
        ...
    }
    elements.my_button = {
        type = "Button",
        z = 2,
        ...
    }
    
And then the function is called with ```elms``` as an argument:

    GUI.CreateElms(elements)
    
```CreateElms``` doesn't do anything special; it simply iterates through all of the keyed tables
and passes them individually to ```GUI.New```.