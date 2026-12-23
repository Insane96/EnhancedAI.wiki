These are all the data keys available for the /enhancedai command (or MPR property/condition). The data id is the feature name (e.g. `animal_scared_attack`) and the data name (e.g. `neutral`), so `enhancedai:animal_scared_attack/neutral`

# Index
## Animals
- [animal_scared_attack](#animal_scared_attack)
- [animals_panic](#animals_panic)
- [not_tempted_animals](#not_tempted_animals)
- [stay_near_dismount](#stay_near_dismount)
## Blaze
- [blaze_attack](#blaze_attack)
## Bugs
- [silverfish_merge_with_stone](#silverfish_merge_with_stone)
- [silverfish_wake_up_friends](#silverfish_wake_up_friends)
## Creeper
- [creeper_launch](#creeper_launch)
- [creeper_swell](#creeper_swell)
- [disable_falling_swelling](#disable_falling_swelling)
- [tnt_like_creepers](#tnt_like_creepers)
## Drowned
- [drowning_targets](#drowning_targets)
- [sun_resistant_drowned](#sun_resistant_drowned)
## Ghast
- [ghast_shooting](#ghast_shooting)
## Illager
- [pillager_shoot](#pillager_shoot)
## Mobs
- [vehicle_anti_cheese](#vehicle_anti_cheese)
- [avoid_explosions](#avoid_explosions)
- [actual_blindness](#actual_blindness)
- [climbing](#climbing)
- [falling_shockwave](#falling_shockwave)
- [fisher_mobs](#fisher_mobs)
- [lunge_at_target](#lunge_at_target)
- [miner_mobs](#miner_mobs)
- [parkour](#parkour)
- [patrol](#patrol)
- [pearler_mobs](#pearler_mobs)
- [pick_up_and_throw](#pick_up_and_throw)
- [riding](#riding)
- [sprint](#sprint)
- [targeting](#targeting)
- [teleport_anti-cheese](#teleport_anti-cheese)
- [teleport_to_target](#teleport_to_target)
- [web_thrower](#web_thrower)
- [air_steal](#air_steal)
- [biting_mobs](#biting_mobs)
- [fire_immune_ticks](#fire_immune_ticks)
- [flee_target](#flee_target)
- [item_disruption](#item_disruption)
- [jump](#jump)
- [leaders](#leaders)
- [open_doors](#open_doors)
- [panic_on_fire](#panic_on_fire)
- [random_stroll](#random_stroll)
- [shielding](#shielding)
- [wetting_attacks](#wetting_attacks)
## Phantom
- [grabbing_phantoms](#grabbing_phantoms)
## Shulker
- [shulker_attack](#shulker_attack)
- [shulker_bullets](#shulker_bullets)
## Skeleton
- [skeleton_flee_target](#skeleton_flee_target)
- [skeleton_shoot](#skeleton_shoot)
## Slime
- [slime_jump_delay](#slime_jump_delay)
## Snow Golem
- [snow_golems_freezing_snowballs](#snow_golems_freezing_snowballs)
- [snow_golems_damaging_snowballs](#snow_golems_damaging_snowballs)
## Villager
- [villager_attacking](#villager_attacking)
- [villager_eat_to_heal](#villager_eat_to_heal)
- [villager_golem_repair](#villager_golem_repair)
## Warden
- [warden_darkness_range](#warden_darkness_range)
- [warden_listen_range](#warden_listen_range)
- [warden_sonic_boom_range](#warden_sonic_boom_range)
## Witch
- [allied_monsters](#allied_monsters)
- [dark_art](#dark_art)
- [thirsty_witches](#thirsty_witches)
- [witch_potion_throwing](#witch_potion_throwing)

# Animals
[Back to Index](#index)

## animal_scared_attack
* `neutral` (boolean): If true, the animal is neutral, so will attack when provoked
* `hostile` (boolean): If true, the animal will attack the nearest player. Also follow range is reduced by 50%. `player_scared` is set to false and `neutral` is set to true.
* `player_scared` (boolean): If true, the animal will flee from players
* `attack_movement_speed_mod` (decimal): The attack speed modifier for the animal speed when chasing entities to attack
* `flee_distance_far` (integer): The distance within at which the animal will flee the player
* `flee_distance_near` (integer): The distance within at which the animal will flee the player at higher speed
* `flee_speed_far` (decimal): The speed at which the animal will flee
* `flee_speed_near` (decimal): The speed at which the animal will flee when distance <= `flee_distance_near`
* `horizontal_flee_distance` (integer): The distance the mob tries to move away from target horizontally
* `vertical_flee_distance` (integer): The distance the mob tries to move away from target vertically

## animals_panic
* `panic_speed_mod` (decimal): Animal's speed will be multiplied by this value when panicking

## not_tempted_animals
* `not_tempted` (boolean): If true, the animal is not tempted by food. Setting it back to false at runtime doesn't give the tempt goal back

## stay_near_dismount
* `dismount_pos` (block position): The position the animal doesn't wander farther than `range` (feature config, default 10) blocks from. Set when a player dismounts the animal and removed when a player mounts it. While leashed it follows the animal, so it becomes where the animal gets unleashed. Stored as a long

# Blaze
[Back to Index](#index)

## blaze_attack
* `time_between_fireballs` (integer): Ticks between each fireball
* `fireballs_shot` (integer): Fireballs shot per round
* `recharge_time` (integer): Ticks taken by the blaze to recharge (before setting himself on fire)
* `charge_time` (integer): Ticks taken by the blaze to charge (while on fire before shooting fireballs)
* `fireballs_per_shot` (integer): How many fireballs are shot per shot
* `inaccuracy` (integer): The higher the value, the less accurate the blaze is

# Bugs
[Back to Index](#index)

## silverfish_merge_with_stone
* `chance_to_merge_with_stone` (integer): 1 in this chance for a silverfish every 2 ticks to merge with a stone

## silverfish_wake_up_friends
* `ticks_after_hurt_to_wake_up_friends` (integer)
* `chance_to_stop_waking_up_friends` (integer): Everytime a silverfish is woken up there is 1 in this chance to stop waking up more silverfish.
* `vertical_wake_up_range` (integer): Y range on which a hurt silverfish checks for infested stone to break
* `horizontal_wake_up_range` (integer): XZ range on which a hurt silverfish checks for infested stone to break

# Creeper
[Back to Index](#index)

## creeper_launch
* `launch` (boolean): If true, the creeper can launch towards its target
* `inaccuracy` (integer): The inaccuracy of the launching creeper. The higher, the less accurate
* `particles` (boolean): If true, creeper that can launch will show cloud particles

## creeper_swell
* `walking_fuse` (boolean): If true, the creeper will continue walking while swelling
* `walking_fuse_speed_modifier` (decimal): Speed modifier applied to the creeper when walking with active fuse
* `ignore_walls` (boolean): If true, the creeper will not require line of sight of the target to blow up
* `breach` (boolean): If true, the creeper can breach to open walls
* `breach_horizontal_range` (decimal): Horizontal range for breach behavior
* `beta_strafe` (boolean): If true, enables beta-style strafing behavior
* `beta_left_strafe` (boolean): If true, the creeper will strafe to the left in beta style, otherwise to the right
* `blow_up_on_death` (enum): Whether the creeper explodes on death. Valid values: 'NO', 'CHARGED_ONLY' (only if charged), 'YES'. Angry creepers can also explode on death regardless of this value (by default config). Being an enum, when changed via MPR's `enhancedai:change_data` property it must be set with `string_value`, not `value`
* `force_explode` (boolean): If true, forces the creeper to explode when starts swelling
* `angry` (boolean): If true, the creeper becomes angry with modified properties. Angry creepers take slightly more time to explode, have bigger explosion range, 50% knockback resistance, drop 4x loot, will have particle, name, a different sound and will blow up on death (by default config)
* `explosion_sound` (string): The sound to play when the creeper explodes. Valid values: 'none' (normal explosion sound), 'cena' (john cena theme, default for angry creepers), 'wtf_boom' (self-explanatory), 'old' old explosion sound.

## disable_falling_swelling
* `disable_falling_swelling` (boolean): If true, the creeper will not start exploding when falling

## tnt_like_creepers
* `tnt_like` (boolean): If true, the creeper will explode when it's damaged by an explosion

# Drowned
[Back to Index](#index)

## drowning_targets
* `drowning_targets` (boolean): If true, the mob picks up its target when it has low air and drags it underwater to drown it. Players can't dismount while being drowned

## sun_resistant_drowned
* `ticks` (integer): Ticks before the drowned stops being sun resistant

# Ghast
[Back to Index](#index)

## ghast_shooting
* `attack_cooldown` (integer): Ticks between each attack
* `fireballs_shot` (integer): How many fireballs ghast shoot in rapid succession before cooldown
* `shoot_when_not_seen` (boolean): If true, ghast will shoot fireballs even when not seeing the target; when it can't see the target, the cooldown between bursts is divided by 4, making it shoot much more often

# Illager
[Back to Index](#index)

## pillager_shoot
* `shooting_range` (integer): The range at which the pillager can shoot
* `shooting_cooldown` (integer): Ticks before reloading the crossbow
* `inaccuracy` (integer): The higher the value, the less accurate the pillager is

# Mobs
[Back to Index](#index)

## vehicle_anti_cheese
* `prevent_riding` (boolean): If true, the mob will not be able to mount vehicles
* `break_vehicle` (boolean): If true, the mob will break vehicles when targeting entities

## avoid_explosions
* `can_run_from_explosions` (boolean): If true, the mob can run away from exploding creepers
* `can_run_from_tnt` (boolean): If true, the mob can run away from TNT
* `flee_speed_far` (decimal): Speed multiplier when the mob runs from explosions, and it's farther than 7 blocks away
* `flee_speed_near` (decimal): Speed multiplier when the mob runs from explosions, and it's within 7 blocks

## actual_blindness
* `blindness_range_multiplier` (decimal): Follow range is multiplied by this value if the mob has blindness

## climbing
* `can_climb_ladders` (boolean): If true, the mob can climb ladders and similar blocks
* `can_climb_walls` (boolean): If true, the mob can climb walls like spiders
* `climbable_search_radius` (integer): Horizontal radius in which the mob looks for a ladder or similar block to reach a target that's higher up and can't be reached

## falling_shockwave
* `jump_strength` (decimal): The strength of the jump when performing a shockwave
* `jump_cooldown` (integer): Cooldown in ticks between shockwave jumps
* `min_fall_distance` (integer): If the mob falls for less than this amount of blocks, the shockwave will not happen
* `damage_per_block` (decimal): Damage dealt per block of fall distance
* `knockup_strength_ratio` (decimal): Fall distance is multiplied by this to get the upward knockback applied to nearby entities
* `horizontal_base_range` (decimal): Base horizontal range of the shockwave effect
* `vertical_base_range` (decimal): Base vertical range of the shockwave effect
* `horizontal_range_per_block` (decimal): Additional horizontal range added per block of fall distance
* `vertical_range_per_block` (decimal): Additional vertical range added per block of fall distance

## fisher_mobs
* `hook_hands_chance` (decimal): Chance for a fisher mob to steal an item in the entity's hands instead of reeling the player
* `reel_in_ticks` (integer): How fast the mob will reel in the hooked entity (in ticks)
* `cooldown` (integer): How long the mob will wait before casting the bobber again (in ticks). The cooldown is doubled if successfully reels in someone
* `force_reel_in` (integer): After how many ticks the mob will be forced to reel in the bobber
* `fish_range` (decimal): Range at which the mob will fish targets
* `attack_range` (decimal): Range at which the mob will stop fishing and attack the target
* `inaccuracy` (integer): The higher the value, the less accurate the fishing rod throw is

## lunge_at_target
* `can_lunge` (boolean): If true, the mob stops for a moment and then lunges at its target when in range. Only while attacking in melee, on land, with the target in sight and not more than 1.5 blocks higher or lower. By default 30% of the mobs in the `enhancedai:mobs/can_lunge` tag can lunge, rolled when they spawn
* `min_distance` (decimal): Minimum distance from the target to lunge
* `max_distance` (decimal): Maximum distance from the target to lunge
* `cooldown` (integer): Ticks after landing before the mob can lunge again. By default 160/100/80 (Easy/Normal/Hard), set when the mob spawns
* `wind_up_ticks` (integer): Ticks the mob stands still (kicking up running particles) before lunging. 0 to lunge immediately
* `horizontal_strength_multiplier` (decimal): The horizontal strength is calculated so that the mob lands right in front of the target, then multiplied by this value
* `vertical_strength` (decimal): Vertical speed of the lunge

## miner_mobs
* `miner` (boolean): If true, the mob can mine blocks to reach the target
* `tool_requirement` (enum): Tool requirement for mining. Valid values:
  * 'NO_TOOL': can mine any block, even with an empty hand
  * 'ANY_TOOL': needs any tool (pickaxe, axe, shovel, hoe), then can mine any block
  * 'HARVEST': can mine blocks that drop without a tool with anything, needs the correct tool for blocks that require it (e.g. dirt, planks and glass with anything, stone only with a pickaxe)
  * 'MATCHING_TOOL': needs the tool matching the block (e.g. dirt only with a shovel, planks only with an axe, stone only with a pickaxe). Blocks not in the `enhancedai:miner/has_correct_tool` block tag (e.g. glass, wool) can be mined with any tool

  The old names 'NONE', 'CORRECT_TOOL_FOR_REQUIRED' and 'CORRECT_TOOL_FOR_ANY_BLOCK' are still accepted and mean 'NO_TOOL', 'HARVEST' and 'MATCHING_TOOL' respectively. Being an enum, when changed via MPR's `enhancedai:change_data` property it must be set with `string_value`, not `value`
* `max_y` (integer): Mobs can mine from the bottom of the world to this Y level
* `max_target_distance` (integer): The maximum distance from the target at which the mob can mine. Set to 0 to always mine
* `time_to_break_multiplier` (decimal): Multiplier for the time a mob takes to break blocks. E.g. with 2, mobs will take twice the time to mine a block
* `dimension_whitelist` (list of strings): List of dimensions where mobs can mine
* `offhand` (boolean): If true (default), the mob uses the off-hand item to mine. If false, the main-hand item is used instead

## parkour
* `can_parkour` (boolean): If true, the mob can leap over a few blocks

## patrol
* `patrol` (boolean): If true, the mob moves back to its patrol position when it gets too far away from it
* `pos` (block position): The position the mob moves back to. By default it's where the mob spawned. Stored as a long
* `range` (decimal): How far from `pos` the mob can get before moving back

## pearler_mobs
* `inaccuracy` (integer): Inaccuracy when throwing the ender pearl. The higher the value, the less accurate

## pick_up_and_throw
* `can_pick_up` (string): Entity type tag of mobs that can be picked up by this mob. Set to empty string to disable. Defaults to `enhancedai:mobs/pick_up_and_throw/can_be_picked_up`
* `min_distance_to_pick_up` (integer): Minimum distance from the target to let the mob pick up another mob
* `max_distance_to_throw` (integer): Maximum distance beyond which the mob will not throw the picked up mob
* `speed_modifier_to_pick_up` (decimal): Speed modifier applied to the mob when it picks up another mob
* `cooldown` (integer): Cooldown in ticks after throwing a mob. Also goes on cooldown if can't reach the targeted mob for a few seconds

## riding
* `can_mount` (string): Entity type tag of mobs that can be mounted by this mob. Set to empty string to disable. Defaults to `enhancedai:mobs/riding/can_mount`

## sprint
* `can_sprint` (boolean): If true, mob can sprint

## targeting
* `neutral` (boolean): If true, the mob will not attack players until provoked
* `max_visited_nodes_multiplier` (decimal): Multiplier for the number of nodes mobs can visit when pathfinding. Higher values improve pathfinding at the cost of performance
* `hurt_by_prefer_players` (boolean): If true, mobs will prefer to attack players over other mobs when hurt
* `hurt_by_prevent_infighting` (boolean): If true, mobs will not attack other mobs when hurt
* `target_chance` (integer): 1 in X chance every other tick for a mob to target a nearby entity. Lower values make targeting more responsive
* `must_sense_target` (boolean): If true, the mob must be able to sense the target (sight, xray or glowing) to keep targeting it, otherwise it may stop following it
* `unsensed_forget_ticks` (integer): How many ticks before a mob forgets about the target if it can't sense it anymore (only applies if `must_sense_target` is true)
* `alert_range` (integer): Range at which mobs will alert others of the same type when attacked
* `can_be_alerted` (boolean): If true, this mob can be alerted by a nearby mob of the same type that was attacked

## teleport_anti-cheese
* `use_teleport_anti_cheese` (boolean): If true, the mob will teleport the target near them after being unable to reach them

## teleport_to_target
* `can_teleport` (string): Entity type tag of mobs that can be mounted by this mob. Set to empty string to disable. Defaults to `enhancedai:mobs/teleport_to_target/can_be_teleported`

## web_thrower
* `web_thrower` (boolean): If true, the mob can throw webs at targets
* `poisonous_web` (boolean): If true, the webs will poison entities like cave spider attacks
* `place_web_on_block_hit` (boolean): If true, places a cobweb when the web projectile hits a block
* `place_web_on_entity_hit` (boolean): If true, places a cobweb when the web projectile hits an entity
* `destroy_web_after` (integer): Ticks before placed cobwebs are destroyed (-1 to never destroy)
* `damage` (decimal): Damage dealt by web projectiles (scales with difficulty)
* `cooldown` (integer): Ticks between web throws
* `distance_min` (decimal): Minimum distance to start throwing webs (0 to throw at any distance)
* `distance_max` (decimal): Maximum distance to throw webs
* `apply_speed` (boolean): If true, mob gains speed boost on hit (adds 5s to cooldown)
* `slowness/enable` (boolean): If true, applies slowness effect on hit
* `slowness/duration` (integer): Duration of slowness effect in ticks
* `slowness/amplifier` (integer): Level of slowness effect (0 = I, 1 = II, etc.)
* `slowness/stack_amplifier` (boolean): If true, slowness level increases with multiple hits
* `slowness/max_slowness_amplifier` (integer): The effective cap for the slowness level when stacking is enabled is actually one below this value (e.g. with the default of 2, the applied slowness will never exceed level II)

## air_steal
* `stolen_ticks` (integer): How many ticks of air are stolen from entities when attacked by the mob

## biting_mobs
* `chance` (decimal): Chance for a mob to bite an attacker when hit by a non-weapon attack
* `damage` (decimal): The damage dealt to the attacker when bitten

## fire_immune_ticks
* `fire_immune_ticks` (integer): How many ticks a mob can be in fire before being set on fire. Vanilla is 1 for all entities except players where it's 20

## flee_target
* `avoid_target` (boolean): If true, the mob will flee from its target
* `attack_when_avoiding` (boolean): If true, the mob can attack while running away (only works for ranged mobs)
* `flee_distance_far` (integer): Distance from the target that will make the mob run away
* `flee_distance_near` (integer): Distance from the target that counts as near and will make the mob run away faster
* `flee_speed_far` (decimal): Speed multiplier when the mob is avoiding the target and it's farther than 'flee_distance_near' blocks
* `flee_speed_near` (decimal): Speed multiplier when the mob is avoiding the target and it's within 'flee_distance_near' blocks

## item_disruption
* `chance` (decimal): Chance for the mob to make the player drop their held item when attacking
* `cooldown` (integer): Cooldown in ticks before the mob can use this ability again

## jump
* `can_jump` (boolean): If true, the mob can jump in place when its target is a few blocks above it

## leaders
* `leader` (boolean): If true, the mob is a leader and has enhanced abilities
* `charge_per_spawn` (decimal): How much the spawn reinforcements chance is reduced by each time a reinforcement is spawned

## open_doors
* `can_open_doors` (boolean): If true, the mob can open and pass through doors

## panic_on_fire
* `panic_on_fire` (boolean): If true, the mob will panic and try to find water when on fire. Mobs with Fire Resistance don't panic

## random_stroll
* `random_stroll_chance_multiplier` (decimal): Multiplies the chance for a mob to randomly stroll (lower values = higher chance)

## shielding
* `has_shield_been_given` (boolean): Internal flag to track if the mob has been given a shield
* `last_hurt_by_axe` (long): Tracks when the mob was last hurt by an axe (used for shield breaking cooldown)

## wetting_attacks
* `wetting_attacks` (boolean): If true, the mob wets the entities it hits, in melee and with projectiles. Being wet does nothing on its own, but other mods can use it (e.g. Insane's Survival Overhaul puts out fire)

# Phantom
[Back to Index](#index)

## grabbing_phantoms
* `grab_targets` (boolean): If true, the phantom grabs the entities it hits and carries them in the air until the grabbed entity hits it back (also with projectiles). Grabbed entities hang below the phantom (or sit on top if the 'Hang from below' config option is disabled), can't dismount and take no damage from the phantom while carried. Creative and spectator players are not grabbed. By default 75% of the phantoms can grab, rolled when they spawn
* `slow_falling_duration` (integer): Ticks of Slow Falling given to the entities hit and released by the phantom. 0 to disable

# Shulker
[Back to Index](#index)

## shulker_attack
* `base_attack_speed` (integer): The base attack speed of the shulker. Ticks to fire is calculated as 'base_attack_speed + (0~extra_attack_speed)'
* `extra_attack_speed` (integer): The extra attack speed of the shulker

## shulker_bullets
* `levitation_duration` (integer): The duration of levitation of the bullet in ticks
* `levitation_amplifier` (integer): The amplifier of levitation of the bullet. Note that 0 = I, 1 = II, and so on

# Skeleton
[Back to Index](#index)

## skeleton_flee_target
* `avoid_target` (boolean): If true, the skeleton will flee from its target
* `attack_when_avoiding` (boolean): If true, the skeleton will attack while fleeing
* `flee_distance_far` (integer): The distance within which the skeleton will flee from the target
* `flee_distance_near` (integer): The distance within which the skeleton will flee at higher speed
* `flee_speed_far` (decimal): The speed at which the skeleton will flee
* `flee_speed_near` (decimal): The speed at which the skeleton will flee when distance <= `flee_distance_near`

## skeleton_shoot
* `shooting_range` (integer): The range at which the skeleton can shoot
* `shooting_cooldown` (integer): Ticks before the skeleton can charge the bow again
* `bow_charge_ticks` (integer): Ticks required to fully charge the bow
* `strafe` (boolean): If true, the skeleton will strafe while shooting
* `inaccuracy` (decimal): The higher the value, the less accurate the skeleton is

# Slime
[Back to Index](#index)

## slime_jump_delay
* `jump_delay_min` (integer): Minimum ticks between slime jumps
* `jump_delay_max` (integer): Maximum ticks between slime jumps

# Snow Golem
[Back to Index](#index)

## snow_golems_freezing_snowballs
* `ticks` (integer): Duration of the freezing effect in ticks
* `stack` (boolean): If true, the freezing ticks can stack

## snow_golems_damaging_snowballs
* `damage` (decimal): The damage dealt by snow golem snowballs

# Villager
[Back to Index](#index)

## villager_attacking
* `fights_back_enemies` (boolean): If true, villagers will fight back monsters that attack them (has no effect on players, see `attack_below_reputation`)
* `attack_below_reputation` (integer): Villagers will attack players with reputation below this value
* `speed_multiplier` (decimal): Speed modifier applied to the villager when attacking

## villager_eat_to_heal
* `health_threshold` (decimal): The villager eats only when its health is below this percentage of max health
* `heal_multiplier` (decimal): Health healed by a meal is the food's nutrition multiplied by this value
* `meal_cooldown` (integer): Ticks between two meals
* `min_food_points_to_keep` (integer): The villager won't eat if that would bring the food points in its inventory below this value. Food points are what villagers use to breed (bread is worth 4, carrots, potatoes and beetroots 1)

## villager_golem_repair
Set on villagers:
* `repair_amount` (decimal): Health restored by a repair
* `repair_cooldown` (integer): Ticks between two repairs of the same villager
* `repair_radius` (integer): How many blocks away the villager looks for golems to repair

Set on golems:
* `health_threshold` (decimal): The golem is repaired only when its health is below this percentage of max health
* `repair_player_created` (boolean): If true, the golem is repaired even if built by a player
* `seeks_repair` (boolean): If true, the golem walks to the closest villager able to repair it when badly damaged and not fighting, and waits there
* `seek_health_threshold` (decimal): The golem looks for a villager only when its health is below this percentage of max health
* `seek_radius` (integer): How many blocks away the golem looks for a villager able to repair it
* `seek_speed` (decimal): Movement speed multiplier of the golem when walking to a villager
* `seek_retry_cooldown` (integer): Ticks the golem waits before looking for a villager again after giving up

Set on both villagers and golems:
* `enemy_check_radius` (integer): The golem is not repaired if an enemy is within this many blocks of the villager or of the golem, even if not visible

# Warden
[Back to Index](#index)

## warden_darkness_range
* `range` (integer): The range in which the warden applies the darkness effect. Vanilla is 20

## warden_listen_range
* `range` (integer): The distance at which vibrations reach the warden. Vanilla is 16

## warden_sonic_boom_range
* `range` (integer): The max distance from the target at which the warden can use the sonic boom. Vanilla is 15 horizontal and 20 vertical

# Witch
[Back to Index](#index)

## allied_monsters
* `allied_monsters` (boolean): If true, witches will throw potions at monsters to buff them

## dark_art
* `dark_arts` (boolean): If true, witches can perform dark arts rituals

## thirsty_witches
* `custom_drink_distance_safe` (decimal): When the witch is this many blocks away from the player, it can drink the potions in the 'Drinkable potions if targeting player' config option
* `healing_chance` (decimal): Chance for the witch to drink a healing potion when not at full health
* `healing_threshold` (decimal): Below this percentage of health, the witch will try to drink healing potions
* `strong_healing_threshold` (decimal): Below this percentage of health, the witch will drink strong healing potions instead of normal ones
* `water_breathing_chance` (decimal): Chance each tick for the witch to drink a water breathing potion when in water and its air meter is at half
* `fire_resistance_chance` (decimal): Chance each tick for the witch to drink a fire resistance potion when on fire
* `milk_chance` (decimal): Chance each tick for the witch to drink milk when it has a negative effect

## witch_potion_throwing
* `lingering_chance` (decimal): Chance for the potions thrown by the witch to be lingering
* `attack_cooldown` (integer): Speed at which witches throw potions (in ticks)
* `attack_range` (integer): Range at which witches throw potions
* `inaccuracy` (decimal): The higher the value, the less accurate the witch is
* `apprentice` (boolean): If true, the witch is an apprentice and throws random potions instead of in order, with a chance to throw wrong potions
* `use_slow_fall` (boolean): If true, witches will throw a potion of slow falling at their feet when falling for more than 8 blocks
* `invisibility_health_threshold` (decimal): When below this health percentage, witches will throw invisibility potions at their feet
