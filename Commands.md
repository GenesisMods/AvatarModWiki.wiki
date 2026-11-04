# Avatar Commands

All commands are executed with `/avatar`

## 📋 Quick Help

Type `/avatar` with no arguments to see available options:
- `activate` - Set active bending element
- `grant` - Give player access to element or skill
- `take` - Remove player access to element or skill
- `trigger` - Manually execute forms or skills
- `reset` - Reset skill data
- `master` - Master an element or all elements
- `cycle` - Inspect and manage the Avatar cycle

---

## Switch Element Commands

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
