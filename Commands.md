# SampPhysics Commands

**For SampPhysics 1.2.0**

Everything in SampPhysics lives under `/sampphysics`. It doesn't touch or add anything to vanilla commands.

> **Permissions:** `/sampphysics`, `/sampphysics status` and `/sampphysics help` can be run by anyone. `/sampphysics render` is a setting for your own game, so it works on any server. Everything else needs operator level 2.

## Contents

1. [Quick Reference](#quick-reference)
2. [Pod Selectors](#pod-selectors)
3. [Status & Finding Pods](#status--finding-pods)
4. [Rendering](#rendering)
5. [Moving, Naming & Managing Pods](#moving-naming--managing-pods)
6. [Assembling Pods](#assembling-pods)
7. [Tuning Block Physics In-Game](#tuning-block-physics-in-game)
8. [Pod Data & Running Commands](#pod-data--running-commands)
9. [Update Check](#update-check)
10. [Punch Attributes](#punch-attributes)

---

## Quick Reference

| Command | What it does |
|---|---|
| `/sampphysics` / `status` | Version, physics library, pods and links loaded, physics time |
| `help` | Lists every command and the selector syntax in chat |
| `render` / `render mesh` / `render game` | Shows render stats, or switches how pods are drawn |
| `list [<pods>]` | Lists loaded pods, nearest first |
| `info <pod>` | Everything about one pod |
| `parked` | Pods waiting in unloaded chunks |
| `goto <pod>` | Teleports you to a pod |
| `bring <pod>` | Brings a pod to you |
| `move <pod> <position>` | Moves a pod |
| `stop <pods>` | Stops pods dead |
| `name <pod> [set <name> \| clear]` | Shows, sets or clears a pod's name |
| `keeploaded <pods> [on \| off]` | Keeps pods loaded with nobody around |
| `remove <pods> [drop]` | Removes pods |
| `wind [on \| off \| strength <n> \| ...]` | Shows or changes the wind |
| `fans [strength <n>]` | How hard Create's fans push pods |
| `test fan\|thrust [confirm]` | Builds a fan test scene (needs Create) |
| `assemble connected [<block> [<most>]]` | Turns connected blocks into a pod |
| `assemble box <from> <to>` | Turns a box of blocks into a pod |
| `block <block> [set \| reset]` | Shows or changes a block's physics values |
| `data get\|set\|merge\|remove <pod> ...` | Reads or edits a pod's saved data |
| `run in\|out\|center <pods> <command>` | Runs a command at a pod |
| `updates [on \| off]` | The optional update check |

---

## Pod Selectors

Anywhere a command asks for `<pod>` or `<pods>`, you can pass either a pod's UUID or a selector:

| Selector | Picks |
|---|---|
| `@e` | Every loaded pod |
| `@n` | The closest pod |
| `@r` | A random pod |
| `@v` | The pod you're looking at |
| `@l` | The newest pod |
| `@t` | The pod you're standing on |
| `@i` | The pod this spot belongs to |

You can narrow a selector down with brackets `[...]`:

| Option | What it filters | Example |
|---|---|---|
| `distance=` | Distance in blocks | `@e[distance=..20]` |
| `mass=` | Weight of the pod | `@e[mass=100..]` |
| `speed=` | Speed in blocks per second | `@e[speed=1..]` |
| `name=` | The pod's name | `@e[name="My Ship"]` |
| `sort=` | `nearest` or `furthest` | `@e[sort=nearest,limit=3]` |
| `limit=` | Max number of pods to pick (whole number above 0) | `@e[limit=1]` |

> **Tip:** each option can only be used once per selector. If a command only takes a single `<pod>` (like `info` or `goto`), use a single-pod selector like `@n` or `@v`, or add `limit=1`.

---

## Status & Finding Pods

### `/sampphysics` or `/sampphysics status`

Shows the SampPhysics version, which native physics library loaded, and how many pods are loaded in your current dimension. It also shows how many links are loaded and how long the physics took per tick over the last 5 seconds (average and worst).

### `/sampphysics help`

Lists all commands and the selector syntax right in chat.

### `/sampphysics list [<pods>]`

Lists loaded pods, nearest first, with their coordinates, distance and weight.

```mcfunction
/sampphysics list
/sampphysics list @e[distance=..50,mass=10..]
```

### `/sampphysics info <pod>`

Shows one pod's UUID (click to copy), position, speed, block size, weight, and where its blocks live in zone space. It also shows its thrusters, its open faces on each side and the air at its center of mass.

```mcfunction
/sampphysics info @v
```

### `/sampphysics parked`

Lists pods waiting in unloaded chunks, nearest first, with clickable coordinates to teleport there. Super handy when a pod drifts off and goes missing!

---

## Rendering

### `/sampphysics render`

Shows your game's render mode, how many pods were rendered and how many block sides were handed to the game last frame, and the render time per frame over the last 5 seconds.

### `/sampphysics render mesh` and `/sampphysics render game`

Switches how your game draws pods. It's a setting of your own game (saved in `config/sampphysics-client.properties`), so it works on any server. A mode you pick stays picked.

| Mode | How it draws pods |
|---|---|
| `mesh` (default) | Builds a pod's solid and cutout blocks once, leaves out the sides you can't see, and only builds again when a block or its light changes. Much faster with lots of pods. |
| `game` | Builds every block of every pod again each frame. |

Glass and other see-through blocks, water, chests and signs are drawn the `game` way in both modes.

```mcfunction
/sampphysics render mesh
/sampphysics render game
```

> **Mesh mode is the default now.** If anything looks different from `game` mode, switch back with `/sampphysics render game` please report any issues! It hasn't been tried with Sodium or shader packs yet. If a pod's mesh ever fails, that pod goes back to `game` mode on its own so you don't really have to worry about it bugging our visually.

---

## Moving, Naming & Managing Pods

### `/sampphysics goto <pod>`

Teleports you to a pod.

```mcfunction
/sampphysics goto @n
```

### `/sampphysics bring <pod>`

Brings a pod right in front of you.

```mcfunction
/sampphysics bring @n
```

### `/sampphysics move <pod> <position>`

Moves a pod to the given coordinates.

```mcfunction
/sampphysics move @v ~ ~10 ~
```

### `/sampphysics stop <pods>`

Stops matching pods dead in their tracks.

```mcfunction
/sampphysics stop @e[speed=5..]
```

### `/sampphysics name <pod> [set <name> | clear]`

Shows, sets or clears a pod's name.

```mcfunction
/sampphysics name @v set "Coaster 1"
/sampphysics name @v clear
```

### `/sampphysics keeploaded <pods> [on | off]`

Keeps pods loaded and moving even when nobody is nearby (and remembers it across restarts). Use `off` to let them unload normally again.

```mcfunction
/sampphysics keeploaded @v on
/sampphysics keeploaded @e off
```

### `/sampphysics remove <pods> [drop]`

Removes matching pods. Add `drop` at the end if you want their blocks to drop as items.

```mcfunction
/sampphysics remove @v
/sampphysics remove @e[distance=..10] drop
```

### `/sampphysics wind [on | off | strength <n> | variation on|off | direction <degrees>|world]`

Wind that blows pods around outside. It's off until you turn it on, and saves in `config/sampphysics-server.properties`. On its own, `/sampphysics wind` shows the settings and how fast and which way it's blowing where you stand.

| Option | What it does |
|---|---|
| `on` / `off` | Turns the wind on or off |
| `strength <n>` | `0` to `20`. `1` is about 1.5 blocks per second |
| `variation on` / `off` | `on` (default) lets it turn through the day, gust, and blow harder up high and in rain and thunder. `off` makes it a steady breeze |
| `direction <degrees>` | The way it mostly blows (`0` north, `90` east). `direction world` goes back to the world's own way |

It only blows where there's open sky above, so pods under a roof don't feel it.

```mcfunction
/sampphysics wind on
/sampphysics wind strength 3
/sampphysics wind direction 90
```

### `/sampphysics fans [strength <n>]`

Needs Create. Shows or sets how hard Create's encased fans push pods, both fans on pods and fans in the world. `1` is normal, `0` turns it off and `10` is the most. Saves in `config/sampphysics-server.properties`.

```mcfunction
/sampphysics fans strength 0.5
```

### `/sampphysics test fan|thrust [confirm]`

Needs Create. Builds a test scene in front of you on packed ice: `fan` makes a raft blown by a fan, and `thrust` makes a raft with two fans of its own. It clears a strip 5 wide and 4 high, which can't be undone, so if anything's in the way it tells you how many blocks and waits until you add `confirm`.

```mcfunction
/sampphysics test thrust
```

---

## Assembling Pods

### `/sampphysics assemble connected [<block> [<most>]]`

Turns all connected blocks starting at `<block>` into a pod. Leave `<block>` out to use the block you're looking at (up to 16 blocks away). The ground stays behind (dirt, grass, sand, stone, plants, water and so on), so a build standing on the ground comes up on its own. Optionally pass `<most>` to cap how many blocks it can grab (4096 by default).

```mcfunction
/sampphysics assemble connected
/sampphysics assemble connected ~ ~-1 ~
/sampphysics assemble connected 10 64 -20 500
```

If your build is made of ground blocks like plain stone, use `assemble box` instead. Data packs can change what counts as ground with the `sampphysics:ground` block tag.

### `/sampphysics assemble box <from> <to>`

Turns every block inside the box from `<from>` to `<to>` into a pod.

```mcfunction
/sampphysics assemble box ~-2 ~ ~-2 ~2 ~3 ~2
```

---

## Tuning Block Physics In-Game

### `/sampphysics block <block> [set <value> <amount> | reset [<value>]]`

Shows a block's current physics values, or changes or resets them for this world. Changes save to `sampphysics/block_changes.json` inside your world folder and apply right away.

| Value | What you can set it to |
|---|---|
| `weight` | `0` to `10000` |
| `fill` | `0.01` to `1` |
| `bounce` | `0` to `1` |
| `grip` | `0` to `10` |
| `shatters` | `true` or `false` |
| `floats_as` | A floating material ID (set this before `float_share`) |
| `float_share` | `0` to `1` |

```mcfunction
/sampphysics block minecraft:oak_planks
/sampphysics block minecraft:oak_planks set weight 1.5
/sampphysics block minecraft:slime_block set bounce 0.9
/sampphysics block minecraft:oak_planks reset weight
/sampphysics block minecraft:oak_planks reset
```

---

## Pod Data & Running Commands

### `/sampphysics data get|set|merge|remove <pod> ...`

Reads or edits a pod's extra saved NBT data. `data get` with a path returns the value as the command result, so it works with vanilla `/execute store`.

```mcfunction
/sampphysics data get @v
/sampphysics data merge @v {customFlag:1b}
```

### `/sampphysics run in|out|center <pods> <command>`

Runs any command at a pod:

| Mode | Runs the command |
|---|---|
| `in` | Inside the pod's zone |
| `out` | Back out in world space |
| `center` | At the pod's center |

```mcfunction
/sampphysics run center @v particle minecraft:flame ~ ~1 ~ 0.2 0.2 0.2 0.01 10
```

---

## Update Check

### `/sampphysics updates [on | off]`

Shows or changes whether SampPhysics checks GitHub for new versions on startup (off by default!).

- **In your own game:** this only changes your game.
- **On a dedicated server:** run `sampphysics updates on` in the console, or set `checkForUpdates = true` in `config/sampphysics.properties`.

---

## Punch Attributes

How hard players push pods when hitting them is controlled by two attributes you can change with the vanilla `/attribute` command:

- `sampphysics:punch_strength`
- `sampphysics:punch_cooldown`

```mcfunction
/attribute @s sampphysics:punch_strength base set 2.0
```

---

If you run into any command bugs or weirdness, open an issue on [GitHub](https://github.com/Samp-ul/Samp-Physics/issues)! :D