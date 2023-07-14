# First Lua Remap Profile

Knowing the [structure of the lua remap profiles](https://github.com/Oscar-Wohlfarhrt/DSRemapper/wiki/How-to-create-Lua-Profiles), we can start programming the simplest one and the first.

To do this, we will use the built-in functions of the input state structure. This doesn't give you much freedom, and may not be enough to convert from a regular gamepad to an Xbox 360 gamepad, but it will be the easiest way.

## Input state structure built-in functions

All the built-in functions will be listed below, but we will only use some of them:

### SetAxis function
```lua
[state].SetAxis([axis array])
```
Where:
- [state]: Is the name of the input state structure of the emulated controller.
- [axis array]: Is an array with the physical device axis.

### SetButtons function
```lua
[state].SetButtons([buttons array])
```
Where:
- [state]: Is the name of the input state structure of the emulated controller.
- [buttons array]: Is an array with the physical device buttons.

### SetPovs function
```lua
[state].SetPovs([povs array])
```
Where:
- [state]: Is the name of the input state structure of the emulated controller.
- [povs array]: Is an array with the physical device PoVs (PoVs stands for Point of Views, in other words, a [D-pad](https://en.wikipedia.org/wiki/D-pad)).

### SetSliders function
```lua
[state].SetSliders([sliders array])
```
Where:
- [state]: Is the name of the input state structure of the emulated controller.
- [sliders array]: Is an array with the physical device sliders (similar to axis, more details later).

### SetTouchs function
*I don't know why I put this. A feature for the future, I guess*
```lua
[state].SetTouchs([touchs array])
```
Where:
- [state]: Is the name of the input state structure of the emulated controller.
- [touchs array]: Is an array with the physical device touchpads (this are the touchpads found on a DualShock4 gamepad, more details in [Advanced behavior]() section).

## Creating a emulated controller

This is the most difficult part of this guide, so we won't go into too much detail, as this depends on the installed output plugins. 
For the moment is enough with knowing how to create one.

To create the controller we will use the `Emulated` global variable.
The sentence is:
```lua
[controller name] = Emulated.CreateController([controller path])
```

Full statement will be something like this:
```lua
ctrl1 = Emulated.CreateController("VJoy")
ctrl1.Connect()
state1 = ctrl1.state
```

# Creating the first Lua Remap Profile

For this, we will use three of the above functions (`SetAxis`, `SetButtons` and `SetPovs`).