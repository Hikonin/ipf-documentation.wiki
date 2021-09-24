### Table of Contents
* [Playing visual and audio effects](#playing-visual-and-audio-effects)
* [Running a polling task, timer based task, or time-based task](#running-asynchronous-time-based-logic)
# Playing visual and audio effects
Often times you might want to create an addon that alerts the user about something using a visual or audio effect.
The two APIs that seem to work for this is:
```
-- play effect
effect.PlayActorEffect(actor, effectName, nodeName, lifeTime, scale, x, y, z)
-- play audio
imcSound.PlaySoundEvent(effectName);
```
While the authoritative list of available effect and sound effects are unknown, the best we have to work with is the [forkparticle.xml](https://github.com/meldavy/tos-ipf/blob/main/extract/effect.ipf/forkparticle/forkparticle.xml) file.

If we take a look at one of the entries:
```
<Particle name="F_spin039_sword_orange_reverse_Sawblade_Shield" file="F_spin039_sword_orange_reverse" time="1" scale="5" sound="skl_eff_vibora_sawblade_shield" fadeSound="FALSE" looptime="0.000000" sounddelay="0.100000" paused="NO" rotate="NO" attach="NO" render="NORMAL" color="255;255;255;255" is2D="FALSE" softParticleFactor="5" useReverse="FALSE" preScale="1.0" preScaleXYZ="" useAttach="TRUE" attachNodeName="None"/>
```
Here we see that we can pass in `F_spin039_sword_orange_reverse_Sawblade_Shield` as effectName for `PlayActorEffect`, or `skl_eff_vibora_sawblade_shield` as effectName for `PlaySoundEvent`.

While playing sound effect is fairly simple due to it only receiving a single parameter, `effect.PlayActorEffect` has a little more details.
### effect.PlayActorEffect
* `actor` CFSMActor type. Known way to get the actor object is through `world.GetActor(handle)` or `world.GetActorByFamilyName(familyName)`. To play on yourself, `session.GetMyHandle()` can be used to get pc handle, `session.GetTargetHandle()` can be used to get target handle. `GetObjects` to find nearby objects can be converted into a list of nearby handles, as seen in this example [first party code](https://github.com/meldavy/tos-ipf/blob/main/extract/script_client.ipf/ai/mcc_ai.lua#L80-L84).
  * A `handle` is an ID that represents an object nearby (npc, monster, pc, boss, etc)
  * You can also play effect on an actor through ```<myActor>:GetEffect():PlayEffect(effectName, scale, offsetEnum)```. Value for offsetEnum is unknown, and can be set as `nil`
* `effectName` a string effect name. Seems that the effects in [forkparticle.xml](https://github.com/meldavy/tos-ipf/blob/main/extract/effect.ipf/forkparticle/forkparticle.xml) are the only ones that work.
* `nodeName` a node on the character where the effect's centroid position will be based on. For instance, `Dummy_bufficon` is a nodeName that represents the area on top of a player's head where usually buffs are displayed. List of authoritative nodes are unknown, you can find all used nodeNames within [animation.xml](https://github.com/meldavy/tos-ipf/blob/main/extract/animation.ipf/pc/mage_m/Mage_m_pose_bloodpack.xml#L4) files, and skill item animation files as well.
* `lifeTime` time in seconds of how long the animation will remain
* `scale` size scale. Invisible when `0`, and can be very large. When experimenting, start with a value around 1~5 and shrink/grow as needed.
* `x` rotation in x axis
* `y` rotation in y axis
* `z` rotation in z axis

Additional resources to study:
* Most information about effect playing comes from [reaction.lua](https://github.com/meldavy/tos-ipf/blob/main/extract/script_client.ipf/reaction/reaction.lua). However, I have yet to understand the full depth of playing a visual effect. For instance, I have still not been able to successfully invoke `effect.PlayGroundEffect()`.

# Running asynchronous time based logic
There are a couple known approaches that are used to implement time based logic, each with specific advantages
* [timer](https://github.com/JTosAddon/JTosAddonWiki/wiki/timer) - used to trigger a task on a set interval. Can stop on demand. Disadvantage is that each timer is a singleton, but if you really do need more than a few timers, there might be a better approach to design your addon.
* `FPS_UPDATE` - a system message that is broadcasted almost on every frame. Thus if you need a process that needs to constantly check for a certain condition, and if you need a very fine grain frequency, you can register to the `FPS_UPDATE` message. Within the game client, this message [is used to update FPS text](https://github.com/meldavy/tos-ipf/blob/main/extract/addon.ipf/fps/fps.lua#L15). But many addons use it as a good-for-almost-everything hook.
* `ReserveScript(funcName, delay)` - used to invoke a function on a [delay](https://github.com/meldavy/tos-ipf/blob/main/extract/addon.ipf/attendance/attendance.lua#L238). Since we do not have mechanisms to sleep or wait without completely freezing the game, `ReserveScript` is the defacto method of scheduling an invocation of a function. This can also be used recursively for times when you need to poll or repeat a process a few times with a small delay in between. But too many recursion can stack overflow so such conditions must be used with care.
