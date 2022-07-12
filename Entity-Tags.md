## NBT
All the following NBT Tags are stored in the `ForgeData` tag with the "enhancedai" prefix.  
E.g. for a miner zombie the nbt would look like `{ForgeData:{"enhancedai:miner": 1b}, Attributes: ...}`

## Animal
* `speed_multiplier_when_aggroed`: The multiplier to the movement speed of the animal when it's attacking

## Blaze
* `time_between_fireballs`: How many ticks pass between shooting fireballs. Vanilla is 6
* `fireballs_shot`: How many fireballs blazes shoot. Vanilla is 3
* `recharge_time`: Time (in ticks) taken by the blaze to recharge (before setting himself on fire). Vanilla is 100
* `charge_time`: Time (in ticks) taken by the blaze to charge (while on fire before shooting fireballs). Vanilla is 60
* `fireballs_per_shot`: How many fireballs are shot per shot. Vanilla is 1
* `inaccuracy`: The higher the more spread up shots will be. Setting both to -1 will use the vanilla behaviour which is based off the distance from the target (more distance = more inaccuracy)