# AttributeCrystal: Commands

All commands are **player-only** (they can't be run from the console). Commands marked **OP** require operator status.

## Overview

| Command | Description |
|---|---|
| `/rollattribute` | Roll your first attribute |
| `/crystal reroll` | Reroll your attribute |
| `/crystal withdraw [amount]` | Turn crystal levels into Attribute Crystal items |
| `/crystal level [n \| list]` | See your level, boosts, and other levels |
| `/crystal powers [ability1 \| ability2]` | Read your power descriptions |
| `/crystal colorname ...` | Change your chat name color |
| `/attributeability <1 \| 2>` | Activate a power |

---

## Attribute

### `/rollattribute`
Rolls your **first** attribute with the roll animation. The result is saved to your player data.

| Usage | Who | Effect |
|---|---|---|
| `/rollattribute` | Everyone | Roll and save the attribute |
| `/rollattribute nosave` | **OP** | Play the roll without saving the result (testing) |

### `/crystal reroll`  (standalone: `/attributereroll`)
Rerolls your attribute with the roll animation.

| Usage | Who | Effect |
|---|---|---|
| `/crystal reroll` | Everyone | Reroll and save the new attribute |
| `/crystal reroll nosave` | **OP** | Play the reroll without saving the result (testing) |

---

## Crystal levels

### `/crystal withdraw [amount]`  (standalone: `/withdraw`)
Converts crystal levels into **Attribute Crystal** items you can hold, trade or reuse.

- `amount` is an integer ≥ 1. It defaults to `1`.
- Tab-complete suggests `1` up to the number of levels you can still give up.
- It fails if your level would drop below the minimum (`-3`), with the message *"You only have X crystal level(s)."*
- On success your modifiers are recalculated right away and you get a summary of your new level.

```
/crystal withdraw        # withdraw 1 level
/crystal withdraw 3      # withdraw 3 levels
```

### `/crystal level [n | list]`
Shows your crystal level and the boosts each level gives.

| Usage | What it shows |
|---|---|
| `/crystal level` | Your level, the boosts you have now, and what the next level adds |
| `/crystal level <n>` | Boosts at level `n` (from `-3` to `5`), compared with your current level |
| `/crystal level list` | A table of all levels; your level is marked and rows are clickable |

If your data hasn't finished loading yet, the command asks you to try again in a moment.

#### Boost table

| Level | Max HP | Attack dmg | Entity reach | Block reach | Break speed |
|:---:|:---:|:---:|:---:|:---:|:---:|
| -3 | -6 | 0 | -0.5 | -0.75 | -0.18 |
| -2 | -4 | 0 | -0.5 | -0.5 | -0.12 |
| -1 | -2 | 0 | -0.25 | -0.25 | -0.06 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | +2 | +0.25 | +0.25 | +0.25 | +0.06 |
| 2 | +4 | +0.5 | +0.5 | +0.5 | +0.12 |
| 3 | +6 | +1 | +0.75 | +0.75 | +0.18 |
| 4 | +8 | +1.25 | +1 | +1 | +0.24 |
| 5 | +10 | +1.5 | +1.25 | +1.25 | +0.32 |

Level range: **-3 (min) to 5 (max)**. Max HP is in health points (2 HP = 1 heart).

---

## Powers

### `/crystal powers [ability1 | ability2]`  (standalone: `/powers`)
Prints the descriptions of your attribute's powers. It only displays information and does not activate anything.

| Usage | Effect |
|---|---|
| `/crystal powers` | General description of your attribute type |
| `/crystal powers ability1` | Description of power 1 |
| `/crystal powers ability2` | Description of power 2 |

### `/attributeability <1 | 2>`
Activates one of your powers (intended for keybinds and items).

| Usage | Requirement |
|---|---|
| `/attributeability 1` | You have an attribute and your data is loaded |
| `/attributeability 2` | Same as power 1, and power 2 must be unlocked |

- **Unlocking power 2:** you need at least **5 kills** with your current attribute type.
- Powers go through the cooldown system, so activation can fail while a power is on cooldown.
- Errors you may see: *"Your data is still loading"*, *"You don't have an attribute yet"*, *"You didn't unlock that power yet!"*

---

## Chat name color

### `/crystal colorname ...`  (standalone alias: `/namecolor`)
Changes the color of your name **in chat only**.

| Usage | Effect |
|---|---|
| `/crystal colorname named <color>` | Pick a named color (e.g. `red`, `gold`, `aqua`) |
| `/crystal colorname hex <#rrggbb>` | Pick any hex color (the `#` is optional) |
| `/crystal colorname get` | Shows your current color as a hex code you can click to copy |
| `/crystal colorname reset` | Back to the default (white) |

```
/crystal colorname named gold
/crystal colorname hex #ff8800
/crystal colorname get
```

**Chat behavior**
- Your name is colored in chat messages. The tab list and name tag are not changed.
- **Staff** (`isStaff`) always have a **bold** name.

---
