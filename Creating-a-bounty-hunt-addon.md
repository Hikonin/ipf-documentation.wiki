Long story short, I started addon development because both primary KTOS addon developers stopped playing the game, and they took down their addons with them. Many players share their addons through private communities, but if the original developers decided to take down their addons and make them no longer available, I think we should respect their decision.

One of the most used addons is an addon called `quickpath`, which is a navigation addon for bounty hunt. With the developer now gone, and with the nature of the addon using pre-designated hardcoded routes, any updates to the bounty hunt system could break this `quickpath` addon unless someone decides to maintain it.

But it's not of my interest to "maintain" someone else's addon if they wanted it to be taken down. It's also not of my interest to copy someone else's code, especially if that code was taken down.

For this addon, I start with 3 requirements:
* Addon will display a map, player's position, and where to go, until the user reaches destination map
* I will not use, reference, or even see existing `quickpath` addon source code. I will only be using extracted first-party IMC code as reference.
* Unlike the original addon, I want my addon to not require any manual predesignated routes, and use some kind of shortest path graph traversal mechanism. But this would also require the graph to be built dynamically...


# Research
To begin, I have to find how to do certain things:
1. Display current map in a `picture` control (how to get map image name from map ID)
2. How to display player position on the map
3. How to draw additional icon on the map
4. How to get destination mapID
5. How to find all adjacent maps of current map (or any given map)

### How to get destination mapID
So this one is pretty simple, I just checked `bountyhunt_milestone.lua` source code and it was obvious:
```lua
function BOUNTYHUNT_MILESTONE_ON_INIT(addon, frame)
	addon:RegisterMsg('BOUNTYHUNT_MILESTONE_OPEN', 'BOUNTYHUNT_MILESTONE_OPEN');
	addon:RegisterMsg('BOUNTYHUNT_MILESTONE_CLOSE', 'BOUNTYHUNT_YESSCP_EXITMSGBOX');
end

function BOUNTYHUNT_MILESTONE_OPEN(frame, msg, strarg, numarg)
	if numarg == 0 then return end

	local mapId = tonumber(numarg)
        ...
end
```

### How to get picture of current map
This was also a quick search:
```lua
-- from party.lua
	local mapCls = GetClassByType("Map", locInfo.mapID);
	SCR_SHOW_LOCAL_MAP(mapCls.ClassName, true, pos.x, pos.z);
...
-- from map.lua
function SCR_SHOW_LOCAL_MAP(zoneClassName, useMapFog, showX, showZ)
		mappicturetemp:SetImage(zoneClassName);
```

# Milestone #1: Displaying current map:
function ADDON_GAME_START(frame)
    local curMapID = session.GetMapID()
    local mapCls = GetClassByType("Map", curMapID);
    local map = frame:GetChild("map")
    AUTO_CAST(map)
    map:SetImage(mapCls.ClassName)
end

### Player position on map
For this, I saw a message called `MAP_CHARACTER_UPDATE` in both `minimap.lua` and `map.lua` which seemed to place player pos on the map.

I took what seemed important and with a bit of trial and error:
```lua
-- on init
    local my = frame:CreateOrGetControl("picture", "my", 84, 84, ui.LEFT, ui.TOP, 0, 0, 0, 0);
    AUTO_CAST(my)
    my:SetImage("minimap_leader")


-- on MAP_CHARACTER_UPDATE message
function TEMPLATE_CHARACTER_UPDATE(frame, msg, argStr, argNum)
    local myHandle = session.GetMyHandle()
    local map = frame:GetChild("map");
    local pos = info.GetPositionInMap(session.GetMyHandle(), map:GetWidth(), map:GetHeight());
    local my = frame:GetChild("my");
    AUTO_CAST(my)
    my:SetOffset(pos.x - my:GetImageWidth() / 2, pos.y - my:GetImageHeight() / 2);
    local angle = info.GetAngle(myHandle)
    my:SetAngle(angle);
    map:Invalidate()
end
```

### How to find all adjacent maps of current map 
So for this, I had to use a combination of stuff. First, `function MAP_MAKE_NPC_LIST(frame, mapprop, npclist, statelist, questIESlist, questPropList, mapWidth, mapHeight, offsetX, offsetY)` in map.lua had a lot of clues.

`MAP_MAKE_NPC_LIST` showed me how to get a list of "NPC"s given a mapID, and within those outputs were map warp markers as well.

This method also calls `SET_MAP_MONGEN_NPC_INFO` in `lib_uiscp.lua`, which also contains a lot of clues we need.

```
function SET_MAP_MONGEN_NPC_INFO(picture, mapprop, WorldPos, MonProp, npclist, statelist, questIESlist)
    ...
    local iconOverride = MonProp:GetMinimapIcon();
end
```

Basically this shows that a MonProp object contains icon image name.
Then through trial and error, printing stuff to console, and matching what I was visually seeing in the game, I found out that `iconName == 'minimap_portal' or iconName == 'minimap_erosion'` are map warps.

Thus putting all this together, given a mapID, I can get the mongens of a map, filter out all mongens that are warps to other maps, and then get the name of the NPC (which would be the name of the map it leads to). This was based on `worldmap2_minimap.lua` sourcecode:
```lua
function WORLDMAP2_MINIMAP_NPC_INFO_ADD(frame, monProp, count)
    ...
    local npcName = monProp:GetName()
end
```

Given the name of the npc, we can reverse lookup the Class of the object to get a classID. Full code looks like below:

```lua
function MyAddon.GetAdjacentMaps(self, mapName)
    local adjacentMaps = {}
    local mapprop = geMapTable.GetMapProp(mapName);
    local mongens = mapprop.mongens;
    local cnt = mongens:Count();
    for i = 0 , cnt - 1 do
        local MonProp = mongens:Element(i);
        local iconName = MonProp:GetMinimapIcon()
        if (iconName == 'minimap_portal' or iconName == 'minimap_erosion') then
            local name = MonProp:GetName()
            local mapCls = GetClassByStrProp("Map", "Name", name);
            local clsName = TryGetProp(mapCls, "ClassName", "None");
            adjacentMaps[clsName] = 1
        end
    end
    return adjacentMaps
end
```