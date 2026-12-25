# NO_Loadouts

A BepInEx 5 mono mod for the game Nuclear Option.
Adds a new Window to the loadout select menu that allows you to easily select and customize preset loadouts, saving the current Livery, Weapons selection, and fuel level.
Requirements: [BepInEx 5](https://github.com/BepInEx/BepInEx) [Install Instructions](https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE)

Fork of [NO-LoadoutPresets](https://github.com/RudrNaik/NO-LoadoutPresets) by RudrNaik, which is based on the original [NOLoadoutPresets](https://github.com/nikkorap/NOLoadoutPresets) by Nikkorap. Credit for the mod goes to them.

## Installation

Put `NO_Loadouts.dll` into `BepInEx/plugins/NO_Loadouts/`. Remove the original Loadout Presets mod first: both change the same menu and do not work side by side.

To keep your presets, close the game and copy the old config file in `BepInEx/config/` to `NO_Loadouts.cfg` in the same folder. The old file is `com.nikkorap.spiny.loadoutpresets.cfg` or, for older versions, `com.nikkorap.loadoutpresets.cfg`. The format is the same. A saved weapon that no longer exists in the game loads as an empty hardpoint.

## Usage

The `LOADOUTS` window is in the aircraft selection menu. Clicking a row loads that loadout: weapons, fuel and livery. The row with the light frame is the loadout that is on the aircraft, with its weapons and fuel. The presets are listed from the oldest to the newest.

The stripe on the left is the color of the preset: Mixed (gray), Air (light blue), Ground (green) or Sea (dark turquoise). It is only a label. Presets from older versions are Mixed.

- `Last flown`: the loadout you last took off with on this aircraft. It is saved when the aircraft spawns, and opening the menu loads it. Until you fly the aircraft, it is the game's default loadout. If it equals the preset you selected last, that preset is highlighted instead.
- `+ Save as new`: saves what is on the aircraft now as a new preset. Pick a color; the name is filled in from it with the next free number (`Air 2`) until you type your own. An existing name is overwritten only after you confirm it.
- `Edit`: changes the name and color of the framed preset, not its weapons, fuel or livery.
- `Delete`: deletes the framed preset after you confirm it, and loads `Last flown`.
- `Default` (top right): loads the game's default loadout of the aircraft, with a random livery as the game does. It is shown in its own box above the list and never changes a saved loadout.
- `(changed)`: you changed weapons, fuel or livery after loading. `Save` overwrites the preset, `Undo` puts the loaded loadout back. A preset never changes without `Save`.

The characters `=` `\` `"` `'` `[` `]` in a name are replaced with `_`. The name `DEFAULT` is reserved.

With `Enabled = false` in `BepInEx/config/NO_Loadouts.cfg` the game behaves as without the mod.

Compatible with Unrestricted Weapons. When loading loadouts that were made with Unrestricted Weapons active *without* it active, it will strip those hardpoints.

For cargo containers, a preset stores only the container, not the vehicles inside it. A livery that your faction does not have is not applied.

## Build

`dotnet build NO_Loadouts/NO_Loadouts.csproj -c Release` builds against the installed game and deploys to `BepInEx/plugins/NO_Loadouts/NO_Loadouts.dll`. If the game is not in the default Steam folder, add `-p:GameDirectory="<path>"`.

To build without touching the game folder, add `-p:OutputPath=bin/check/`.
