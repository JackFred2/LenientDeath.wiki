Lenient Death can send players the coordinates they died at, along with the dimension. This message looks like (in English):

`[LD] You died at -5, 120, -47, in minecraft:overworld.`

## Configuration

#### `$.deathCoordinates.sendToDeadPlayer`

Whether players should be sent the coordinates they died at.

- Options: `true`, `false`
- Default: `true`
- Commands:
  - `/ld config deathCoordinates sendToDeadPlayer` - Check if death coordinates are sent to the dead player.
  - `/ld config deathCoordinates sendToDeadPlayer <true|false>` - Change if death coordinates are sent to the dead player.

#### `$.deathCoordinates.sendToServerLog`

Whether a player's death coordinates should be sent to the server log / console.

- Options: `true`, `false`
- Default: `true`
- Commands:
  - `/ld config deathCoordinates sendToServerLog` - Check if death coordinates are sent to the server log / console.
  - `/ld config deathCoordinates sendToServerLog <true|false>` - Change if death coordinates are sent to the server log / console.

#### `$.deathCoordinates.sendToOtherAdmins`

Whether a player's death coordinates should be sent to other online admins.

- Options: `true`, `false`
- Default: `false`
- Commands:
  - `/ld config deathCoordinates sendToOtherAdmins` - Check if death coordinates are sent to other admins online.
  - `/ld config deathCoordinates sendToOtherAdmins <true|false>` - Change if death coordinates are sent to other admins online.