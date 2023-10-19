Lenient Death adds a feature where, when a player dies, their items are given a glow through walls. This glow only
shows to the player who died, but can be configured to show to everyone or their
[team](https://minecraft.wiki/w/Scoreboard#Teams).

It is recommended for players to increase their 'Entity View Distance' in their graphics settings, in order for items
to be rendered through further caves.

## Images

![An example of the item glow showing up at a distance](https://i.imgur.com/0QjECLl.png)
![An example of the item glow up close](https://i.imgur.com/Ps0mbnO.png)

## Colour

As an death item's age increases, the colour will gradually change towards red as it gets closer to despawn. The colours
for various ages are:

| Colour       | Time until despawn | Time (ticks) | Notes                                     |
|--------------|--------------------|--------------|-------------------------------------------|
| Pink         | ∞ (never expires)  | ∞            | Requires [[Extended Death Item Lifetime]] |
| Blue         | (∞, 5min)          | (∞, 6000)    | Requires [[Extended Death Item Lifetime]] |
| Green        | [5 min, 3 min)     | [6000, 3600) |                                           |
| Yellow       | [3 min, 2 min)     | [3600, 2400) |                                           |
| Orange       | [2 min, 1 min)     | [2400, 1200) |                                           |
| Red          | [1 min, 30 sec)    | [1200, 600)  |                                           |
| Flashing Red | [30 sec, despawn]  | [600, 0]     |                                           |

## Configuration

#### `$.droppedItemGlow.enabled`

Whether, when a player dies, a glowing outline is added to items that they dropped.

- Options: `true`, `false`
- Default: `true`
- Commands:
    - `/ld config droppedItemGlow enabled` - Check whether dropped item glows are enabled.
    - `/ld config droppedItemGlow enabled <true|false>` - Enable or Disable dropped item glows.

#### `$.droppedItemGlow.glowVisibility`

When a glowing outline is added to a death drop item, who should it be shown to?

- Options: 
  - `dead_player` - Only to the player who died. 
  - `dead_player_and_team` - The player who died, and anyone on the same [team](https://minecraft.wiki/w/Scoreboard#Teams). 
                             See also [noTeamIsValidTeam](#droppedItemGlownoTeamIsValidTeam).
  - `everyone` - Show to everyone online.
- Default: `dead_player_and_team`
- Commands:
  - `/ld config droppedItemGlow glowVisibility` - Check who item glows are shown to.
  - `/ld config droppedItemGlow glowVisibility <dead_player|dead_player_and_team|everyone>` - Change who item glows are shown to.

#### `$.droppedItemGlow.noTeamIsValidTeam`

Only applies if [glowVisibility](#droppeditemglowglowvisibility) is set to `dead_player_and_team`. If a player isn't on
a team and dies, should we show the outline to everyone who isn't on a team? Otherwise, the outline is only shown to the
dead player.

- Options: `true`, `false`
- Default: `true`
- Commands:
    - `/ld config droppedItemGlow noTeamIsValidTeam` - Check whether a lack is team is counted as a team.
    - `/ld config droppedItemGlow noTeamIsValidTeam <true|false>` - Change whether a lack is team is counted as a team.
