Glidelytra comes with a basic config with a few options.
It is recommended to keep them at their default options for balance.

## 1. "firework_cooldown"

When True, fireworks items will have a cooldown when used.

## 2. "elytra_regeneration"

When True, The Elytra will regenerate durability while worn and not flying.

## 3. "allow_elytra_disable"

When true, the Elytra will be disabled for a few seconds if the wearer is hit with an explosion or arrow.

## 4. "firework_cooldown_base"

how many ticks the firework item use cooldown takes. 
This is a base value that the "Firework Cooldown Modifier" builds off of.

## 5. "firework_cooldown_modifier"

The number of ticks that is added to the "Firework Cooldown Base" for every flight duration the firework rocket has.
Note that this is still applied once with the flight duration one rocket, so the cooldown of the flight duration one rocket is "Firework Cooldown Base" + "Firework Cooldown Modifier"

## 6. "firework_boost_amplifier"

A number that determines how much boost the firework rocket gives per tick. By default, this is 1.5 in vanilla and 1.6 in Glidelytra.


## 7. "less_elytra_drag"

If True, the Elytra will have less drag.

## 8. "lighter_elytra"

If True, the Elytra will have less gravity applied to it. It is Recommended to have "Less Elytra Drag" enabled alongside this one.

## 9. "experimental_super_elytra_gravity"

If True, Overwrites "Lighter Elytra" and gives the Elytra lots of gravity. 
This Config Option is mostly just for fun because it feels pretty wacky.
Is Disabled by default.

## 10. "vanilla_elytra_durrability_behavior"

When enabled, the Elytra will lose durability like normal instead of using the custom system.

## 11. "boost_block_amplifier"

A Decimal Number representing how much boost the aerial accelerators give.

## 12. "give_fast_glide_effect"

If False, Aerial Accelerators will not apply the anti-drag effect after boosting a player. 

## 13. "boost_block_height_modifier"

If True, Aerial Accelerators will boost the player more if the boost ring is built at a higher y level.
