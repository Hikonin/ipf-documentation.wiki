Even as an experienced developer, coding without API documentation is tough. It's a repetitive trial and error process, reverse engineering, a ton of searching around for interesting pieces of code, and then realizing it doesn't work as expected. It's a tough and painful process, so I wanted to use this opportunity as a way to share my findings and document everything as I go. 

When I started addon development, I spent a ton of time just trying to figure out how to get even the most basic of functions working, until I hit a hard stop. At that point, I decided that I'm not an efficient developer without the necessary documentation resources. So I started on my first big attempt at doing a code analysis.

## Dumping ipf source
https://github.com/meldavy/tos-ipf

First things first is doing a source dump. I created a simple application which loops through all IPFs and extracts the lua and xml file using IPFUnpacker. This gives a good starting point of being able to open up the source dump in an IDE and being doing a bunch of ctrl+F to search for interesting lines of code. 

## Dumping globals
https://github.com/meldavy/ipf-documentation/blob/main/global_dump.txt

Globals are the closest thing you can get to an API documentation, as it contains all callable lua functions within the scope of the game.
So the next step was to dump globals. I created a [script](https://github.com/meldavy/tos-addons/blob/main/globaltabledump/src/globaltabledump.lua) that loops through the `_G` global table and dump everything. I learned a lot from table dumps done previously by other community members:
* https://github.com/JTosAddon/JTosAddonWiki/wiki/sessionFuncList
* https://github.com/NoctisCepheus/ToS-Addons-Cepheus/blob/master/function_afterRebuild.lua
But I decided that this information might be out of date and I wanted to build a full dump for myself, resulting in the above global dump.

## Understanding "objects"
I'm fairly new to lua, and my background is majorly in OOP. Thus understanding the difference between a table and userdata initially took some time.

A table is like a map in OOP. It has a key and a value. It can also be used as an array, which is fairly straightforward. You can retrieve many data from the global table, especially from places like the `session` table within `_G`. The tables contain many `getter` functions that usually return you values you expect. However, when handling more complex types (basically almost everything that is not the an object's ID), you will start working with [userdata](https://www.lua.org/pil/28.1.html). `userdata` is an arbitrary data type that is passed between C/C++ code and lua. And considering that low-level languages like C and C++ work with memory addresses rather than objects, types, and references, `userdata` is basically just a pointer to memory. Thus, it becomes impossible to know what fields and values are exposed by `userdata` objects, and you are basically stuck with a blackbox. 

... work in progress