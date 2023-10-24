Lenient Death has the option of enabling certain immunities, as well as recovering items after they drop to the void.
Currently, you can make items immune to fire, lava and cacti.

## Configuration

### Damage Type Tag

If these options are not specific enough, or a mod adds a new type, you can use the `lenientdeath:items_immune_to` tag
for the `damage_type` registry. Any damage types in this tag will not affect items (unless a mod directly deletes the item).

Example:

```json5
// in <datapack_root>/data/lenientdeath/tags/damage_type/items_immune_to.json
{
  "values": [
    "mekanism:radiation"
  ]
}
```

#### `$.itemResilience.allDeathItemsAreFireProof`

Whether any items dropped from death should be immune to fire.

- Options: `true`, `false`
- Default: `false`
- Commands:
    - `/ld config itemResilience allDeathItemsAreFireProof` - Check whether death items have fire immunity.
    - `/ld config itemResilience allDeathItemsAreFireProof <true|false>` - Change whether death items have fire immunity.

#### `$.itemResilience.allDeathItemsAreCactusProof`

Whether any items dropped from death should be immune to cacti.

- Options: `true`, `false`
- Default: `false`
- Commands:
    - `/ld config itemResilience allDeathItemsAreCactusProof` - Check whether death items have cactus immunity.
    - `/ld config itemResilience allDeathItemsAreCactusProof <true|false>` - Change whether death items have cactus immunity.

#### `$.itemResilience.allDeathItemsAreExplosionProof`

Whether any items dropped from death should be immune to explosions (nether beds, end crystals, tnt, creepers, etc).

- Options: `true`, `false`
- Default: `false`
- Commands:
    - `/ld config itemResilience allDeathItemsAreExplosionProof` - Check whether death items have explosion immunity.
    - `/ld config itemResilience allDeathItemsAreExplosionProof <true|false>` - Change whether death items have explosion 
                                                                                immunity.

## Void Recovery

Lenient Death allows for special handling when a player dies to the void. Their items can either be teleported to a last
known grounded location (normally the edge of an island), or forcefully kept within the inventory.

![A GIF of a player flying into the void, then having their items appear safely](https://i.imgur.com/Zxad4Ah.gif)

### Configuration

#### `$.itemResilience.voidRecovery.mode`

How a player's items should be handled when they die to the void.

- Options:
  - `disabled`: Do nothing to preserve items in the void.
  - `last_grounded_position`: Teleport the items to the player's last position where they were on the ground. Works across
    dimensions. Be careful of water streams!
  - `preserve`: Preserve all items in the player's inventory, regardless of the normal [settings](Preserve-Items-on-Death).
- Default: `last_grounded_position`
- Commands:
  - `/ld config itemResilience voidRecovery mode` - Check the current void recovery mode.
  - `/ld config itemResilience voidRecovery mode <disabled|last_grounded_position|preserve>` - Change the current void 
                                                                                               recovery mode.

#### `$.itemResilience.voidRecovery.announce`

If Lenient Death should send a chat message to players notifying where their items are. Only applies if `mode` is set to
`last_grounded_position`.

This option exists as players may not be aware of Lenient Death, or this feature existing; they probably won't look for
their items if they think it's lost to the void.

- Options: `true`, `false`
- Default: `true`
- Commands:
  - `/ld config itemResilience voidRecovery announce` - Check if a player gets notified where their items are.
  - `/ld config itemResilience voidRecovery announce <true|false>` - Change if a player gets notified where their items are.