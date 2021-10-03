Usually, it is good practice to draw and modify UI frames and controls through XML. However, drawing UI purely with LUA is also totally viable, and I even may recommend it.

The problem really is dev tools. We currently have no good way to test xml changes without having to recompile an ipf, restart game, reload the addon, and repeat. On the other hand, `Developer Console` addon allows us to reload LUA files, meaning that we can easily try making changes to the UI elements and test the changes in a very short amount of time. While developing an addon with its own frame [FarmTracker](https://github.com/meldavy/tos-addons/tree/main/farmtracker), I ran into a really tough debugging experience just to get width and height correct. And at the end when I just needed to add an extra button and increase the height of the frame a bit, I gave up and just decided to make the change through [code](https://github.com/meldavy/tos-addons/blob/main/farmtracker/src/farmtracker.lua#L75-L76).

While I have my own set of limited knowledge, I at least want to document some of the more common things that can be done through code, giving us a viable option to ditch XML.

## Frame
```xml
<uiframe name="sequentialpickitem" x="0" y="0" width="380" height="135" create="open">
	<frame layout_gravity="right bottom" margin="0 0 400 250"/>
	<draw drawtitlebar="false" drawframe="false"/>
	<option hideable="false" closebutton="false"/>
	<input hittest="false"/>
	<script OpenScp="SEQUENTIALPICKITEM_OPEN" CloseScp="SEQUENTIALPICKITEM_CLOSE"/>
	<animation frameOpenAnim="sequentialpickitem_open" frameCloseAnim="sequentialpickitem_close"/>
	<userconfig POPUP_DURATION="1.5" PUSHUP_ANIM_NAME="sequentialpickitem_pushup"/>
	<layer layerlevel="120"/>
	<controls>
	</controls>
</uiframe>
```

```lua
local frame = ui.GetFrame('sequentialpickitem');
frame:MoveFrame(0, 0);
frame:Resize(380, 135);
-- create="open" and hud="true" XML attribute equivalent in LUA is unknown, probably doesn't exist. This needs to be set through XML.
frame:SetGravity(ui.RIGHT, ui.BOTTOM);
frame:SetMargin(0, 0, 400, 240);
frame:ShowTitleBar(0);
frame:ShowFrame(0); -- not sure
frame:EnableHide(0);
frame:EnableCloseButton(0);
frame:EnableHitTest(0);
frame:SetOpenScript(SEQUENTIALPICKITEM_OPEN);
frame:SetCloseScript(SEQUENTIALPICKITEM_CLOSE);
-- frame:SetAnimation();  cannot find usage, either the following might work
-- fadein:SetAnimation("openAnim", "sequentialpickitem_open"); OR fadein:SetAnimation("frameOpenAnim", "sequentialpickitem_open");
frame:SetUserConfig("POPUP_DURATION", 1.5);
frame:SetUserConfig("PUSHUP_ANIM_NAME", "sequentialpickitem_pushup");
frame:SetLayerLevel(120);
```

```
    [CFrame]:  table {
        [__name]: string = ui::CFrame
        [SetOpenScript]: function()
        [tolua_ubox]:  table {
        } // [tolua_ubox]
        [GetDuration]: function()
        [ScreenPosToFramePosVector]: function()
        [SetImage]: function()
        [OpenFrame]: function()
        [IsKeyboardSelectable]: function()
        [SetKeyboardSelectable]: function()
        [SetYesButtonSound]: function()
        [EnableHide]: function()
        [EnableHideProcess]: function()
        [SetBlend]: function()
        [EnableResize]: function()
        [GetLayerLevel]: function()
        [SetUserConfig]: function()
        [StartResize]: function()
        [EnableInstanceMode]: function()
        [GetFadeOutManager]: function()
        [EnableMove]: function()
        [CheckOpenCondScp]: function()
        [FramePosToScreenPos]: function()
        [AddChild]: function()
        [GetFadeInManager]: function()
        [SetTitleName]: function()
        [ScreenPosToFramePos]: function()
        [SetLayerLevel]: function()
        [MoveFrame]: function()
        [MoveIntoClientRegion]: function()
        [ForceUpdateForTime]: function()
        [IsEnableResize]: function()
        [ShowTitleBar]: function()
        [CheckSize]: function()
        [SetCloseScript]: function()
        [EnableCloseButton]: function()
        [SetDuration]: function()
        [EnableHittestFrame]: function()
        [SetTitleBarSkin]: function()
        [ShowFrame]: function()
        [SetOpenDuration]: function()
        [SetFloatPosFrame]: function()
        [GetUserConfig]: function()
        [SetMaxHeight]: function()
    } // [CFrame]
```

### Adding controls to frame
```xml
<uiframe ...>
    ...
    <controls>
        <groupbox name="pickitem" rect="0 0 380 135" layout_gravity="left top" container="true" draw="true" scrollbar="false"  skin="normal_item_tootip_skin"/>  
        <picture name="pickitemslot" layout_gravity="left top" parent="pickitem" rect="0 0 380 135"  margin="15 10 0 0" image="jour_new_item1"/>
    </controls>
</uiframe>
```

```lua
local frame = ui.GetFrame('myframe');
-- you can also use frame:CreateControl() with same arguments, but CreateOrGetControl ensures control is created only once with the given unique name
local addontimer = frame:CreateOrGetControl("timer", "addontimer", 10, 10); -- args: type, name, width, height
local tipText = frame:CreateOrGetControl("richtext", "n_tip", 0, 0, 0, 0);  -- args: type, name, ?
local btnReset = frame:CreateOrGetControl("button", "reset", 60, 30, ui.RIGHT, ui.BOTTOM, 0, 0, 15, 8);  -- args: type, name, width, height, horiz align, verti align, margins
```

As good standard and convention, I recommend you always use the fully overloaded `CreateOrGetControl()` variant as it helps you properly constrain the size of the UI elements as necessary.