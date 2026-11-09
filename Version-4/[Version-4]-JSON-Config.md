JSON Configs are a special type of config found in the config folder `enhancedai`

# Mobs
## Break anger
### `break_anger_config`
A list of entities that will get angry if the specified block is broken
* `block`: Block ID or Tag
* `entity`: Entity ID or Tag
* `range`: Radius around the player breaking the block within which entities are searched for (not vision-based; use `requires_line_of_sight` for that)
* `requires_line_of_sight`: If true, the entity must have line of sight of the player (at the moment the block is broken) to get angry

## Custom targeting
### `custom_hostile`
A list of custom targeting rules, not applied through Data Keys, so can't be changed at runtime. This might not work properly as the targeting system is not meant to be expanded like this
* `priority`: Priority of the target goal added to the mob
* `attacker`: Entity ID or Tag of the mobs that get the target goal
* `target`: Entity ID or Tag of the entities that will be targeted
* `chance`: (Optional, defaults to 1) Chance for the attacker to get the target goal
* `add_attack_goal`: (Optional, defaults to false) If true, the attacker also gets a melee attack goal and a hurt by target goal, for mobs that can't normally attack

## Shielding
### `shield_block_chance`
A list of shields and their relative chance for a mob to block a hit. Only works if the shield is in the mob's offhand, and there's a 32 tick cooldown after being hit by an axe before the mob can block again. Like vanilla shields, only damage coming from the front can be blocked, including projectiles and explosions (piercing arrows can't)
* `id`: Item ID or Tag
* `value`: Chance for the mob to block a hit
