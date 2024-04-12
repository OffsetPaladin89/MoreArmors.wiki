## Commands
Main Command: /morearmors

Alias: /ma

## Command Usages

### Give Armor Command
Description: Gives an armor piece to <player> with ID <armorID> for the slot <slot> with an amount [amount].

Permission: morearmors.give

``/morearmors give <player> armor <armorID> <slot> [amount]``
- Armor IDs:
  - titan
  - emerald (Takes amount)
  - experience
  - speedster
  - miner
  - nether
  - end
  - seagreed
  - destroyer (Takes amount)

### Give Material Command
Description: Gives (a) material(s) to <player> with ID <materialID> and amount [amount].

Permission: morearmors.give

``/morearmors give <player> material <materialID> [amount]``
- Material IDs:
  - compacted_blaze_rod
  - compacted_cobblestone
  - compacted_end_stone
  - compacted_eye_of_ender
  - compacted_soul_sand
  - compacted_sugar_cane
  - nether_crown
  - compacted_diamond
  - compacted_diamond_block
  - compacted_gold
  - compacted_gold_block
  - compacted_prismarine
  - compacted_iron
  - compacted_iron_block
  - compacted_redstone
  - machine_part
  - machine_core
  - energy_cell
  - star_dust
### Edit Armor Command
Description: Uses the item in the hand of a player <player> and edits the <editType> to [amount]. If [amount] is not defined, the item is reset to 0.

Permission: morearmors.edit

``/morearmors edit <player> <editType> [amount]``
- Edit Types:
  - emerald_count
  - kill_amount

### Info Command
Description: Provides info about the MoreArmors plugin.
Permission: N/A

``/morearmors info``

### Reload Command
Description: Loads config values into the game after a reload/restart.

Permission: morearmors.reload

``/morearmors reload``