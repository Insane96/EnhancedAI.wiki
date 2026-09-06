JSON Configs are a special type of config found in the config folder `enhancedai`

# Mobs
## Break anger
### `break_anger_config`
A list of entities that will get angry if the specified block is broken
* `block`: Block ID or Tag
* `entity`: Entity ID or Tag
* `range`: Range at which the entity can see the player break blocks
* `requires_line_of_sight`: If the entity must see the player to get angry

## Shielding
### `shield_block_chance`
A list of shields and their relative chance for a mob to block a hit
* `id`: Item ID or Tag
* `value`: Chance for the mob to block a hit
