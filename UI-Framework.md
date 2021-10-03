As discussed in my [LUA vs XML writeup](https://github.com/meldavy/ipf-documentation/wiki/Drawing-UI-XML-vs-LUA), creating UI elements through LUA is much easier to experiment with and debug, thus the rest of this page is explained using controls created through LUA.

- [Frame](#frame)
  * [Common](#common)
  * [Casting](#casting)
  * [UserValue](#uservalue)
  * [String formatting](#string-formatting)
  * [EventScript](#eventscript)
- [Controls](#controls)
  * [AddonTimer](#addontimer)
  * [RichText](#richtext)
  * [CheckBox](#checkbox)
  * [RadioButton](#radiobutton)
  * [Icon](#icon)
  * [Slot](#slot)
  * [SlotSet](#slotset)
  * [ListBox](#listbox)
  * [DropList](#droplist)
  * [Indicator](#indicator)
  * [TooltipFrame](#tooltipframe)
  * [Button](#button)
  * [Picture](#picture)
  * [Other](#other)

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

## UserValue
Controls by default only holds basic metadata of how the control should be displayed on the screen. However, there are times when we want to give additional contextual data to each control. For instance, let's say I want to create a daily content checklist, where I can keep track of my daily dungeon progress. Let's say I have a checkbox for each dungeon type, such as challenge mode, Auto-matching raid, etc. And my goal is to associate each checkbox with a content ID.

The way to do this is using UserValue. 
```lua
ctrl:SetUserValue("contentID", id)
...
local id = ctrl:GetUserValue("contentID");
```
You can store any number of key-value pairs using this method.

## String formatting
Most controls expose a way to set a text label, using `ctrl:SetText(strarg)`. However, in most cases, the string formatting processor allows you to set color and size.
```lua
"{@st42b}{s16}{#f0dcaa}HelloWorld"
```
* Exact structure of `{@font}` is unknown.
* `{s16}` is font size. `{s8}` for instance is size 8.
* `{#ffffff}` is font color. Can also be 4 byte hex to include alpha value.

## EventScript
When you want your control to respond to certain UI events (such as drag and drop, click, slide, etc), you need to set the EventScript.


```
sharePartyCheck:SetEventScript(ui.LBUTTONUP, "SCR_QUEST_SHARE_PARTY_MEMBER");
```

The first argument to `SetEventScript()` is the event type, which can be of the following:
```javascript
ui.DROP,
ui.ENTERKEY,
ui.LBUTTONDBLCLICK,
ui.LBUTTONDOWN,
ui.LBUTTONPRESSED,
ui.LBUTTONUP,
ui.LOST_FOCUS,
ui.MOUSEMOVE,
ui.MOUSEOFF,
ui.MOUSEON,
ui.MOUSEWHEEL,
ui.POP,
ui.RBUTTONDBLCLICK,
ui.RBUTTONDOWN,
ui.RBUTTONUP,
ui.SCROLL
```
and the second argument is the function to call.

Note that some not all controls support all of the above Event types, and I recommend you refer to first-party code examples to see what is supported and what is not supported per control.

The function that is called has the following function signature:
```lua
function MY_FUNC(frame, ctrl, strarg, numarg)
end
```
The function cannot have more than these 4 parameters.
* `frame` is the parent frame
* `ctrl` is the control that the event happened on

By default `strarg` and `numarg` are empty. They can be set using the following methods:
```
ctrl:SetEventScriptArgNumber(ui.LBUTTONUP, questIES.ClassID); -- sets the 4th parameter (numarg)
ctrl:SetEventScriptArgString(ui.LBUTTONUP, "Item");           -- sets the 3rd parameter (strarg)
```
Each event type (LBUTTONUP, LBUTTONDOWN, SLIDE, etc) has its own `EventScript` and `EventScriptArgs`.

# Controls
## AddonTimer
### Example Usage
```lua
...
    local addontimer = frame:CreateOrGetControl("timer", "addontimer", 10, 10);
    timer:Stop();
    timer:SetUpdateScript("AUTOAWAKENING_ON_AUTO_ATTEMPT_TIMER_TICK");
    timer:Start(1);
end

function MY_FUNCTION(frame)
    print("HI");
end 
```

### Documentation
Function | Description
-- | --
`Stop()` | Stops the timer.
`Start(numarg)` | Starts the timer. `numarg` is values in seconds, and can be as low as `0.01`. When `Start()` is called, the `UpdateScript` is immediately invoked, and then is invoked on every next interval determined by `numarg` until the timer is stopped or the frame is closed.
`SetUpdateScript(strarg)` | Sets the function that is invoked on timer tick. arg must be string name of the function. Function must have single `frame` parameter.

### Notes
`SetUpdateScript(strarg)` must be called before `Start()`. Usually, you want to set the update script when you create the Timer control.

The timer stops ticket if the frame it belongs in does not exist. Thus, its parent frame must alive for the Timer to continue ticking. However, even if parent frame is closed, `timer:Start()` will invoke the UpdateScript **once**, but will not tick afterwards.

## RichText
### Example Usage
```lua
...
    local casterInfo = countselectgroup:CreateOrGetControl("richtext", "casterInfo", 40, 40, ui.LEFT, ui.TOP, 0, 7, 0, 0);
    casterInfo:SetText("");
    casterInfo:SetFormat("%s %s");
    casterInfo:AddParamInfo("caster", "");
    casterInfo:AddParamInfo("count", "");
    casterInfo:SetTextByKey("caster", casterName)
    casterInfo:SetTextByKey("count", count)
end
```

### Documentation
Function | Description
-- | --
`SetText(strarg)` | Sets the text of the RichText control
`SetFormat(strarg)` | Sets a string formatter for the RichText control.
`AddParamInfo(strarg, vararg)` | Gives a named key for each format placeholder (`%s`, `%d`, etc). `vararg` is I think default value
`SetTextByKey(strarg, vararg)` | Sets the value of a formatter placeholder with a key.

### Notes
All RichText must be initialized with `SetText()` or else behavior can be weird. If you don't know what text it will hold, always initialize with `ctrl:SetText("")` as an empty string placeholder.

## CheckBox
### Example Usage
```lua
local sharePartyCheck = ctrlset:CreateOrGetControl('checkbox', ...);
AUTO_CAST(sharePartyCheck);
sharePartyCheck:SetCheck(0);
sharePartyCheck:SetCheck(1);
sharePartyCheck:ToggleCheck();
local isChecked = sharePartyCheck:IsChecked();  
```

### Documentation
Function | Description
-- | --
`SetCheck(numarg)` | Sets the boolean `checked` value, either `0` or `1`
`ToggleCheck()` | Toggles the Check value
`IsChecked()` | returns `1` or `0` based on current check value

### Notes
Usually, a `CheckBox` is used together with a `ui.LBUTTONDOWN` event script, where the event script will check the current value through `ctrl:IsChecked()` and toggle the checkbox.

## RadioButton
```
    [CRadioButton]:  table {
        [__name]: string = ui::CRadioButton
        [tolua_ubox]:  table {
        } // [tolua_ubox]
        [SetCheck]: function()
        [SetGroupID]: function()
        [InitGroupID]: function()
        [IsChecked]: function()
        [Select]: function()
        [EnableGroup]: function()
        [AddToGroup]: function()
        [GetGroupID]: function()
        [GetSelectedButton]: function()
    } // [CRadioButton]
```

### Notes
RadioButton is used by group. Meaning that if one radiobutton of a group gets checked, all others become unchecked.

It is convention to index the radio buttons by `"<controlname>_<index>"`, ie: `"myradiobutton_0"`, `"myradiobutton_1"`, where all radio buttons of a group share the same name but different index. If that naming convention is followed, you can call the following function to get the index subtext:
```lua
GET_RADIOBTN_NUMBER(ctrl); 
```

## Icon
## Slot

Slots are kindof special type of control because rather than directly manipulating the slot using `CSlot` functions, it is usually manipulated through the [Slot lib](https://github.com/meldavy/tos-ipf/blob/afc58b4b6f1f57cd17c76e5a9555caf9bc2a7447/extract/ui.ipf/uiscp/lib_slot.lua) or through `imcSlot` class. 

Usually, slots are set with items:
```lua
imcSlot:SetItemInfo(slot, iteminfo, count); -- https://github.com/meldavy/ipf-documentation/wiki/Item,-Icon,-and-Slot
```

It can also be set with an item classID:
```lua
SET_SLOT_ITEM_CLS(slot, itemClassID)
```

A caption can be added through `ctrl:SetText()` but often times the `SET_SLOT_COUNT_TEXT` function from the slot library is used:
```
SET_SLOT_COUNT_TEXT(slot, count)
```

But usually, the goal is to set an image on the slot. (Setting the slot to reflect an item, or a skill icon) At the low level, `imcSlot:SetImage()` is used.
```
SET_SLOT_IMG(slot, image)

-- snippet of slot lib
function SET_SLOT_IMG(slot, img)
    imcSlot:SetImage(slot, img);
end
```

```
-- setting image of an item
itemIES = GetIES(invenItemInfo:GetObject());
SET_SLOT_IMG(slot, GET_ITEM_ICON_IMAGE(itemIES));
```

```
-- setting image of a buff
local imageName = GET_BUFF_ICON_NAME(class);
SET_SLOT_IMG(slot, imageName);
```

## SlotSet
## ListBox
## DropList
## Indicator
## TooltipFrame
## Button
## Picture
## Other
For usage of other controls not listed above, the best thing you can do is search for usage examples in the [ipf dump](https://github.com/meldavy/tos-ipf/tree/main/extract).