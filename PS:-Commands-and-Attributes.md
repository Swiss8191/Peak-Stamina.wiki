# Commands and Attributes

Peak Stamina provides a robust set of commands and attributes to help server admins and developers manage player stats, debug mod interactions, and fine-tune the gameplay experience in real-time.

## Commands

All commands follow the base syntax `/stamina <command>`.

* `/stamina get`: Displays your current stamina, maximum stamina, and any active multipliers affecting your recovery or usage.
* `/stamina set <amount>`: Instantly sets your current stamina to a specific value.
* `/stamina attr <attribute> <value>`: Modifies a personal stamina attribute for the player. (See the list below for valid attributes.)
* `/stamina debug`: Provides a comprehensive technical readout in the chat, including active penalties (Weight, Fatigue, Hunger), NBT tracking status for universal penalties, and current attribute modifiers.

---

## Player Attributes

Attributes allow you to modify how the stamina system behaves for individual players. These can be used in commands, through external mods (like origins or skill trees), or via command blocks.

### Capacity and Recovery
* `peak_stamina:max_stamina`: The base maximum stamina capacity.
* `peak_stamina:stamina_regen`: The base speed at which stamina recovers per tick.
* `peak_stamina:regen_delay_multiplier`: Multiplies the delay (ticks) before stamina begins to recover after an action.
* `peak_stamina:stamina_action_recovery`: Multiplies the amount of stamina restored during specific actions (if configured with negative costs).

### Action Costs
Each of these attributes multiplies the base cost defined in the config for that specific action:
* `peak_stamina:jump_cost_multiplier`
* `peak_stamina:sprint_cost_multiplier`
* `peak_stamina:attack_cost_multiplier`
* `peak_stamina:missed_attack_cost_multiplier`
* `peak_stamina:block_break_cost_multiplier`
* `peak_stamina:block_place_cost_multiplier`
* `peak_stamina:swim_cost_multiplier`
* `peak_stamina:climb_cost_multiplier`
* `peak_stamina:elytra_cost_multiplier`

### Penalties and Weight
* `peak_stamina:penalty_amount_multiplier`: Multiplies the total impact of all active penalties.
* `peak_stamina:penalty_gain_multiplier`: Increases or decreases how fast penalties like Fatigue accumulate.
* `peak_stamina:penalty_decay_multiplier`: Controls how quickly penalties heal once conditions improve.
* `peak_stamina:weight_limit`: Adjusts the player's carry capacity. Each point adds +0.5 to the threshold and +1.0 to the limit.
* `peak_stamina:weight_calculation_multiplier`: Multiplies the calculated weight of every item in the inventory.

### Bonus Stamina
* `peak_stamina:bonus_stamina_capacity`: Sets the maximum amount of Bonus Stamina (gold bar) a player can hold.
* `peak_stamina:bonus_stamina_decay_rate`: How quickly Bonus Stamina is lost over time.
* `peak_stamina:excess_conversion_multiplier`: Multiplies the amount of overflow stamina converted into Bonus Stamina when eating food.

***

### Navigation
* [[PS: HUD and Visuals]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[PS: Experimental Features]] (Next Section)