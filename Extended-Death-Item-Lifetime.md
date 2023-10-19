Lenient Death has the option of extending a dead player's drop's lifetime from the default 5 minutes. This puts less 
pressure on players to recover their items.

This feature only applies to items dropped from dead players.

## Infinite Lifetime

Optionally, Lenient Death can make these drops have infinite lifetime instead of a time limit. However, this may lead to
performance issues after a very long time if players don't try to recover their drops. To help mitigate this, Lenient
Death will add a [tag](https://minecraft.wiki/w/Scoreboard#Tags) to item entities given infinite lifetime.

To remove all entities with an infinite lifetime: run the following command:

`/kill @e[type=item,tag=LENIENT_DEATH_INFINITE_LIFETIME,nbt={Age: -32768s}]`

## Configuration

#### `$.extendedDeathItemLifetime.enabled`

Whether an death drop's lifetime should be modified by Lenient Death.

- Options: `true`, `false`
- Default: `false`
- Commands:
    - `/ld config extendedDeathItemLifetime enabled` - Check if this feature is enabled
    - `/ld config extendedDeathItemLifetime enabled <true|false>` - Change if this feature is enabled

#### `$.extendedDeathItemLifetime.deathDropItemLifetimeSeconds`

How long should items dropped by a player's death last, in seconds?

Ignored if [deathDropItemsNeverDespawn](#extendeddeathitemlifetimedeathdropitemsneverdespawn) is `true`.

Helpful Values:

| Time       | Seconds | Notes                  |
|------------|---------|------------------------|
| 3 minutes  | 180     | Less time than Vanilla |
| 5 minutes  | 300     | Equal to Vanilla       |
| 10 minutes | 600     |                        |
| 15 minutes | 900     |                        |
| 30 minutes | 1800    | Maximum Possible Value |

- Options: `[0, 1800]`
- Default: `900` (15 minutes)
- Commands:
    - `/ld config extendedDeathItemLifetime deathDropItemLifetimeSeconds` - Check the current lifetime of dropped items
    - `/ld config extendedDeathItemLifetime deathDropItemLifetimeSeconds <new lifetime>` - Change the lifetime of death
      drop items

#### `$.extendedDeathItemLifetime.deathDropItemsNeverDespawn`

Should death drop items never despawn?

Overrides [deathDropItemLifetimeSeconds](#extendeddeathitemlifetimedeathdropitemlifetimeseconds).

- Options: `true`, `false`
- Default: `false`
- Commands:
    - `/ld config extendedDeathItemLifetime deathDropItemsNeverDespawn` - Check if dropped items are given infinite 
                                                                          lifetime
    - `/ld config extendedDeathItemLifetime deathDropItemsNeverDespawn <true|false>` - Change if dropped items are given
                                                                                       infinite lifetime