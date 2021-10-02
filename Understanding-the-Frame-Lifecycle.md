_As with my other pages, I like to write about my findings in an educational way. This page is also an educational writeup about things I was running into and how I tested and found out about how things worked. For those more interested in a pure documentation writeup, I'll follow up this article with a documentation once I better understand the UI framework._

## Intro
After completing the Banderilla Addon, which was a learning exercise for me to get familiar with some of the more simple concepts of the TOS UI framework, my next big ambitious project was the AutoAwakening Addon. Here, I wanted to make some big modifications to an existing UI frame (the `itemdungeon` frame, which is the equip awakening window) and add some custom elements and controls.

![](https://user-images.githubusercontent.com/12102540/134794753-58fecc87-dddc-4ec6-a9e7-1f306429e8e2.png)

I'd say I was pretty successful at achieving what I wanted to achieve. But along the way, I was banging my head against the wall on one small issue. I wanted to use a `timer` control to perform the awakening every 1 second. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<uiframe name="autoawakening" x="0" y="0" width="0" height="0">
    <controls>
        <timer name="addontimer" rect="0 0 10 10"/>
    </controls>
</uiframe>
```

```lua
... somewhere inside my code
function MyFunc()
    local frame = ui.GetFrame('autoawakening');
    local timer = frame:GetChild('addontimer');
    AUTO_CAST(timer)
    timer:Start(1);
end
```

Everything looked incredibly fine. My Function was getting a timer control named `addontimer` from the `autoawakening` frame, which was exactly how it was defined in my xml.

However, the timer would only execute the `UpdateScript` once, and would never tick, even if I never stopped the timer.

While debugging, I removed the timer from the `autoawakening` xml, and instead programatically added a timer to the `itemdungeon` frame (the awakening window) instead like so:

```lua
function SomeInitFunc()
    local frame = ui.GetFrame('itemdungeon');
    local addontimer = frame:CreateOrGetControl("timer", "addontimer", 10, 10);
end
```

And surprisingly, my timer code started working as expected. To ship my addon, I decided to use this solution, and after completing the addon development, I decided to jump back into this issue to really understand what was going on.

My assumption was that this was probably something that either had to do with:
* Frame visibility
* Frame lifecycle

Looking at the xml file of the Banderilla addon to see some of the more obvious differences:
```xml
<uiframe name="banderilla" x="470" y="30" width="233" height="60" hud="true">
    <option visible="true" hideable="false" closebutton="false" alwaysVisible="false"/>
    ...
</uiframe>
```
1. The banderilla addon had `visible="true"` option enabled
2. The banderilla addon had `hud="true"` attribute on the frame
3. The banderilla addon's timer only ran when the frame's visibility == 1.

So those were some of my leads.

Secondly were "opening" and "closing" of frames:
```
ui.OpenFrame(uiName);
ui.CloseFrame(uiName);
ui.ToggleFrame(uiName);
```

What is the difference between Open, Close, and setting a frame's visibility, and setting a frame's ShowWindow?

```
frame:SetVisible(1);
frame:SetVisible(0);
frame:ShowWindow(1);
frame:ShowWindow(0);
```

And lastly what does `opencheck` do?
```
<oencheck scp="NECRONOMICON_HUD_CHECK_OPEN" strarg="necronomicon" numarg="1"/>
```

From XML side, I knew from looking around first party code that there was a way to set events for open and close:
```
	<script OpenScp="ACCOUNTWAREHOUSE_OPEN" CloseScp="ACCOUNTWAREHOUSE_CLOSE"/>
```

So using a combination of a timer control, open script, close script, and oencheck, I decided to find out.

## Testing Methodology
Based on my experience with the timer control when developing the auto awakening addon, I knew that the timer "stops" automatically when a frame the timer lives in is in some state.
1. I will create an addon with an empty XML
2. I will try creating a `/starttimer` command that will begin the timer and print to the dev console every second.
3. Check to see if timer ticks (I think it shouldn't)
4. Try calling `ui:GetFrame()` and see if it is nil (My hypothesis says it should be nil)
5. Try calling `OpenFrame()` and start timer
6. If timer keeps ti
6. If timer keeps ticking, call `CloseFrame()`

2. I will call 