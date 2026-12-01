# AttributeCrystal: Staff Commands (`/utils`)

## Access

- `/utils` requires **OP**. Being flagged as staff in player data is not enough.
- `<target>` arguments accept a player name or a selector (`@s`, `@a`, `@p`, ...). Commands with a target apply to **every** player the selector matches.
- Power names are the attribute type names, case-insensitive, with tab-complete. Run `/utils listPowers` to see them all.

## Overview

| Command | Description |
|---|---|
| `/utils listAbilities` | List every normal attribute abilities |
| `/utils giveShard [target]` | Give an Attribute Crystal item |
| `/utils setAbility <ability> [target]` | Force a player's ability |
| `/utils addKill <ability> <victim> <target>` | Add a kill toward unlocking power 2 |
| `/utils delKill <ability> <victim> <target>` | Remove a recorded kill |
| `/utils clearKilled ...` | Wipe recorded kills |

---

## `/utils listPowers`
Prints every power with its display name and color. Works from the console.

## `/utils giveShard [target]`
Gives one **Attribute Crystal** item (the same item players get from `/crystal withdraw`).

| Usage | Effect |
|---|---|
| `/utils giveShard` | Give yourself one (players only) |
| `/utils giveShard <target>` | Give one to each matched player |

This only gives the item. It does not change anyone's crystal level.

## `/utils setPower <power> [target]`
Sets a player's attribute type directly, without the roll animation.

| Usage | Effect |
|---|---|
| `/utils setPower <power>` | Set your own power (players only) |
| `/utils setPower <power> <target>` | Set the power of every matched player |

```
/utils setPower <power>
/utils setPower <power> @a
```

- Kills are tracked **per power**, so changing power does not delete kills recorded for other powers.
- The affected player is not notified. You get a confirmation with the number of players changed.

---

## Kill tracking

Power 2 unlocks after **5 distinct kills** with the player's current attribute type. Kills are stored per power as a set of victim UUIDs, so the **same victim only counts once**.

### `/utils addKill <ability> <victim> <target>`
Adds a kill of `<victim>` to the target(s) for the given power.

| `<victim>` value | Meaning |
|---|---|
| A player name | An online or cached player |
| A UUID | That exact UUID |
| `fake` | A new random UUID, handy for testing the unlock without a second player |

- The confirmation message prints the victim's UUID. **Keep it** if you want to remove a fake kill later.
- Adding a victim that is already recorded does not increase the count, even though the confirmation still says "Added".

```
/utils addKill <ability> fake @s     # one fake kill for yourself
/utils addKill <ability> Steve @s    # a kill of Steve
```

To unlock power 2 quickly, run the `fake` form five times.

### `/utils delKill <ability> <victim> <target>`
Removes one recorded kill.

- `<victim>` takes a name or a UUID. `fake` is **not** accepted here; use the UUID printed by `addKill`.
- The confirmation shows how many targets actually had that kill, for example `1/3 player(s)`.

### `/utils clearKilled`
Wipes recorded kills.

| Usage | Effect |
|---|---|
| `/utils clearKilled` | Clear all of **your** kills, for every power (players only) |
| `/utils clearKilled <ability>` | Clear **your** kills for one power (players only) |
| `/utils clearKilled <target>` | Clear **all** kills of each matched player |

---

## Quick recipes

**Test power 2 on yourself**
```
/utils setPower <power>
/utils addKill <power> fake @s      # repeat 5 times
/attributeability 2
```

**Reset a tester**
```
/utils clearKilled @s
```

**Hand out a crystal**
```
/utils giveShard <player>
```
