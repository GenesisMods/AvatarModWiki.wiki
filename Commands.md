# Avatar Commands

All commands are executed with `/avatar`

Type `/avatar` with no arguments to see available options:
- `activate` - Set active bending element
- `grant` - Give player access to element or skill
- `take` - Remove player access to element or skill
- `trigger` - Manually execute forms or skills
- `reset` - Reset skill data
- `master` - Master an element or all elements
- `progression` - Manage progression
- `chi` - Manage chi
- `cycle` - Manage the Avatar cycle

---

## Switch Element Command

### Activate Element
**Changes the player's active bending element.**

`/avatar activate <element> [target]`

**Parameters:**
- `<element>`: air, water, earth, fire
- `[target]` (optional): Target player (defaults to self)

**Example:**
```
/avatar activate fire
```

## Master Commands

### Master All Elements and Skills
**Unlocks or locks every registered bending element and skill for a player.**

`/avatar master all [target]`

`/avatar master none [target]`

- `[target]` (optional): Target player; defaults to the command executor, so a player must run the command when omitted.
- `all` grants access to all elements and skills. `none` removes access to all elements and skills.

### Master One Element
`/avatar master <element> [target]`

- `<element>`: `air`, `water`, `earth`, or `fire`
- `[target]` (optional): Target player; defaults to the command executor.

## Progression Commands

These commands require permission level 2 (operator).

### Element XP
`/avatar xp <element> [target]`

Shows the player's element level and XP.

`/avatar xp <element> add <amount> [target]`

Adds element XP; a negative amount removes XP. `<element>` is `air`, `water`, `earth`, or `fire`.

### Skill XP
`/avatar xp skill <skill> [target]`

Shows the player's skill level and XP.

`/avatar xp skill <skill> add <amount> [target]`

Adds a positive amount of skill XP, which can level up the skill and award element XP.

### Reset Skills to Starter Skills
`/avatar skills reset_to_starter <element> [target]`

Locks every skill of the element except its starter skills. `<element>` is `air`, `water`, `earth`, or `fire`.

### Reset Quest Progress
`/avatar quests reset [target]`

Clears the player's quest progress, completed quests, and cooldowns.

## Chi Commands

These commands require permission level 2 (operator).

### Show Chi
`/avatar chi [target]`

Shows the player's available, total, and maximum chi, plus available bonus chi.

### Spend Chi
`/avatar chi spend <amount> [target]`

Spends the specified non-negative amount of chi if enough is available.

### Add Bonus Chi
`/avatar chi bonus <amount> [target]`

Adds the specified non-negative amount of available bonus chi.

### Reset Chi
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
