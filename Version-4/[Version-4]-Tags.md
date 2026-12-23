All these tags are under `enhancedai` namespace. Most of them are explained in the config file

# Blocks Tags
- `breakable_by_ravager`: Blocks the Ravager can break through to reach its target (leaves are already included)
- `miner_blacklist`: Blocks Miner Mobs cannot mine (or a whitelist instead, if the option is inverted)

## miner
- `miner/has_correct_tool`: Blocks that have a correct tool to mine them (by default the `minecraft:mineable/*` tags). With the `MATCHING_TOOL` tool requirement, Miner Mobs need the matching tool for these blocks, while blocks not in this tag (e.g. glass, wool) can be mined with any tool

# Damage Types Tags
- `doesnt_trigger_bite`: Damage types that don't trigger Biting Mobs' counter-bite

# Entity Types Tags
## animal
- `animal/can_ignore_food_temptation`: Animals that have their food temptation goal removed
- `animal/can_panic`: Animals that panic when another animal of the same type is attacked
- `animal/stay_near_dismount`: Tamed animals that don't wander too far away from where the player dismounted them (Stay Near Dismount)

### scared_attack
- `animal/scared_attack/can_be_hostile`: Animals that can become hostile towards the player instead of fleeing
- `animal/scared_attack/can_be_neutral`: Animals that stay neutral until provoked (Scared Attack)
- `animal/scared_attack/can_be_scared_by_players`: Animals that get scared and flee when a player gets close

## blaze_attack
- `blaze_attack/change_attack`: Blazes affected by the fireball rate/amount changes

## config
- `config/can_attack_iron_golem`: Custom Targeting tag to make certain mobs attack Iron Golems
- `config/can_attack_villagers`: Custom Targeting tag to make certain mobs attack Villagers
- `config/hostile_horses`: Skeleton and Zombie Horses. Not used by default anymore (since 4.3.2.0 horses are no longer hostile towards players); add a `custom_hostile` entry with `#enhancedai:config/hostile_horses` as `attacker` to make them hostile again

## creeper
- `creeper/can_launch`: Creepers that can catch fire and launch themselves towards their target
- `creeper/change_swell`: Creepers affected by swell changes (ignore walls, walking fuse, breach, etc)
- `creeper/disable_falling_swelling`: Creepers that don't start swelling automatically when falling
- `creeper/tnt_like`: Creepers that ignite when damaged by an explosion, like TNT

## drowned
- `drowned/attack_during_day`: Drowned that can attack during the day instead of staying idle
- `drowned/change_swim_up`: Drowned with an improved swim-up goal, can leap out of water
- `drowned/sun_resistant`: Drowned immune to sunlight for a few seconds before starting to burn

## ghast
- `ghast/change_shoot`: Ghasts affected by the fireball shooting behavior changes

## illager
- `illager/better_shooting`: Pillagers (and other illagers) with improved aim and shooting range

## mobs
- `mobs/air_stealer`: Mobs that can steal air/breath from their target
- `mobs/blindness_range_multiplier`: Mobs whose follow range is actually reduced by the Blindness effect
- `mobs/can_climb`: Mobs that can climb ladders and similar blocks
- `mobs/can_disrupt_item`: Mobs (e.g. enderman) that make the player drop their held item
- `mobs/can_equip_fishing_rod`: Mobs that can equip and use a fishing rod to reel in their target
- `mobs/can_equip_pearl`: Mobs that can equip and use an ender pearl to teleport to their target
- `mobs/can_equip_shield`: Mobs that can equip and use a shield to negate damage
- `mobs/can_flee`: Mobs that can flee away from their target
- `mobs/can_jump_in_place`: Mobs that can jump in place if their target is above them
- `mobs/can_lunge`: Mobs that can lunge at their target when attacking in melee (Lunge at Target)
- `mobs/can_mine`: Mobs that can spawn with the ability to mine blocks to reach their target
- `mobs/can_open_doors`: Mobs given the ability to open doors
- `mobs/can_parkour`: Mobs that can leap over a few blocks (parkour) to overcome obstacles
- `mobs/can_patrol`: Mobs that move back towards their spawn point if they wander too far
- `mobs/can_run_from_explosions`: Mobs that run away from exploding creepers/TNT
- `mobs/can_sprint`: Mobs given the ability to move faster in multiple ways (climbing, swimming, etc)
- `mobs/drowning_targets`: Mobs that grab their target and drag it underwater to drown it
- `mobs/healed_by_snowballs`: Mobs that get healed when hit by a snowball
- `mobs/leaders`: "Leader" mobs with a high chance to call reinforcements, like vanilla zombies but better
- `mobs/melee_attacking`: Mobs whose melee attacks use the attack speed attribute instead of vanilla's system
- `mobs/panic_on_fire`: Mobs that panic when they catch fire (unless they have Fire Resistance)
- `mobs/random_stroll`: Mobs affected by the custom random stroll behavior
- `mobs/swim_speed_multiplier`: Mobs whose swimming speed is based on the swim speed attribute instead of movement speed
- `mobs/wetting_attacks`: Mobs that wet the entities they hit

### biting_mobs
- `mobs/biting_mobs/can_bite`: Mobs that can bite back whoever hits them with a non-weapon attack
- `mobs/biting_mobs/unaffected_by_bite`: Entities immune to Biting Mobs' counter-bite

### pick_up_and_throw
- `mobs/pick_up_and_throw/can_be_picked_up`: Mobs that can be picked up and thrown by other mobs
- `mobs/pick_up_and_throw/can_pick_up`: Mobs that can pick up and throw other mobs at their target

### riding
- `mobs/riding/can_be_mounted`: Mobs that can be ridden by other mobs
- `mobs/riding/can_mount`: Mobs that can look for and ride other mobs

### shockwave
- `mobs/shockwave/can_use`: Mobs that jump when falling, emitting a shockwave that damages nearby entities
- `mobs/shockwave/damage_invulnerable`: Entities immune to the damage from the falling shockwave

### targeting
- `mobs/targeting/alert_nearby`: Mobs that, when attacked, alert nearby mobs within range to target the attacker
- `mobs/targeting/allow_target_switch`: Mobs allowed to switch target when hurt (e.g. creepers normally can't)
- `mobs/targeting/apply_xray`: Mobs given a bonus range to see their target even through walls
- `mobs/targeting/better_hurt_by`: Mobs that actually switch target when attacked, instead of ignoring the attacker
- `mobs/targeting/better_nearby_targeting`: Mobs whose vanilla nearby-targeting goal is replaced with a more configurable one
- `mobs/targeting/follow_range_override`: Mobs whose follow range attribute gets overridden
- `mobs/targeting/visited_nodes_multiplier`: Mobs with an increased max visited nodes multiplier, for better pathfinding

### teleport_anti_cheese
- `mobs/teleport_anti_cheese/can_use`: Mobs given an AI that teleports an unreachable target close to them
- `mobs/teleport_anti_cheese/cant_be_teleported`: Entities that can't be teleported by teleport anti-cheese

### teleport_to_target
- `mobs/teleport_to_target/can_be_teleported`: Mobs that can be teleported near their target by another mob
- `mobs/teleport_to_target/can_teleport`: Mobs that can teleport other mobs near their target

### throwing_web
- `mobs/throwing_web/can_throw_webs`: Mobs that can throw webs at their target to slow them down
- `mobs/throwing_web/poisonous_webs`: Mobs whose thrown webs poison whoever they hit, like a cave spider

### vehicle_anti_cheese
- `mobs/vehicle_anti_cheese/break_vehicle`: Mobs given an AI to break vehicles to prevent the player from escaping
- `mobs/vehicle_anti_cheese/prevent_riding`: Mobs prevented from mounting vehicles in the `valid_vehicles` tag
- `mobs/vehicle_anti_cheese/valid_vehicles`: Vehicles considered valid for anti-cheese purposes (mounting or breaking)

## phantom
- `phantom/grab_targets`: Phantoms that grab the entities they hit and carry them in the air (Grabbing Phantoms)

## shulker
- `shulker/apply_armor_modifiers`: Shulkers given a variable armor bonus based on their shell state

## skeleton
- `skeleton/better_shooting`: Skeletons with more precise aim and longer shooting range
- `skeleton/can_flee`: Skeletons that try to keep their distance from their target

## slime
- `slime/jump_rate`: Slimes whose jump delay is modified by this feature
- `slime/magma_cube_surf_speed`: Magma cubes whose swim speed in lava is increased
- `slime/spawn_size`: Slimes whose spawn size is modified by this feature

## snow_golem
- `snow_golem/damaging_snowballs`: Snow golems whose snowballs deal damage
- `snow_golem/freezing_snowballs`: Snow golems whose snowballs freeze the entities they hit

## villager
- `villager/alert_protectors`: Villagers that, when panicking, alert their protectors within range
- `villager/can_attack`: Villagers given the ability to fight back (base damage 4)
- `villager/can_repair_golems`: Villagers that can repair golems, if their profession is in the `can_repair_golems` villager profession tag. Only works with entities that extend vanilla Villagers
- `villager/eats_to_heal`: Villagers that eat food from their inventory to heal when wounded. Only works with entities that extend vanilla Villagers
- `villager/protectors`: Mobs considered villagers' "protectors", alerted and made to target the hostile
- `villager/repairable_golems`: Golems that can be repaired by villagers

## witch
- `witch/better_potion_throwing`: Witches that throw potions farther, faster and with more potion variety
- `witch/can_perform_dark_arts`: Mobs (usually witches) that can summon villagers and strike them with lightning
- `witch/thirsty`: Witches that drink their own potions more often

### allied_monsters
- `witch/allied_monsters/can_target_monsters`: Witches that can pick monsters as targets to throw beneficial potions at
- `witch/allied_monsters/eligible_targets`: Monsters that can be picked as targets by allied witches

## Root Level
- `all_mobs`: Grouping tag for almost all mobs, used by the MPR data pack for the depth-based max health/X-Ray range bonus
- `iron_golems`: Grouping tag for Iron Golems, used by the MPR data pack for damage/push resistance
- `overworld_skeletons`: Grouping tag for skeleton/stray/bogged, used by the MPR data pack for shooting inaccuracy and random equipment
- `overworld_zombies`: Grouping tag for zombie/drowned/giant/husk/zombie villager, used by the MPR data pack for random equipment
- `skeletons`: Grouping tag for all skeletons (overworld + wither skeleton), used by the MPR data pack to scale them down
- `slow_passive_healing`: Tag (currently just wolves) whose members slowly regenerate health over time via the MPR data pack
- `snow_golems`: Grouping tag for Snow Golems, used by the MPR data pack for an armor bonus
- `wolves`: Grouping tag for wolves (including other mods' variants), used by the MPR data pack for a movement speed bonus
- `zombies`: Grouping tag for all zombies (overworld + zombified piglin), used by the MPR data pack to scale them down and let them mine in caves

# Items Tags
- `valid_fisher_rods`: Fishing rods considered valid for automatic equipping by fisher mobs
- `villager/healing_food`: Food villagers can eat to heal (by default bread, carrot, potato and beetroot)

# Villager Professions Tags
- `can_repair_golems`: Professions that can repair golems (by default armorer, toolsmith and weaponsmith)

# MPR Integration Data Pack Tags
These tags exist only if Mobs Properties Randomness is installed, as they're defined in Enhanced AI's integrated data pack (not in the core mod), and are used to apply the [Data Pack](%5BVersion-4%5D-Other#data-pack) bonuses.
- `speed_bonus`: Mobs that get the movement/swim speed bonus (and its outside/not-full-moon penalty)
- `spiders`: Used for the fall damage resistance and movement speed nerf given to spiders
- `sea_creatures`: Used for the random scale (size) applied to sea creatures
- `small_animals`: Used for the attack damage nerf applied to small animals
