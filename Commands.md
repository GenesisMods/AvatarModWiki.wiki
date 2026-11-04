# Avatar Commands

All commands use the `/avatar` root. Running `/avatar` without arguments displays an options message.

Unless noted otherwise, these commands have no explicit permission-level requirement. An optional `[target]` defaults to the command executor, so the command must be run by a player when the target is omitted; the target must be an online player.

## Element Commands

### Activate an Element

Sets a player's active bending element.

`/avatar activate <element> [target]`

- `<element>`: `air`, `water`, `earth`, or `fire`
- `[target]` (optional): Player to update; defaults to the executor.

### Grant or Take Element Access

`/avatar grant element <element> [target]`

`/avatar take element <element> [target]`

Grants or removes access to the selected element. `<element>` is `air`, `water`, `earth`, or `fire`.

## Skill Commands

### Grant or Take a Skill

`/avatar grant skill <skill> [target [nbt]]`

`/avatar take skill <skill> [target [nbt]]`

Grants or removes access to a registered skill. The optional compound `<nbt>` argument is available only after `<target>` and updates the matching named skill trait as well as granting or taking the skill.

The current registered `<skill>` literals are:

`air_gust`, `air_dash`, `air_pull`, `air_swipe`, `air_sphere`, `air_scooter`, `earth_control`, `earth_toss`, `earth_block`, `earth_wall`, `earth_smash`, `earth_step`, `earth_shard_control`, `earth_shard_barrage`, `earth_shard_shot`, `fire_strike`, `fire_dash`, `fire_streams`, `blazing_rings`, `fire_blast`, `fire_deflect`, `water_arc`, `water_skate`, `water_shield`, `water_push`, `water_control`, `water_whip`, `ice_control`, `ice_barrage`, `ice_shard_shot`, `water_spout`, `octopus_form`, `water_dome`

### Trigger a Form or Skill

`/avatar trigger form <form> [target]`

Manually triggers the selected form for a player. `<form>` is one of `NULL`, `STRIKE`, `BLOCK`, `STEP`, `PUSH`, `PULL`, `LEFT`, `RIGHT`, `RAISE`, `LOWER`, `ROTATE`, `EXPAND`, `COMPRESS`, `SPLIT`, `COMBINE`, `ARC`, `SHAPE`, or `FOCUS`.

`/avatar trigger skill <state> <skill> [target]`

Manually starts, runs, or stops a registered skill. `<state>` is `start`, `run`, `stop`, or `idle`; `idle` is accepted but does not invoke a skill action. `<skill>` uses the registered literals listed above.

### Reset Skill Data

`/avatar reset skill <skill|all> [target]`

Resets data for the selected skill or, with `all`, all skills for a player. `<skill>` uses the registered literals listed above.

## Master Commands

### Master an Element

`/avatar master <element> [target]`

Unlocks all skills belonging to the selected element. `<element>` is `air`, `water`, `earth`, or `fire`.

### Master or Unmaster Everything

`/avatar master all [target]`

`/avatar master none [target]`

Grants access to all registered elements and skills with `all`, or removes access to all of them with `none`.

## Progression Commands

These commands require permission level 2 (operator).

### View or Change Element XP

`/avatar xp <element> [target]`

Shows the player's element level and XP.

`/avatar xp <element> add <amount> [target]`

Adds element XP; a negative integer removes XP. `<element>` is `air`, `water`, `earth`, or `fire`.

### View or Change Skill XP

`/avatar xp skill <skill> [target]`

Shows the player's skill level and XP.

`/avatar xp skill <skill> add <amount> [target]`

Adds a positive integer amount of skill XP, which can level up the skill and award element XP.

### Reset Skills to Starters

`/avatar skills reset_to_starter <element> [target]`

Locks the selected element's skills except for its starter skills.

### Reset Quest Progress

`/avatar quests reset [target]`

Clears the player's quest progress, completed quests, and cooldowns.

## Chi Commands

These commands require permission level 2 (operator). They require a target with an element and display chi as available/total/maximum.

`/avatar chi [target]`

Shows the player's chi amounts and available bonus.

`/avatar chi spend <amount> [target]`

Spends the specified non-negative amount of chi if enough is available.

`/avatar chi bonus <amount> [target]`

Adds the specified non-negative amount of available bonus chi.

`/avatar chi reset [target]`

Refills total chi and clears available bonus chi.

## Avatar Cycle Commands

These commands require permission level 2 (operator).

### View Cycle Status

`/avatar cycle info`

Shows the current Avatar (if any), the cycle's element, and Avatar history.

### Advance the Cycle

`/avatar cycle next [target]`

- `[target]` (optional): Choose the player who becomes the next Avatar. The player must have chosen an initial element. If omitted, the cycle selects its next Avatar automatically.
- Skips the current Avatar and advances the cycle.

### Clear the Cycle

`/avatar cycle clear`

Clears the saved Avatar cycle data.
