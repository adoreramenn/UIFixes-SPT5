# ui fixes, but for SPT 5.0

ui fixes is a must-have for me personally. tushonka is aids without multi-select. that's the why out of the way.

## who actually made this
1. **[Tyfon](https://github.com/tyfon7/UIFixes)** made the mod, and knows what they're doing.
2. **mattpsvreis** made the [first 5.0 port](https://github.com/tyfon7/UIFixes/pull/197).
3. **i** had an AI fix what was still broken. it's vibecoded slop from here on down.

***if something's broken, that's on number 3. do NOT go bother the other two***

## which version do i want

| version | |
|---|---|
| **7.0.2** | this one |
| 7.0.1 | throws errors when you pick parts for an empty slot in the weapon build editor |
| 7.0.0 | crashes the whole game if you do a linked search on an empty slot |

get the `Tyfon-UIFixes` zip from releases, extract it into your SPT folder, restart the server and the game. settings are under F12.

on SPT 4.x? wrong repo, use [the original](https://github.com/tyfon7/UIFixes).

more details in [CHANGELOG.md](CHANGELOG.md).

## the good stuff
there's way too much to list, so read [Tyfon's readme](https://github.com/tyfon7/UIFixes#readme) for all of it. the ones i'd riot over:
- **multi-select.** grab a bunch of items and move them all together
- **swapping.** drag one item onto another and they trade places
- **a back button on the flea.** how is this not in the game
- **linked search from an empty slot**, so you only see parts that fit
- **keybinds** for most of the right click menu
- **reloading in place**, instead of throwing your mag on the floor

## where's the rest of the code?
not here. this repo only has the files i changed, and the first command gets the rest from Tyfon's repo. you need git and the .NET 10 SDK.

```
dotnet msbuild get-original.proj
dotnet build UIFixes.csproj -c Release -p:UseLocalSpt=true -p:SPTPath=<your SPT folder>
dotnet build UIFixes.Server/UIFixes.Server.csproj -c Release -p:UseLocalSpt=true -p:SPTPath=<your SPT folder>
```

heads up: building also copies the mod straight into that SPT folder.

the original is MIT, copyright Tyfon, see [LICENSE](LICENSE). my changes are [GPL-3.0](COPYING), copyright (C) 2026 adoreramenn. want it without the GPL? use Tyfon's.
