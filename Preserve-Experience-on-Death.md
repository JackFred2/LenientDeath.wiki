Lenient Death allows you to preserve some or all of your experience on death.

## Per-Player 

This feature can be used on a [[Per-Player]] basis, with either the users able to opt in/out or it being controlled
on the server-side (by admins or a permission). For more information, see it's specific page.

## Configuration

#### `$.preserveExperienceOnDeath.enabled`

Whether as a whole, experience should be preserved on death.

- Options:
    - `yes` - Enabled for everyone.
    - `per_player` - Enabled on a [[Per-Player]] basis.
    - `no` - Disabled for everyone.
- Default: `no`
- Commands:
    - `/ld config preserveExperienceOnDeath enabled` - Check if experience preservation is enabled.
    - `/ld config preserveExperienceOnDeath enabled <yes|per_player|no>` - Change if experience preservation is enabled.

#### `$.preserveExperienceOnDeath.preservedPercentage`

What percentage of a player's experience should be preserved on death?

- Options: `[0, 100]` as a percentage
- Default: `60`
- Commands:
  - `/ld config preserveExperienceOnDeath preservedPercentage` - Check the current preservation percentage.
  - `/ld config preserveExperienceOnDeath preservedPercentage <newPercentage>` - Change the preservation percentage.