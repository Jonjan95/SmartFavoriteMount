# SmartFavoriteMount

Shared addon rules (Lua 5.1, installing into the game, commits) are in `..\CLAUDE.md`. This file adds what is
specific to this addon.

## What it is
One key (or `/sfm`) summons a random usable favorite: a flying favorite where `IsFlyableArea()`, else a ground one
(also the fallback when no flying favorite is usable); pressed while mounted, it dismounts. Favorites are set with
**Ground** / **Flying** checkboxes added to the Mount Journal. `/sfm list` prints them.

This is a **Retail** addon (`## Interface: 120007`, game folder `_retail_`), unlike the other addons here, which are
for WoW Forever. It uses Retail APIs (`C_MountJournal`, `MountJournal`, `Blizzard_Collections`): check that an API
exists on Retail, and don't port Forever code over.

## Files
- `SmartFavoriteMount.toc` — metadata, `## SavedVariables: SmartFavoriteMountDB`, loads the one Lua file.
- `SmartFavoriteMount.lua` — everything: mount helpers, database + migration, `SummonSmartFavorite`, the Mount
  Journal checkboxes, events, `/sfm`.
- `Bindings.xml` — the keybinding; calls the global `SummonSmartFavorite()`.

## How to check a change
There are no automated tests. Check in game (Retail): copy the `.toc`, `.lua` and `Bindings.xml` into
`_retail_\Interface\AddOns\SmartFavoriteMount\`, `/reload` with `/console scriptErrors 1` on, then:
1. Open the Mount Journal (Shift+P): the Ground/Flying checkboxes sit at its bottom, follow the selected mount and
   toggle it; the tooltip names the mount.
2. `/sfm list` shows the favorites; they survive a `/reload`.
3. `/sfm` (and the key under Keybindings → AddOns) in a flyable zone picks a flying favorite, in a no-fly area a
   ground one; with no usable favorite it does nothing, silently. Pressed while mounted, it dismounts.
4. Changing the database: also load with an old `SmartFavoriteMountDB` (from `WTF\Account\...\SavedVariables`).

## Rules for this addon
- `SummonSmartFavorite` must stay a global with that name, and `BINDING_NAME_SFM_SUMMON_SMART_FAVORITE` must match
  the binding name in `Bindings.xml`, or the keybinding breaks.
- Saved data: `SmartFavoriteMountDB.ground` / `.flying` map `mountID → true`, plus `.version`. Changing that shape
  means bumping `DATABASE_VERSION` and extending `MigrateFavorites`; keep reading the old formats (v1 stored names).
- The Mount Journal is load-on-demand (`Blizzard_Collections`): UI setup must work whichever addon loads first (both
  `ADDON_LOADED` branches) and must not create the checkboxes twice.
- Extend Blizzard UI with `hooksecurefunc` and frames of our own; never replace Blizzard functions (taint).
- No chat output except `/sfm list` and `/sfm` help; summoning stays silent (README promises no chat spam).
