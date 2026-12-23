# Attributes
## X-Ray Follow Range (`enhancedai:xray_follow_range`)
Range at which mobs can see you through blocks. Requires Targeting to be enabled to work

## Spawn Reinforcements Chance (`enhancedai:spawn_reinforcements_chance`)
Used by the Leaders feature to determine the chance for a mob to call reinforcements when hurt. See `enhancedai:mobs/leaders` tag

Note: Push Resistance (0~1 value depicting how much a mob resists being pushed by touch from other mobs) is **not** an EnhancedAI attribute anymore; it was moved to InsaneLib and is now `insanelib:push_resistance`.

# MPR
## Integration
Enhanced AI adds a property and a condition to easily manipulate Data Keys of mobs.
Check them on the [MPR Wiki](https://github.com/Insane96/MobsPropertiesRandomness/wiki/%5BVersion-5%5D-Mobs)

When using the `enhancedai:change_data` property, use the `value` field for boolean/integer/decimal data keys, but use `string_value` instead for **enum** and **list** type data keys (e.g. `miner_mobs/tool_requirement`, `miner_mobs/dimension_whitelist`).

## Data Pack
If Mobs Properties Randomness is installed, an integrated data pack is enabled that will change mobs stats in some ways. Please note that the following infos might be outdated.

### Iron Golems
Iron Golems get an innate 60% damage resistance and 95% push resistance

### Slow Passive Healing
Wolves get a 5% chance every second to heal 1 hp

### Snow Golems
Snow golems get a bonus 5 armor

### Speed Bonus
Most mobs get a 15% movement speed bonus and their swim speed multiplied by 3 (i.e. +200%, since it uses `add_multiplied_base` with amount 2). The movement speed bonus is reduced to 10% when the mob is outside and it's not a full moon

### Spiders
Spiders get a 90% fall damage resistance and a 5% movement speed nerf

### Warden
Wardens get a 0.5 bonus step height

### Wither Skeletons
Wither skeletons have 20% chance to spawn with a bow (further 20% chance for that bow to be enchanted, levels 5~13)

### Wolves
Wolves get a 20% movement speed bonus

### Vindicators
Vindicators get 5 less attack damage

### Vexes
Vexes get 10 less max health

### Small Animals
Small animals (e.g. chickens, rabbits) get a 30% attack damage nerf

### Drowned
Drowned deal 50% less damage with tridents

### Deepness Buff
Mobs spawned in overworld caves get bonus max health and X-Ray follow range the deeper they are (below Y 64, up to bedrock). Mobs spawning in water (e.g. Guardians and other aquatic mobs) don't count as being in a cave, so they don't get the bonus

### Outside Nerf
Mobs affected by the Speed Bonus that spawn outside when it's not a full moon get reduced follow range and X-Ray follow range

### Mob Scaling
Bees, phantoms, sea creatures, skeletons, spiders, vexes and zombies spawn with randomized size (scale attribute)

### Overworld Skeletons / Zombies
Overworld skeletons and zombies have a chance to spawn with armor and enchanted equipment (the deeper the more likely), and skeletons get reduced shooting inaccuracy on hard difficulty. If Insane's Survival Overhaul is installed, zombies get its Copper equipment instead of the vanilla one

### Zombies
Zombies have a chance to spawn as miners, increasing with depth, in overworld caves, and a 5% chance outside during full moons (never when spawning in water)

### Baby Zombies
Baby zombies are disabled (converted to adults on spawn)
