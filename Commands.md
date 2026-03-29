```markdown
# ⚡ Avatar Commands Reference

All commands use the base: `/avatar`

## 📋 Quick Help

Type `/avatar` with no arguments to see available options:
- `activate` - Set active bending element
- `grant` - Give player access to element or skill
- `take` - Remove player access to element or skill
- `trigger` - Manually execute forms or skills
- `reset` - Reset skill data
- `master` - Learn all skills for an element

---

## 🔥 Element Commands

### Activate Element
**Changes the player's active bending element.**

```
/avatar activate <element> [target]
```

**Parameters:**
- `<element>`: `fire`, `water`, `earth`, `air`
- `[target]` (optional): Target player (defaults to self if omitted)

**Example:**
```
/avatar activate fire
/avatar activate water @s
```

**Result:** Sets the player's active bending element and syncs to client.

---

### Grant Element
**Gives a player access to a bending element.**

```
/avatar grant element <element> [target]
```

**Parameters:**
- `<element>`: `fire`, `water`, `earth`, `air`
- `[target]` (optional): Target player

**Example:**
```
/avatar grant element fire
/avatar grant element earth @p
```

**Result:** "Granted the power of FIRE. May the element of fire protect you."

---

### Take Element
**Removes a player's access to a bending element.**

```
/avatar take element <element> [target]
```

**Parameters:**
- `<element>`: `fire`, `water`, `earth`, `air`
- `[target]` (optional): Target player

**Example:**
```
/avatar take element water
/avatar take element air @a[team=prisoners]
```

**Result:** "Taken WATER away."

---

### Master Element
**Grants all skills for a specific element.**

```
/avatar master <element> [target]
```

**Parameters:**
- `<element>`: `fire`, `water`, `earth`, `air`
- `[target]` (optional): Target player

**Example:**
```
/avatar master fire
/avatar master earth @p
```

**Result:** "Mastered the element of fire." (Unlocks all fire skills)

---

## 💥 Skill Commands

### Grant Skill
**Teaches a player a specific skill.**

```
/avatar grant skill <skill_name> [target]
```

**Example:**
```
/avatar grant skill fire_strike
/avatar grant skill water_ring @s
```

**Result:** "Learned fire_strike skill"

---

### Take Skill
**Removes a skill from a player.**

```
/avatar take skill <skill_name> [target]
```

**Example:**
```
/avatar take skill earth_smash @p
```

**Result:** "Forgot earth_smash skill"

---

### Trigger Skill (START)
**Activates a skill on demand.**

```
/avatar trigger skill start <skill_name> [target]
```

**States Available:** `start`, `run`, `stop`

**Example:**
```
/avatar trigger skill start fire_strike
/avatar trigger skill start water_shield @p
```

**Result:** Executes the skill immediately.

---

### Trigger Skill (RUN)
**Continues running a skill.**

```
/avatar trigger skill run <skill_name> [target]
```

**Example:**
```
/avatar trigger skill run flame_stream
```

---

### Trigger Skill (STOP)
**Stops a currently active skill.**

```
/avatar trigger skill stop <skill_name> [target]
```

**Example:**
```
/avatar trigger skill stop earth_wall @s
```

---

### Set Skill Trait
**Modifies specific attributes of a skill using NBT data.**

```
/avatar grant skill <skill_name> <target> <nbt_data>
```

**Example:**
```
/avatar grant skill fire_strike @p {name:"DAMAGE",value:5.0f}
```

**Result:** Updates skill trait and displays confirmation message.

---

### Reset Skill
**Resets skill data for a specific skill or all skills.**

```
/avatar reset skill <skill_name> [target]
/avatar reset skill all [target]
```

**Example:**
```
/avatar reset skill fire_strike
/avatar reset skill all @p
```

**Result:** "Resetting fire_strike skill" or "Resetting all skills"

---

## ⚡ Form Commands

### Trigger Form
**Manually executes a bending form.**

```
/avatar trigger form <form_name> [target]
```

**Available Forms:**
- `strike`, `block`, `push`, `pull`, `left`, `right`, `raise`, `lower`, `rotate`, `expand`, `compress`, `split`, `combine`, `arc`, `shape`, `step`

**Example:**
```
/avatar trigger form strike
/avatar trigger form block @s
```

**Result:** Executes the form input as if the player pressed the key.

---

## 🎯 Command Target Selectors

All commands support Minecraft's standard target selectors:

| Selector | Meaning |
|---|---|
| (none) | Executes on command sender |
| `@s` | Self (command executor) |
| `@p` | Nearest player |
| `@a` | All players |
| `@a[team=name]` | All players in specific team |
| `@r` | Random player |

**Example:**
```
/avatar master fire @a[team=firenation]
/avatar grant element water @a[distance=..5]
```

---

## 📝 Common Use Cases

### Setup New Bender
```
/avatar activate fire @p
/avatar master fire @p
```

### Remove Access
```
/avatar take element fire @p
/avatar take skill fire_strike @p
```

### Test Skill
```
/avatar grant skill earth_smash @s
/avatar trigger skill start earth_smash @s
```

### Team Administration
```
/avatar master water @a[team=waterbenders]
/avatar master earth @a[team=earthbenders]
```

---

## ⚠️ Permissions

These commands typically require **OP level 3+** or appropriate mod permissions to execute.
```