# Longer Water Filters (x5) for DataCenter Tycoon

Water treatment eats filters fast in bigger datacenters. This mod makes every water stage wear five times slower:
pre-filter cartridges, softener salt, reverse osmosis and the cooling tower fill pack.

*Unofficial community mod. Not made, endorsed or supported by the developer of DataCenter Tycoon.*

**Download:** [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3863099041) (easiest), [Nexus Mods](https://www.nexusmods.com/datacentertycoon/mods/11) or the zip under [Releases](../../releases).

**More from me:** [Bigger Drone Hub](https://github.com/Cuslen/DCT-BiggerDroneHub), one drone hub for the whole map.

## Why filters run out so fast

Wear runs from 100 % to 0 % and is counted **per served machine per minute**. With 42 machines the pre-filter
loses 42 x 2.5 % = 105 % per minute, so a cartridge lasts under a minute. A second unit of the same stage does not
share the load unless it sits on its own water line (see the water combiner).

## What it changes

| Target | Setting | Default | With mod |
|---|---|---|---|
| `all:DCTWaterStage` (pre-filter, softener, reverse osmosis) | `WearPerMachineMinute` | pre-filter 0.025, softener 0.01, osmosis ~0.0167 | x0.2 |
| `all:DCTWaterStage` | `WearPerChange` (per automatic coolant change) | 0.02 / 0.05 / 0.015 | x0.2 |
| `all:DCTCoolingTower` | `FillPackFullLoadMinutes` | 45 min at full load | 225 min |
| `settings:DCTSupplySettings` | `MinConsumableMinutes` (new in the game) | 8 min | 40 min |

**Why the last line matters:** newer game versions guarantee every consumable a minimum lifetime of 8 minutes. Big
datacenters always sit at that limit, so slower wear alone (version 1.1.0) changes nothing there. Measured in game
1.0.3 with 128 racks: reverse osmosis 7 -> 35 min, softener 41 -> 204 min,
pre-filter about 4 -> 24 s and cooling tower fill pack about 5 -> 52 s per 1 % (one hand-timed run each). The limit is a general setting, so other
consumables may last longer too.

The cooling tower still wears 3x faster on hard (untreated) water (`HardWaterWearFactor`, left unchanged).

The mod only makes parts last longer, it raises no capacity: the cooling tower still shows 1,000 L/min. To see that it
works, compare the remaining time on the reverse osmosis unit or the softener with and without the mod.

Want a different factor? Edit `LongerWaterFilters/tweaks/water.json` (with the ModKit, press **Ctrl+F7** in game).

## Requirements

- Game 1.0.3 or newer: nothing else, the game loads the mod itself.
- Older versions: [DCT ModKit](https://github.com/MajinBarx/DCTModKit) v0.1.0 or newer (with UE4SS 4.0.0+). Version 1.2.0
  was tested without the ModKit only.

## Installation

1. Copy the folder `LongerWaterFilters` into `DataCenter Tycoon\DCTMods\`, so that
   `DCTMods\LongerWaterFilters\mod.json` exists. With an older game version, install the DCT ModKit first.
2. Choose the mod when you start a new game. For an existing save, open Load game and click the puzzle icon next to it.

To turn it off, deselect it for the save or delete the folder.
The values live in memory only; without the mod they return to default. Back up your saves before using mods:
`%LOCALAPPDATA%\AITycoon\Saved\SaveGames`.

## Tested

- Single player, game 1.0.3 without ModKit, displays compared with and without the mod (12/2026).
- Co-op: host only (`"multiplayer": "host_only"`), not tested as a client.

## AI disclosure

The values were found and the files written with Claude Code (Anthropic). Cuslen decided what the mod changes and
tested it in the game.

## Changelog

- **1.2.0** – Works with the built-in mod support of game 1.0.3. Raises the new minimum lifetime, so the mod has an
  effect in big datacenters again. Comments removed from the JSON file, German description added.
- **1.1.0** – First release.

## License

MIT, see [LICENSE](LICENSE).
