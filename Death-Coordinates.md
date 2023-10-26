Lenient Death can send players the coordinates they died at, along with the dimension. This message looks like (in English):

`[LD] You died at -5, 120, -47, in minecraft:overworld.`

## Configuration

#### `$.deathCoordinates.enabled`

Whether players should be sent the coordinates they died at.

- Options: `true`, `false`
- Default: `true`
- Commands:
    - `/ld config deathCoordinatesenabled` - Check if death coordinate sending is enabled.
    - `/ld config deathCoordinatesenabled <true|false>` - Change if death coordinate sending is enabled.