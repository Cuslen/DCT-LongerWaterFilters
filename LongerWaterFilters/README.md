# Longer Water Filters (x5)

Water stages wear five times slower. Filter cartridges and softener salt last five times as long.

Wear runs from 100 % to 0 % and is counted **per served machine per minute**, which is why big
datacenters eat filters so fast (42 machines x 2.5 % = 105 % per minute on the pre-filter).

| Setting (`all:DCTWaterStage`) | Pre-filter | Softener (salt) | With mod |
|---|---|---|---|
| `WearPerMachineMinute` | 0.025 | 0.01 | x0.2 |
| `WearPerChange` (per automatic coolant change) | 0.02 | 0.05 | x0.2 |

The reverse osmosis stage (0.0167 -> 0.0033 per machine minute) is covered too, it is a `DCTWaterStage` as well.

The cooling tower works differently: its fill pack (`FillPack`) has a lifetime in minutes.

| Setting (`all:DCTCoolingTower`) | Default | With mod |
|---|---|---|
| `FillPackFullLoadMinutes` | 45 min at full load | 225 min |
| `HardWaterWearFactor` (untouched) | 3 (hard water wears 3x faster) | 3 |

**Status:** Values read and the stage tweaks verified in game (12/2026). Cooling tower tweak added afterwards.

**Multiplayer:** Single player and co-op host only.

## Install

Requires [DCT ModKit](https://github.com/MajinBarx/DCTModKit) v0.1.0 or newer.
Put the folder into `DataCenter Tycoon\DCTMods\` so that `DCTMods\LongerWaterFilters\mod.json` exists,
then restart the game. Change the factor in `tweaks\water.json` and press Ctrl+F7 to try other values.

Remove the folder, or add `-LongerWaterFilters` to `DCTMods\load_order.txt`, to turn the mod off.
