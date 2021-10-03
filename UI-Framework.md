As discussed in my [LUA vs XML writeup](https://github.com/meldavy/ipf-documentation/wiki/Drawing-UI-XML-vs-LUA), creating UI elements through LUA is much easier to experiment with and debug, thus the rest of this page is explained using controls created through LUA.

# Frame
Refer to https://github.com/meldavy/ipf-documentation/wiki/Drawing-UI-XML-vs-LUA for Frame documentation

## Common

Operation | Description
-- | --
`frame:GetChild('controlName')` | returns a control that is a direct child of the parent control
`frame:GetChildRecursively('controlName')` | returns a control that is a recursive child of the parent control
`ui.GetFrame('frameName')` | returns a frame that matches a given name. Most Addon events provide `frame` as the first argument. But when implementing hook methods, asyncronous functions, or other control scripts, you usually don't have a reference to the parent frame. Thus in those case, you can use `ui.GetFrame()` to get a reference to your addon's frame.

## Casting

When accessing or setting properties of a control (such as a control's text or width) after retrieving it through `GetChild()` or `GetChildRecursively()`, it needs to be casted to the right type. It has to do with polymorphism; `GetChild()` and `GetChildRecursively()` returns `CObject` type (check [global dump](https://raw.githubusercontent.com/meldavy/ipf-documentation/main/global_dump.txt)) but to access functions specific to each control, ie the `IsChecked()` function of `CCheckBox` type, we need to cast `CObject` to the right type. The easiest way to cast is to call `AUTO_CAST()`:

```lua
local frame = ui.GetFrame('myFrame');
local ctrl = frame:GetChildRecursively('myControl');
AUTO_CAST(ctrl); -- this does an in-place cast, no need to create a new variable
```

Usually, it is good practice to `AUTO_CAST` every control after a `Get` call.

# Controls
## AddonTimer
## RichText
## CheckBox
## RadioButton
## Icon
## Slot
## SlotSet
## ListBox
## DropList
## Indicator
## TooltipFrame
## Button
## Picture
## Other
For usage of other controls not listed above, the best thing you can do is search for usage examples in the [ipf dump](https://github.com/meldavy/tos-ipf/tree/main/extract).