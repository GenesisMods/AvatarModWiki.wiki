After starting a new or joining an existing minecraft world, using the bending toggle keybind will trigger the bending selection gui.
By selecting one of the 4 elemental nation symbols you will be given the element of that nation, alternatively an option cycling between all 4 nations is provided to randomise your element.

Pressing the keybind again will now toggle bending mode on and off, enabling and disabling the HUD in the process

NOTES:
- By default, the bending toggle keybind is set to . 


I'll need to explore the bending element skills folder to create a comprehensive tutorial. Let me gather the necessary information from the repository.Now I need to get more detailed information about all the skills. Let me search for all skill files in each element folder.Now let me fetch the actual skill files to extract the BendingForm paths used by each skill:Now I have all the information needed to create a comprehensive Markdown tutorial. Let me compile it:

# 🔥 Avatar: The Last Airbender Mod - Bending Skills Quick Guide

A comprehensive tutorial for executing all Bending Skills from the **Avatar: The Last Airbender** inspired Minecraft NeoForge 1.21.1 mod.

---

## 📖 How to Use This Guide

Each skill below shows:
- **Skill Name**: The official skill name
- **Element**: The bending element (Fire, Water, Earth, Air)
- **Description**: What the skill does
- **Bending Form**: The primary form path required to execute
- **Key Binding**: The default keyboard/mouse key

To execute a skill, **hold or press** the corresponding Bending Form key while playing as a Bender with the required element.

---

## 🔑 Default Key Bindings Reference

| Bending Form | Default Key | Notes |
|---|---|---|
| **STRIKE** | `Left Mouse Click` | Primary offensive form |
| **BLOCK** | `Right Mouse Click` | Defensive form |
| **PUSH** | `W` | Forward directional form |
| **PULL** | `S` | Backward directional form |
| **LEFT** | `A` | Left directional form |
| **RIGHT** | `D` | Right directional form |
| **RAISE** | `F` | Upward directional form |
| **LOWER** | `G` | Downward directional form |
| **ROTATE** | `R` | Rotation form |
| **EXPAND** | `X` | Expansion form |
| **COMPRESS** | `C` | Compression form |
| **SPLIT** | `V` | Split form |
| **COMBINE** | `B` | Combine form |
| **ARC** | `Left Ctrl` | Arc trajectory form |
| **SHAPE** | `Left Alt` | Shape manipulation form |
| **STEP** | Various | Dash/step with directional keys (W/A/S/D/Space) |

---

## 🔥 FIREBENDING SKILLS

### Fire Strike
**Description**: Launch a curved fireball projectile that deals damage and ignites enemies.
- **Form Path**: `STRIKE` → Press or hold **Left Mouse Click**
- **Type**: Offensive Projectile

### Fire Blast
**Description**: Fire a larger, more powerful blast that travels with gravity. Perfect for mid-range combat.
- **Form Path**: `COMPRESS` → Press or hold **C**
- **Type**: Heavy Projectile (travels with gravity)

### Flame Stream
**Description**: Continuously shoot fire projectiles for rapid succession attacks. Requires holding the keys.
- **Form Path**: `EXPAND` + `BLOCK` → Press **X** then **Right Mouse Click**
- **Type**: Rapid-Fire Offensive

### Blazing Rings
**Description**: Create orbiting rings of fire around the caster that rotate and deal continuous damage.
- **Form Path**: `ROTATE` → Press or hold **R**
- **Type**: Area Control

### Flame Step
**Description**: Perform a dashing maneuver in any direction, surrounded by protective flames that nullify fall damage.
- **Form Path**: `STEP` → Press **F** (or assigned RAISE key), then move with **W/A/S/D** or **Space**
- **Type**: Movement/Utility (Dash with immunity frames)

---

## 💧 WATERBENDING SKILLS

### Water Strike / Water Arc
**Description**: Launch a curved water projectile. Requires an active Water Ring or water source nearby.
- **Form Path**: `STRIKE` → Press or hold **Left Mouse Click**
- **Type**: Offensive Projectile (Consumes water source)
- **Prerequisite**: Must have a Water Ring active (use EXPAND first)

### Water Ring
**Description**: Create a consumable ring of water around yourself. This source fuels other water skills.
- **Form Path**: `EXPAND` → Press or hold **X**
- **Type**: Utility/Source Creation
- **Notes**: Can be toggled with `COMPRESS` (**C**) to dismiss

### Water Shield
**Description**: Activate a protective water barrier around you that blocks incoming damage.
- **Form Path**: `BLOCK` → Press or hold **Right Mouse Click**
- **Type**: Defensive (Requires active Water Ring)

### Water Step
**Description**: Dash in any direction on water or land, wrapped in protective water.
- **Form Path**: `STEP` → Move with **W/A/S/D** or **Space**
- **Type**: Movement/Utility

---

## 🌍 EARTHBENDING SKILLS

### Earth Block
**Description**: Raise earth blocks from the ground to form a defensive structure. Can hold up to 3 blocks at once.
- **Form Path**: `BLOCK` → Press or hold **Right Mouse Click**
- **Type**: Defensive Structure
- **Notes**: Must be on or near solid ground to use

### Earth Wall
**Description**: Create a 3×3 grid wall of earth blocks for large-scale defense.
- **Form Path**: `RAISE` → Press or hold **F**
- **Type**: Large Defensive Structure

### Earth Smash
**Description**: Perform a ground slam that creates an expanding shockwave of earth blocks in all directions.
- **Form Path**: `EXPAND` → Press or hold **X**
- **Type**: Area Control/Offensive

### Earth Toss
**Description**: Propel held earth blocks at enemies at high speed.
- **Form Path**: `STRIKE` → Press or hold **Left Mouse Click** (while holding blocks)
- **Type**: Offensive Projectile
- **Notes**: Requires Earth Blocks to be in your selection first

### Earth Step
**Description**: Dash in any direction surrounded by earth particles.
- **Form Path**: `STEP` → Move with **W/A/S/D** or **Space**
- **Type**: Movement/Utility

---

## 🌬️ AIRBENDING SKILLS

### Air Gust
**Description**: Release a concentrated blast of air that damages and pushes enemies back.
- **Form Path**: `STRIKE` → Press or hold **Left Mouse Click**
- **Type**: Offensive Projectile

### Air Swipe
**Description**: Perform a cutting slash of compressed air with high knockback.
- **Form Path**: `COMPRESS` → Press or hold **C**
- **Type**: Offensive Projectile (High knockback)

### Air Pull
**Description**: Fire a directional air projectile that draws enemies toward you.
- **Form Path**: `PULL` → Press or hold **S**
- **Type**: Offensive/Crowd Control

### Air Step
**Description**: Dash in any direction wrapped in protective air currents that prevent fall damage.
- **Form Path**: `STEP` → Move with **W/A/S/D** or **Space**
- **Type**: Movement/Utility

---

## ⚙️ Advanced: Dash Movement (STEP Skills)

All elements have a **STEP** skill for dashing movement. After pressing the STEP key, you can move in different directions:

| Direction | Key | Result |
|---|---|---|
| Forward | **W** | Dash forward in your looking direction |
| Backward | **S** | Dash backward |
| Left | **A** | Dash left |
| Right | **D** | Dash right |
| Up | **Space** | Upward dash with extra height |
| Down | **G** (while mid-air) | Fall faster downward |

**All STEP skills grant immunity to fall damage for their duration!**

---

## 🎮 Quick Tips

1. **Becoming a Bender**: Press **Period (.)** to toggle bending and select your element
2. **Target Selection**: Press **Tab** to cycle through targets (for certain skills)
3. **Multiple Keys**: Some skills require chaining two form inputs in sequence
4. **Resources**: Water and Earth skills may require setting up resources first (Water Ring, held blocks)
5. **Cooldowns**: Most skills have cooldown periods—check mod settings for exact timings
6. **Damage Values**: Different skills scale differently; Fire > Damage, Water > Control, Earth > Defense, Air > Mobility

---

## 📚 Reference

For full implementation details, see the source code at:
- **Elements**: `com.amuzil.av3.bending.element.*`
- **Key Bindings**: `com.amuzil.av3.input.KeyBindings`

All skills are inspired by the **Avatar: The Last Airbender** TV series!
