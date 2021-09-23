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

