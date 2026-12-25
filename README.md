# ui fixes, but for SPT 5.0
# DISCLAIMER: i did NOT make this mod, this is a vibecoded slop port of it
the actual mod is by [Tyfon](https://github.com/tyfon7/UIFixes), who knows what they're doing. the first 5.0 port was by mattpsvreis, and this one is built on top of that.

***if this port is broken, do NOT go bother either of them about it. that's on me***

# why?
ui fixes is a must-have for me personally. tarkov is aids without multi-select.

## Features
way too many to list, so here are the good ones:
- select a bunch of items at once and move them all together
- swap two items by dragging one onto the other
- a back button on the flea market
- linked search from an empty slot, so you only see parts that fit it
- keybinds for most of the right click menu
- reloading swaps mags in place instead of throwing yours on the floor

the full list is in [Tyfon's readme](https://github.com/tyfon7/UIFixes#readme).

## Requirements
- SPT 5.0. for 4.x, use the [original](https://github.com/tyfon7/UIFixes)

## Getting started
1. grab the newest `Tyfon-UIFixes` zip from releases.
2. extract it into your SPT folder.
3. restart the server and the game.

settings are under F12.

## Known issues
* 7.0.0 crashes the whole game if you do a linked search on an empty slot. just use a newer one
* 7.0.1 throws errors when you pick parts for an empty slot in the weapon build editor. fixed in 7.0.2
* if something doesn't work, it might be the port and not the mod. see the disclaimer

what changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Building it yourself
this repo only has the files i changed. the first command downloads the rest from Tyfon's repo, at mattpsvreis's port ([pull request 197](https://github.com/tyfon7/UIFixes/pull/197)). you need git and the .NET 10 SDK.

1. `dotnet msbuild get-original.proj`
2. `dotnet build UIFixes.csproj -c Release -p:UseLocalSpt=true -p:SPTPath=<your SPT folder>`
3. `dotnet build UIFixes.Server/UIFixes.Server.csproj -c Release -p:UseLocalSpt=true -p:SPTPath=<your SPT folder>`

heads up: building also copies the mod straight into that SPT folder.

## License
MIT, copyright Tyfon, same as the original. see [LICENSE](LICENSE).
