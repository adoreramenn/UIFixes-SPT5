# Changelog

## 7.0.2

- Fixed errors when picking a part for an empty slot in the weapon build editor. Empty operation results were null in IL2CPP.
- Same fix for multi-select dragging and modding weapons in raid.

## 7.0.1

- Fixed a crash to desktop when using linked search on an empty slot. The search parameters were boxed with a null IL2CPP class.

## 7.0.0 - SPT 5.0

UI Fixes 7.0.0 is the SPT 5.0 port of the 6.0.5 client/server mod. It targets EFT 1.3.5.1, Unity 6 IL2CPP, BepInEx 6, and .NET 10.

### Platform

- Retargeted the client plugin from BepInEx 5 / Mono to `BasePlugin` and BepInEx 6 IL2CPP.
- Retargeted the server mod to SPT 5.0 (`~5.0.0`) and the current server package layout.
- Switched package sources to the SPT 5.0 / Tushonka feeds used by this client.
- Added IL2CPP helpers for pointer equality, grid addresses, task conversion, and component construction.
- Custom MonoBehaviours now use the required IL2CPP `IntPtr` constructors.
- Harmony transpilers are not used. Patches that depended on inlined methods were moved to the live declaring method.
- Plugin GUID remains `com.tyfon.uifixes`. Client and server version are `7.0.0`.

### Carried forward from the 6.0.5 line

- All existing UI Fixes features from 6.0.5, including multi-select, flea history, inspect tools, trader helpers, hideout helpers, and raid QoL.
- Trader avatar / quest hand-in indexing from the performance fork, so opening traders and the tasks screen does not rescan the whole inventory for every icon.

### IL2CPP runtime fixes

- Plugin load no longer dies on dialog, error screen, enum registration, task serializer, weapon-modding cursor, or constructor matching failures.
- Right-click Inspect works again. Tag interaction lists are returned as IL2CPP lists instead of managed iterators.
- Context menus that used custom `ContextInteractions<T>` enums are rebased onto `ContextInteractions<EItemInfoButton>` so hovering Unload Ammo no longer crashes the client.
- Magazines, insurance, repair, and open-all menus register as valid IL2CPP types.
- Trader assort and stash grids render again. Settings that used `UnityEngine.PlayerPrefs` now use a file-backed prefs store, because PlayerPrefs fails to initialize on this client.
- Opening the flea no longer crashes. Locked-offer quest names are parsed with managed `System.Text.Json` instead of IL2CPP Newtonsoft types on a thread-pool continuation.
- Transfer item screens can close without the confirmation dialog when that setting is off. The close path no longer re-enters `CloseScreenInterruption`.
- Multi-select move, highlight cleanup, and leftover no-fit borders were repaired for IL2CPP object identity and pooled item views.
- Grid placement uses the live cell size and backing fields. Most stash cells place correctly; a remaining edge cell can still pick a neighboring slot.
- The multi-select count overlay is cleared on the next drag, including a single-item left-click hold and drag.
- Stash short names stay visible on untagged items. The tag-over-name patch now runs only when the item actually has a tag.

### Build and install

- Client output: `BepInEx/plugins/UIFixes/Tyfon.UIFixes.dll`
- Server output: `SPT_Runtime/user/mods/Tyfon.UIFixes.Server/Tyfon.UIFixes.Server.dll`
- Hard client dependencies: `com.sptushonka.core`, `com.bepis.bepinex.configurationmanager`
- Local install path belongs in `Shared.props.user`. Optional Fika compile still looks for `refs/Fika.Core.dll`.

### Fixes on top of pull request 197

- Multi-select: a target cell past the right or bottom edge of a grid no longer wraps around to the opposite edge.
- Multi-select: each move now waits for the previous transaction to finish. Before, a transaction still in flight was treated as not started.
- Revolver and multi-barrel loading build their IL2CPP result on the main thread instead of a thread pool thread.
- Multi-select patch state is reset on the main thread, and also after a cancelled or failed move.
- Fika settings sync is optional at compile time (`FIKA` is defined when `Fika.Core.dll` is found).
- `-p:UseLocalSpt=true -p:SPTPath=<SPT folder>` builds against an SPT 5.0 install instead of the NuGet feed.

### Known limits

- Folding or unfolding a weapon no longer shifts it to make room. The 5.0 rewrite only simulates the move.

- SPT 5.0 IL2CPP cannot apply Harmony transpilers. Any future change that needs IL rewriting has to be done with prefix/postfix/finalizer patches or a different hook.
- The stash placement edge case reported in the pull request should be covered by the grid edge fix above, but this is not confirmed in game.
- A few vanilla methods still share native bodies with unrelated methods. Those patches stay on the method that owns the body, or they guard the postfix.
