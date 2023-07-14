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

### Standard sentences
To create the controller we will use the `Emulated` global variable.
The sentence is:
```lua
[controller name] = Emulated.CreateController([controller path])
```
Where:
- [controller name]: Is the id name you want to give to access the controller
- [controller path]: Is the id of the emulated controller (I call it path, since its structure may resemble that of a computer file system)

The next step is to connect the controller with the following sentence:
```lua
[controller name].Connect()
```

This step is for practicality. Finally, we create a shortcut to the state of the controller, to write less and make it easier.
```lua
[state name] = [controller name].state
```
Entonces en ves de escribir `[controller name].state`, simplemente escribimos `[state name]`

### Full statement sample

Full statement will be something like this:
```lua
ctrl1 = Emulated.CreateController("ViGEm/Xbox")
ctrl1.Connect()
state1 = ctrl1.state
```
For this case we will use the Xbox controller provided by the ViGEm output plugin (it is required to be installed for this statement to run correctly).

# Creating the first Lua Remap Profile

For this, we will use three of the above functions (`SetAxis`, `SetButtons` and `SetPovs`) and make the following code inside a .lua file on the Profile folder.

```lua

```