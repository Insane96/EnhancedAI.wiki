These are the NBT Tags used to store data in mobs (e.g. how much sun resistance left has a drowned). These should be read only unless stated otherwise. The NBT Data is stored under mod's namespace `enhancedai` in NeoForgeData; for example drowned's sun resistance left would be in: `{NeoForgeData:{enhancedai:{sun_resistant_drowned:{time: 123}}}}`

# Creeper
## Creeper Swell (`creeper_swell`)
* `angry_applied`: Boolean that is true when the angry creeper changes have already been applied to the creeper, so they're not applied again when it's reloaded
* `blow_up_on_death_guard`: Boolean that is true when the creeper has already exploded on death

# Drowned
## Better Drowned Swim Up (`better_drowned_swim_up`)
* `leap_push_ticks`: Ticks left during which the push of the leap towards the target keeps being applied

## Sun Resistant Drowned (`sun_resistant_drowned`)
* `time`: Ticks counting up until sun resistance wears off (when it reaches `ticks`). It counts up only while the drowned is out of water, during the day and can see the sky; while it's in water it instead counts back down (by 4 per tick), so re-entering water "recharges" part of its sun resistance
* `ticks`: This is the [`sun_resistant_drowned/ticks` data key](%5BVersion-4%5D-Data-Keys#sun_resistant_drowned) assigned to the drowned (the total amount of ticks it stays sun resistant for), also stored here since it's applied once per mob

# Mobs
## Item Disruption (`item_disruption`)
* `last_disruption`: Game time of the last disruption

## Shielding (`shielding`)
* `has_shield_been_given`: Boolean that is true when the mod has already tried to give a shield to a mob
* `last_hurt_by_axe`: Game time of the last time the mob was hurt by an axe (used for shield breaking cooldown)

## Fisher (`fisher`)
* `has_fishing_rod_been_given`: Boolean that is true when the mod has already tried to give a fishing rod to a mob

## Pearler (`pearler`)
* `has_ender_pearl_been_given`: Boolean that is true when the mod has already tried to give an ender pearl to a mob

## Riding (`riding`)
* `suffocation_while_riding`: Keeps track of suffocation damage while riding to dismount a mob is suffocating for too much time

## Targeting (`targeting`)
* `follow_ranges_processed`: Boolean that is true when the mod has already processed follow ranges changes on a mob
* `neutral`: Boolean that is true when the mob is neutral (no attack until provoked). This can be changed but requires a mob reload

## Spawning (`spawning`)
* `unaffected_by_features`: Boolean that if true, will prevent any feature from working on the mob

# Witch
## Dark Art (`dark_art`)
* `performing_dark_arts`: Boolean that is true when the witch is performing dark arts (duh)

## Witch Potion Throwing (`witch_potion_throwing`)
* `invisibility_cooldown`: Ticks counting down until the witch can throw an invisibility potion again
