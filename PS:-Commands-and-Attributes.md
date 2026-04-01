# Commands and Attributes

Peak Stamina provides a set of commands and attributes to help server admins and developers manage player stats, debug mod interactions, and fine tune the gameplay experience during the playthrough.

## Commands

All commands follow the base syntax `/stamina <command>`.

* `/stamina get`: Displays your current stamina, maximum stamina, and any active multipliers affecting your recovery or usage.
* `/stamina set <amount>`: Instantly sets your current stamina to a specific value.
* `/stamina attr <attribute> <value>`: Modifies a personal stamina attribute for the player.
* `/stamina debug`: Provides a comprehensive technical readout in the chat, including active penalties (Weight, Fatigue, Hunger), NBT tracking status for universal penalties, and current attribute modifiers.
* `/stamina reload`: Instantly refreshes all weight caches, tag caches, and NBT configs without needing to restart the server.

---

## Player Attributes

Attributes allow you to modify how the stamina system behaves for individual players. These can be used in commands, through external mods (like Origins or skill trees), or via command blocks.

#### Capacity and Recovery

* `peak_stamina:max_stamina`: The base maximum stamina capacity.
* `peak_stamina:current_stamina`: Directly tracks or modifies the player's current stamina level.
* `peak_stamina:stamina_regen`: The base speed at which stamina recovers per tick.
* `peak_stamina:regen_delay_multiplier`: Multiplies the delay (ticks) before stamina begins to recover after an action.
* `peak_stamina:stamina_action_recovery`: Multiplies the amount of stamina restored during specific actions (if configured with negative costs).

#### Action and Movement Costs

>Each of these attributes multiplies the base cost defined in the config for that specific action.

* `peak_stamina:stamina_usage`: A global multiplier for all stamina-draining actions.
* `peak_stamina:jump_cost_multiplier`
* `peak_stamina:sprint_cost_multiplier`
* `peak_stamina:attack_cost_multiplier`
* `peak_stamina:missed_attack_cost_multiplier`
* `peak_stamina:shield_block_cost_multiplier`
* `peak_stamina:item_cost_multiplier`
* `peak_stamina:block_break_cost_multiplier`
* `peak_stamina:block_place_cost_multiplier`
* `peak_stamina:swim_cost_multiplier`
* `peak_stamina:climb_cost_multiplier`
* `peak_stamina:elytra_cost_multiplier`

#### Movement Speed

* `peak_stamina:sprint_speed`: Modifies the player's movement speed specifically while out of stamina and sprinting.
* `peak_stamina:slow_climb_speed`: Modifies the movement speed while performing a "Slow Climb" (holding Shift on ladders).

#### Penalties and Fatigue

* `peak_stamina:penalty_amount_multiplier`: Multiplies the total impact of all active penalties on max stamina.
* `peak_stamina:penalty_gain_multiplier`: Increases or decreases how fast penalties like Fatigue accumulate.
* `peak_stamina:penalty_decay_multiplier`: Controls how quickly penalties heal once conditions improve.
* `peak_stamina:exhaustion_duration_multiplier`: Multiplies the length of time a player remains in the "Exhausted" state.

#### Weight System

* `peak_stamina:weight_limit`: Adjusts the player's carry capacity. Each point adds +0.5 to the threshold and +1.0 to the limit.
* `peak_stamina:current_weight`: Tracks or forces the current calculated weight of the player's inventory.
* `peak_stamina:weight_calculation_multiplier`: Multiplies the calculated weight of every item in the inventory.

#### Bonus Stamina

* `peak_stamina:bonus_stamina_capacity`: Sets the maximum amount of Bonus Stamina (gold bar) a player can hold.
* `peak_stamina:bonus_stamina_decay_rate`: How quickly Bonus Stamina is lost over time.
* `peak_stamina:bonus_stamina_decay_delay`: The delay (in ticks) before Bonus Stamina starts to decay.
* `peak_stamina:excess_conversion_multiplier`: Multiplies the amount of overflow stamina converted into Bonus Stamina (e.g., from eating while full).

---

### Navigation

* [[PS: HUD and Visuals]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[PS: Experimental Features]] (Next Section)

---