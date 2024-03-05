While Lenient Death is installed, player's deaths are tracked, and allows admins to restore them using a command.

Version: 1.2.0+

## Images

![An example of the output of the restore command, showing a list of deaths and XP levels](https://i.imgur.com/ovhw3hi.png)

## Command

The default command for restoring deaths is `/ld deaths` - For example usages of the command, see the [command page](Command#restore-inventory-subcommand).

## Configuration

#### `$.restoreInventory.restoreExperience`

Whether to restore experience along with items when restoring or replacing a user's inventory.

- Options: `true`, `false`
- Default: `false`
- Commands:
  - `/ld config restoreInventory restoreExperience` - Check whether experience is also restored with items.
  - `/ld config restoreInventory restoreExperience <true|false>` - Change whether experience is also restored with items.

#### `$.restoreInventory.maxInventoriesSaved`

How many old inventories per-player to save before the oldest get pruned.

- Options: `[0, 25]`
- Default: `5`
- Commands:
  - `/ld config restoreInventory maxInventoriesSaved` - Check how many old inventories are saved.
  - `/ld config restoreInventory maxInventoriesSaved <new maximum>` - Change how many old inventories are saved.