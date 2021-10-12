Today I was debugging a really dumb ACUtil bug for an hour. I'm pretty sure every other addon developer has already went through this and found their own workaround. But encountering it for the first time, I was really lost.

## Preface
While working on a new addon, I implemented a hook using ACUtil, and it was working while testing. But after packaging it and testing it afterwards, the hook started to not run at all. But back in my testing environment, it would work - it just wouldn't work after packaging.

One difference is that in my testing environment, I name my addons "TEST", while in production, I do a quick `ctrl+R` to find and replace all instances of TEST with the actual name of my addon, in this case, `NearbyPlayerInfo`. So I thought this was either some kind of illegal naming, or I may have messed up the packaging or whatnot... But at the end, I was wrong.

## `acutil.setupHook()`
The root cause of this issue was acutil's [`setupHook()`](https://github.com/Tree-of-Savior-Addon-Community/AC-Util/blob/master/src/acutil.lua#L237-L245) function. 