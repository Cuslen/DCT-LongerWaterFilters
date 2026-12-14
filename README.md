# Longer Water Filters (x5) for DataCenter Tycoon

Water treatment eats filters fast in bigger datacenters. This mod makes every water stage wear five times slower:
pre-filter cartridges, softener salt, reverse osmosis and the cooling tower fill pack.

*Unofficial community mod. Not made, endorsed or supported by the developer of DataCenter Tycoon.*

**Download:** [Nexus Mods](https://www.nexusmods.com/datacentertycoon/mods/11) or the zip under [Releases](../../releases).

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

The cooling tower still wears 3x faster on hard (untreated) water (`HardWaterWearFactor`, left unchanged).

Want a different factor? Edit `LongerWaterFilters/tweaks/water.json` and press **Ctrl+F7** in game.

## Requirements

- [DCT ModKit](https://github.com/MajinBarx/DCTModKit) v0.1.0 or newer (with UE4SS 4.0.0+)

## Installation

1. Install the DCT ModKit.
2. Copy the folder `LongerWaterFilters` into `DataCenter Tycoon\DCTMods\`, so that
   `DCTMods\LongerWaterFilters\mod.json` exists.
3. Start the game. `AITycoon\Binaries\Win64\ue4ss\UE4SS.log` shows `loaded LongerWaterFilters`.

To turn it off, delete the folder or add `-LongerWaterFilters` to `DCTMods\load_order.txt`.
The values live in memory only; without the mod they return to default. Back up your saves before using mods:
`%LOCALAPPDATA%\AITycoon\Saved\SaveGames`.

## Tested

- Single player, values read back in game after loading (12/2026).
- Co-op: host only (`"multiplayer": "host_only"`), not tested as a client.

## AI disclosure

The values were found and the files written with Claude Code (Anthropic). Cuslen decided what the mod changes and
tested it in the game.

## License

MIT, see [LICENSE](LICENSE).
