# NO_Loadouts

A BepInEx 5 mono mod for the game Nuclear Option.
Adds a new Window to the loadout select menu that allows you to easily select and customize preset loadouts, saving the current Livery, Weapons selection, and fuel level.
Requirements: [BepInEx 5](https://github.com/BepInEx/BepInEx) [Install Instructions](https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE)

Fork of [NO-LoadoutPresets](https://github.com/RudrNaik/NO-LoadoutPresets) by RudrNaik, which is based on the original [NOLoadoutPresets](https://github.com/nikkorap/NOLoadoutPresets) by Nikkorap. Credit for the mod goes to them.

## Installation

Put `NO_Loadouts.dll` into `BepInEx/plugins/NO_Loadouts/`. Remove the original Loadout Presets mod first: both change the same menu and do not work side by side.

To keep your presets, close the game and copy the old config file in `BepInEx/config/` to `NO_Loadouts.cfg` in the same folder. The old file is `com.nikkorap.spiny.loadoutpresets.cfg` or, for older versions, `com.nikkorap.loadoutpresets.cfg`. The format is the same. A saved weapon that no longer exists in the game loads as an empty hardpoint.

## Usage

<img width="352" height="376" alt="image" src="https://github.com/user-attachments/assets/418a7fa0-0e05-404b-bd13-eb4f3bd4779c" />

- `DEFAULT` loadout is volatile, it automatically saves the last loadout you used, other loadouts are changed manually in `edit` mode.
- `New` create a new preset with the specified name, the following characters are not allowed: `=` `\` `"` `'` `[` `]` `\r` `\n` `\t`.
- `Apply` update the selected preset with current loadout and name.
- `Delete` delete the selected preset, will request confirmation

Now compatible with Unrestricted Weapons. When loading loadouts that were made with Unrestricted Weapons active *without* it active, it will strip those hardpoints.

For cargo containers, a preset stores only the container, not the vehicles inside it.

## Build

`dotnet build NO_Loadouts/NO_Loadouts.csproj -c Release` builds against the installed game and deploys to `BepInEx/plugins/NO_Loadouts/NO_Loadouts.dll`. If the game is not in the default Steam folder, add `-p:GameDirectory="<path>"`.

To build without touching the game folder, add `-p:OutputPath=bin/check/`.
