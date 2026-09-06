JSON Configs are a special type of config found in the config folder `enhancedai`

# Mobs
## Break anger
### `break_anger_config`
A list of entities that will get angry if the specified block is broken
* `block`: Block ID or Tag
* `entity`: Entity ID or Tag
* `range`: Radius around the player breaking the block within which entities are searched for (not vision-based; use `requires_line_of_sight` for that)
* `requires_line_of_sight`: If true, the entity must have line of sight of the player (at the moment the block is broken) to get angry

## Shielding
### `shield_block_chance`
A list of shields and their relative chance for a mob to block a hit. Only works if the shield is in the mob's offhand, and there's a 32 tick cooldown after being hit by an axe before the mob can block again
* `id`: Item ID or Tag
* `value`: Chance for the mob to block a hit
