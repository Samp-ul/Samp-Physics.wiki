# SampPhysics Modding Guide

**For SampPhysics 1.1.0** · Minecraft 26.1.2, 26.2 & 26.3 · Fabric · Java 25+

This page covers everything in the public API (`dev.samp.sampphysics.api`) and the data pack system, so you can build your own mods on top of SampPhysics!

> **Stick to the `api` package.** Anything outside `dev.samp.sampphysics.api` is internal and can change between updates, so please only use the `api` package and the data files below. From 1.0 on, any API name that has to change is marked `@Deprecated` first and kept for one more version.

## Contents

1. [Setup](#1-setup)
2. [Pods & Coordinates](#2-pods--coordinates)
3. [Making, Managing & Saving Pods](#3-making-managing--saving-pods)
4. [Moving Pods](#4-moving-pods)
5. [Links](#5-links)
6. [Custom Blocks, Floating & Hit Reactions](#6-custom-blocks-floating--hit-reactions)
7. [Events & Watchers](#7-events--watchers)
8. [Rendering](#8-rendering)
9. [Data Packs](#9-data-packs)
10. [Extras](#10-extras)

---

## 1. Setup

Add SampPhysics to your `build.gradle` using CurseMaven:

```groovy
repositories {
    exclusiveContent {
        forRepository {
            maven {
                url "https://cursemaven.com"
            }
        }
        filter {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    // 26.3
    implementation "curse.maven:sampphysics-1829987:10048843"
    // 26.2
    implementation "curse.maven:sampphysics-1829987:10048834"
    // 26.1.2
    implementation "curse.maven:sampphysics-1829987:10048832"
}
```

Then add SampPhysics to the dependencies in your `fabric.mod.json`:

```json
"depends": {
  "fabricloader": ">=0.19.2",
  "minecraft": ">=26.3 <26.4",
  "fabric-api": ">=0.163.0",
  "java": ">=25",
  "sampphysics": ">=1.1.0"
}
```

That example is for 26.3. SampPhysics 1.1.0 is also out for 26.1.2 and 26.2 (Fabric, Java 25+), so change the `minecraft` line if you're on one of those.

> **Publishing your mod:** you're welcome to write and publish mods that depend on SampPhysics, under any license you like. Just don't copy SampPhysics code or put the SampPhysics jar inside your own jar. Have players download it from its official page instead.

SampPhysics handles physics, collisions, saving, networking and rendering pods on its own, including per-block lighting, biome tinting, waterlogged fluids and block entities like chests and signs. If your mod needs custom render layers, custom block rendering or full control over drawing a pod, see [Rendering](#8-rendering).

---

## 2. Pods & Coordinates

A **pod** (`Pod`, `ServerPod`, `ClientPod`) is a moving build made of real Minecraft blocks. Every pod has two sides to it:

| Space | What it is | Type |
|---|---|---|
| **Zone space** | Where its blocks actually live, in a hidden chunk area. Block positions in there work like normal `BlockPos` coordinates. | `PodZone` |
| **World space** | Where the pod really sits, turns and moves in the world. | `PodPose` |

Use `Pods` and `PodWorld` to find pods and go between the two:

```java
import dev.samp.sampphysics.api.Pod;
import dev.samp.sampphysics.api.PodPose;
import dev.samp.sampphysics.api.PodWorld;
import dev.samp.sampphysics.api.Pods;
import dev.samp.sampphysics.api.ServerPod;
import dev.samp.sampphysics.api.ServerPods;

ServerPods pods = Pods.in(serverLevel);
ServerPod byId = pods.byId(podUuid);

Pod atPos = Pods.at(level, blockPos);
Pod carryingPlayer = Pods.carrying(player);

Vec3 worldPos = PodWorld.toWorld(level, Vec3.atCenterOf(zonePos));

PodPose pose = pod.pose();
Vec3 inWorld = pose.toWorld(localVec);
Vec3 inZone = pose.toZone(worldVec);
```

`Pods.at(...)` also takes a chunk, an entity or a block entity, if you want to check whether one of those belongs to a pod.

> **Heads up:** `PodWorld.toWorld` takes a `Position` (like `Vec3`), not a `BlockPos`, so wrap block positions like above.

---

## 3. Making, Managing & Saving Pods

### Turning blocks into a pod

`Pods.assemble(...)` lifts blocks that are already in the world into a new `ServerPod`:

```java
List<BlockPos> positions = List.of(origin, origin.above());
BoundingBox box = Pods.areaAround(positions);
ServerPod pod = Pods.assemble(serverLevel, origin, positions, box);
```

You can also make an empty pod at a pose with `Pods.in(serverLevel).create(pose)`.

### Handy `ServerPod` methods

| Method | What it does |
|---|---|
| `pod.rename("My Ship")` | Sets the pod's name. |
| `pod.modData()` / `pod.setModData(tag)` | Store your own `CompoundTag` right inside the pod's save file. |
| `pod.kilograms()`, `pod.centreOfMass()`, `pod.inertia()` | Read its mass. |
| `pod.reweigh(scale)` | Works the mass out again after you change blocks or weights. |
| `pod.refreshBox()` | Works out the pod's bounding box again. |
| `pod.setPose(pose)` | Teleports it. |
| `pod.snapLastPose()` | Skips the smoothing so it doesn't glide there on clients. |
| `pod.remove()` or `Pods.in(serverLevel).discard(pod)` | Removes it. |
| `Pods.in(serverLevel).keepLoaded(pod, true)` | Keeps a pod loaded and moving even with nobody around, and it stays that way after a restart. |

### Parked & saved pods

`Pods.in(serverLevel).storage()` gives you `PodStorage`. With it you can:

- look at parked and saved pods with `parked()` and `onDisk()`
- park or unpark one yourself with `park(pod, chunkPos)` and `unpark(id)`
- read and load `SavedPod` records

---

## 4. Moving Pods

### Force channels (best for forces that keep going)

Register a `ForceChannel` once when your mod starts, then queue pushes or twists on any `ServerPod`:

```java
import dev.samp.sampphysics.api.ForceChannel;
import net.minecraft.resources.Identifier;
import org.joml.Vector3d;

public static final ForceChannel THRUSTER =
    ForceChannel.register(Identifier.fromNamespaceAndPath("mymod", "thruster"));

pod.queuePush(THRUSTER, new Vector3d(0.0, 500.0, 0.0));
pod.queueTwist(THRUSTER, new Vector3d(0.0, 20.0, 0.0));
pod.queuePushAt(THRUSTER, zonePoint, new Vector3d(100.0, 0.0, 0.0));
```

### Using the solver directly

For velocities, impulses, waking pods up or links, get the `Solver` from `Pods.in(serverLevel).solver()`:

```java
Solver solver = Pods.in(serverLevel).solver();

Vector3d vel = solver.velocity(pod, new Vector3d());
Vector3d angVel = solver.spin(pod, new Vector3d());

solver.push(pod, new Vector3d(0.0, 200.0, 0.0));
solver.addVelocity(pod, new Vector3d(2.0, 0.0, 0.0), new Vector3d());
solver.wake(pod);
solver.moveTo(pod, newPosition, newRotation);
```

You can read the world's gravity and air drag with `PodWorld.fallPull()` and `PodWorld.airDrag()`.

---

## 5. Links

You can connect two pods, or a pod and the world, through the `Solver`. Pass `null` for either `podA` or `podB` (not both) to anchor that side to the world.

| Side | Anchor points are in |
|---|---|
| A pod | That pod's zone block coordinates |
| `null` (the world) | World coordinates |

> **Check for `null`:** `fix`, `slide`, `rope` and `hinge` all return `null` if the native physics library isn't loaded, so check before using the returned link.

| Link | Made with | What it does |
|---|---|---|
| `Link` (weld) | `solver.fix(...)` | Holds two pods (or a pod and the world) rigidly together. |
| `SlideLink` | `solver.slide(...)` | Locks some axes and leaves the rest free to slide or turn, with optional motor drives. |
| `RopeLink` | `solver.rope(...)` | Keeps two points from moving further apart than its length, optionally springy like a bungee. |
| `HingeLink` | `solver.hinge(...)` | Lets two pods (or a pod and the world) turn around one axis, with limits and drives. |

### Welds (`Link`)

```java
Link weld = solver.fix(podA, podB, anchorA, anchorB, relativeRotation);
if (weld != null) {
    weld.allowContacts(false);
    weld.remove();
}
```

`allowContacts(false)` makes the two pods ignore collisions with each other, and `remove()` lets them go again.

### Slide links (`SlideLink`)

Slide links lock the `Axis` values you pass in `lockedAxes` and leave the remaining axes free to slide or turn, with optional motor drives:

```java
SlideLink joint = solver.slide(
    podA, podB,
    anchorA, anchorB,
    frameA, frameB,
    EnumSet.of(Axis.SLIDE_Y, Axis.SLIDE_Z, Axis.TURN_X, Axis.TURN_Z)
);
if (joint != null) {
    joint.drive(Axis.SLIDE_X, targetPos, stiffness, damping);
    joint.moveFirstEnd(newAnchorA, newFrameA);
}
```

The `Axis` values are `SLIDE_X`, `SLIDE_Y`, `SLIDE_Z`, `TURN_X`, `TURN_Y` and `TURN_Z`.

### Ropes (`RopeLink`)

Ropes keep two anchor points from moving further apart than `length` (must be greater than `0`), and can be made springy like a bungee:

```java
RopeLink rope = solver.rope(podA, podB, anchorA, anchorB, 6.0);
if (rope != null) {
    rope.setGive(2.5, 0.8);
    rope.setLength(5.0);
    double currentSpan = rope.span();
    double tension = rope.pull();
}
```

| Method | What it does |
|---|---|
| `setGive(bouncesPerSecond, damping)` | Controls how springy the rope is. Minimum `2.0` bounces per second; damping is clamped between `0.5` and `4.0`. |
| `setLength(length)` | Changes the max length. |
| `length()` | Reads the max length. |
| `span()` | Reads the current distance. |
| `pull()` | Reads the current pull. |

### Hinges (`HingeLink`)

Hinges let two pods (or a pod and the world) turn around one axis, with optional angle limits and servo or motor drives:

```java
HingeLink hinge = solver.hinge(podA, podB, anchorA, anchorB, axisA, axisB);
if (hinge != null) {
    hinge.limit(-Math.PI / 2.0, Math.PI / 2.0);
    hinge.driveTo(0.5, 20.0, 2.0);
    double radians = hinge.angle();
}
```

| Method | What it does |
|---|---|
| `angle()` | The current angle, in radians. |
| `limit(low, high)` | Limits the angle, in radians (within `-Math.PI` to `Math.PI`). |
| `unlimit()` | Removes the limits. |
| `driveTo(angle, spring, damping)` | Drives the hinge toward a target angle like a servo (`spring` and `damping` must be `>= 0`). |
| `driveAt(speed, strength)` | Spins the hinge at a target angular speed like a motor. |
| `stopDrive()` | Turns the drive off. |

### Keeping links across restarts & splits

Call `link.keep(true)` on any link to have SampPhysics save it in `<dimension>/sampphysics/links.dat` and recreate it after a restart, when a parked pod comes back or after a pod splits:

```java
link.keep(true);
link.data().putString("kind", "mymod:drawbridge");

for (Link kept : solver.keptLinks()) {
    if ("mymod:drawbridge".equals(kept.data().getStringOr("kind", ""))) {
        boolean waiting = kept.isWaiting();
        UUID a = kept.firstPod();
        UUID b = kept.secondPod();
    }
}
```

| Method | What it does |
|---|---|
| `link.data()` | A `CompoundTag` saved alongside the link, so your mod can find its own links again via `solver.keptLinks()`. |
| `link.isKept()` | Checks whether the link is kept. |
| `link.isWaiting()` | `true` while a kept link is waiting for one of its pods to load or for the physics library. |
| `link.firstPod()` / `link.secondPod()` | Each side's pod `UUID` (or `null` for the world). |

---

## 6. Custom Blocks, Floating & Hit Reactions

### Custom block behavior (`PodBlock`)

Implement `PodBlock` on your `Block` class to change how it acts on a pod, no mixins needed:

| Method | What it does |
|---|---|
| `bodyShape(level, state)` | The shape the physics uses for collisions. |
| `massCentre(level, state)` | Moves the block's center of mass. |
| `riderShape(entity, state, level, pos)` | The shape entities standing on the pod collide with. |
| `renderedByEngine(state)` | `true` by default. Return `false` to opt the block out of SampPhysics's built-in rendering so your mod can draw it itself. |
| `beforeMove(...)` / `afterMove(...)` | Run when the block moves into or out of a pod. |

### Block values & floating in code (`BlockRules` & `FloatingMaterial`)

```java
import dev.samp.sampphysics.api.BlockRules;
import dev.samp.sampphysics.api.FloatingMaterial;

BlockRules.set(MY_BLOCK, BlockRules.Value.WEIGHT, 2.5);
BlockRules.set(MY_BLOCK, BlockRules.Value.BOUNCE, 0.6);
BlockRules.set(MY_BLOCK, BlockRules.Value.GRIP, 1.2);
BlockRules.setShatters(MY_GLASS, true);

Identifier heliumId = Identifier.fromNamespaceAndPath("mymod", "helium");
BlockRules.addFloatingMaterial(heliumId, FloatingMaterial.rising(12.0, true));
BlockRules.setFloatsAs(MY_BALLOON, heliumId, 1.0);
```

Each value has limits:

| Value | Lowest | Highest |
|---|---|---|
| `WEIGHT` | 0 | 10000 |
| `FILL` | 0.01 | 1 |
| `BOUNCE` | 0 | 1 |
| `GRIP` | 0 | 10 |
| `FLOAT_SHARE` | 0 | 1 |

To read the final values for any `BlockState`, use `BlockValues.of(state)` or `BlockValues.kilograms(level, pos, state)`.

### Custom hit reactions (`HitReactions`)

Register a reaction kind and attach it to blocks, either in code or with a [data pack](#hit-reactions-datanamespacesampphysicshit_reactionsjson). How hard a hit is depends on the speed and the mass of both things that hit each other, so a heavy train hits way harder than a light crate going the same speed.

```java
import dev.samp.sampphysics.api.Hit;
import dev.samp.sampphysics.api.HitReactions;

Identifier popId = Identifier.fromNamespaceAndPath("mymod", "pop");

HitReactions.register(popId, (level, pos, state, hit) -> {
    level.destroyBlock(pos, true);
    return true;
});

HitReactions.attach(
    MY_CRATE,
    new HitReactions.Rule(popId, 4.0, 2.0, HitReactions.Place.GROUND)
);
```

Return `true` from your reaction when it handled the hit. The `Rule` takes the kind, the strength needed, the lowest speed, and where the block has to be:

| `HitReactions.Place` | Reacts when |
|---|---|
| `GROUND` | It's hit in the world |
| `POD` | It's hit while riding on a pod |
| `ANY` | Either |

---

## 7. Events & Watchers

You can hook into what the physics is doing with `PodEvents`:

| Event | When it runs |
|---|---|
| `PodEvents.beforeStep((solver, dt) -> ...)` | Before each physics step |
| `PodEvents.afterStep((solver, dt) -> ...)` | After each physics step |
| `PodEvents.onSplit((level, bounds, blocks) -> ...)` | When a pod splits. `blocks` is the `Collection<BlockPos>` that split off. |
| `PodEvents.onBlockMoves(...)` | When blocks move, with `beforeAssemble`, `moving` and `moved` |
| `PodEvents.onLoadGroup(pods -> ...)` | When pods load, so you can add linked pods that should load together |
| `PodEvents.onCollision((entity, pod) -> ...)` | When an entity hits a pod. Return `true` to skip the collision. |
| `PodEvents.onShown((player, pod) -> ...)` | When a pod gets sent to a player |

To keep track of pods being added, removed or ticked in a level, register a `PodWatcher` with `Pods.in(serverLevel).watch(watcher)`.

---

## 8. Rendering

As of 1.1.0, SampPhysics renders pods itself (blocks, waterlogged fluids, block entities, per-block world and pod lighting, and biome tinting), and it ticks client pods automatically at the end of every client tick. You no longer need to draw pods yourself or call `PodWorld.tickClientPods(level)`.

If your mod wants to draw extras on a pod, render specific blocks itself, or take over drawing certain pods, use `PodRendering`, `PodLayer` and `PodLight`.

### Adding a custom layer (`PodRendering.addLayer`)

Register a `PodLayer` on the client to draw extra things on each rendered pod. The `PoseStack` passed in is already positioned and rotated at `pod.zone().center()` relative to the camera:

```java
import dev.samp.sampphysics.api.PodRendering;

PodRendering.addLayer((pod, poseStack, collector, partialTick) -> {
    for (BlockPos zonePos : PodRendering.leftOut(pod)) {
        int light = PodRendering.light(pod, zonePos);
    }
});
```

### Opting out blocks or whole pods

| Scope | How |
|---|---|
| **One block type** | Return `false` from `PodBlock.renderedByEngine(state)` on your `Block` class. SampPhysics skips drawing that block and lists its zone positions in `PodRendering.leftOut(clientPod)` so your `PodLayer` can draw it instead. |
| **Matching pods** | Call `PodRendering.claim(pod -> ...)` with a predicate to take over rendering for matching pods. |
| **One pod** | Call `PodRendering.setRendered(clientPod, false)` to toggle engine rendering for it. |

Check whether SampPhysics is rendering a pod with `PodRendering.renderedByEngine(clientPod)`.

### Poses, lighting & tinting

- Call `clientPod.renderedPose(partialTick)` (or `clientPod.renderedPose()`) to get the smoothed `PodPose` for the current frame.
- Use `pose.matrix(new Matrix4d())` (or `pose.position()`, `pose.rotation()` and `pose.pivot()`) when transforming your own renderer, and read the pod's blocks from `pod.zone().usedBlocks()` and `pod.zone().localBlocks()` (or `pod.zone().chunks()`).

> **Deprecated:** `drawnPose` still works for now, but will be removed in a later version. Use `renderedPose` instead.

**Client only:**

| Method | Gives you |
|---|---|
| `PodRendering.light(clientPod, zonePos)` | Packed light |
| `PodRendering.tint(clientPod, zonePos, resolver)` | Biome tint |
| `PodRendering.view(clientPod)` | A `BlockAndTintGetter` you can hand to Minecraft's block renderers |

**Client or server (`PodLight`):**

| Method | Gives you |
|---|---|
| `PodLight.sky(pod, zonePos)` | Sky light |
| `PodLight.block(pod, zonePos)` | Block light |
| `PodLight.worldCell(pod, zonePos)` | The light of the world cell the block sits in |
| `PodLight.rendered(pod, zonePos)` | The packed light the game's block renderer reads (dark where the pod has a solid block) |

There are a few optional client hooks in `EngineHooks` too: `seatEye`, `breakEffect` and `renderBank`.

---

## 9. Data Packs

SampPhysics loads its own defaults first and every other namespace after, so files in your mod's namespace override the defaults automatically.

| Folder | What it's for |
|---|---|
| `data/<namespace>/sampphysics/block_values/` | Weight, fill, bounce, grip and more per block |
| `data/<namespace>/sampphysics/materials/` | Shared materials blocks can be made of |
| `data/<namespace>/sampphysics/floating/` | What makes blocks float |
| `data/<namespace>/sampphysics/hit_reactions/` | What blocks do when a pod hits them |

### Block values (`data/<namespace>/sampphysics/block_values/*.json`)

```json
{
  "stage": 2,
  "groups": [
    {
      "blocks": ["mymod:heavy_crate", "#mymod:metal_blocks"],
      "weight": 4.0,
      "fill": 1.0,
      "bounce": 0.1,
      "grip": 0.8,
      "shatters": false,
      "halves": true
    },
    {
      "blocks": ["mymod:my_piston"],
      "only": { "extended": "true" },
      "weight": 0.5
    }
  ]
}
```

| Key | What it does |
|---|---|
| `stage` | Sets the order block value files load in. Lower goes first. |
| `only` | Matches specific block state properties. |
| `halves` | `true` halves the weight for partial shapes like slabs. |

### Materials (`data/<namespace>/sampphysics/materials/*.json`)

Set up materials once, then give blocks a material and how much of the block space they fill:

```json
{
  "materials": {
    "wood": { "weight": 0.5 },
    "metal": { "weight": 4.0 },
    "belt": { "weight": 0.5, "grip": 1.65 }
  },
  "blocks": {
    "mymod:steel_frame": { "of": "metal", "fills": 0.5 },
    "mymod:wooden_seat": { "of": "wood", "fills": 0.375 }
  }
}
```

### Floating (`data/<namespace>/sampphysics/floating/*.json`)

The data pack version of `addFloatingMaterial` and `setFloatsAs`:

```json
{
  "blocks": {
    "mymod:balloon": 0.33
  },
  "fades_with_height": true,
  "air": {
    "moving": { "along_pull": 0.5, "across_pull": 0.5 }
  }
}
```

| Key | What it does |
|---|---|
| `blocks` | Maps each block ID to its float share (`0` to `1`). |
| `fades_with_height` | Makes lift taper off higher up. |
| `air` | Controls drag while moving (`along_pull` and `across_pull`). |

### Hit reactions (`data/<namespace>/sampphysics/hit_reactions/*.json`)

```json
{
  "rules": [
    {
      "kind": "mymod:pop",
      "blocks": ["mymod:fragile_crate"],
      "strength": 3.0,
      "min_speed": 2.0,
      "struck": "ground"
    }
  ]
}
```

| Key | What it does |
|---|---|
| `struck` | `ground`, `pod` or `any`, same as `HitReactions.Place`. |
| `fragile` | Use `"fragile": true` instead of a `blocks` list to target SampPhysics's built-in fragile blocks (leaves, melons, ice and so on). |
| `unless` | Skips block states with certain properties, the opposite of `only`. The built-in break rule uses `"unless": { "persistent": "true" }` so leaves players placed don't break. |

Changes apply right away after `/reload`.

The built-in reaction kinds are `sampphysics:break`, `sampphysics:ring`, `sampphysics:light`, `sampphysics:note`, `sampphysics:chime`, `sampphysics:pulse` and `sampphysics:spill`.

### Tags

**Block tags:**

| Tag file | For |
|---|---|
| `data/<namespace>/tags/block/springy.json` | Bouncy blocks, like slime blocks |
| `data/<namespace>/tags/block/moves_quietly.json` | Blocks that don't make noise when they move onto or off a pod |

**Entity type tags:**

| Tag file | For |
|---|---|
| `data/<namespace>/tags/entity_type/stays_in_pod.json` | Entities that stay attached inside a pod's zone |
| `data/<namespace>/tags/entity_type/removed_with_pod.json` | Entities that get removed along with their pod |
| `data/<namespace>/tags/entity_type/removed_off_pod.json` | Entities that get removed when they leave a pod |

---

## 10. Extras

| Tool | What it does |
|---|---|
| **Update checker** (`UpdateChecker`) | Your mod can use the same opt-in update checker SampPhysics uses. Start it with `UpdateChecker.start(modId, displayName, feedUrl, commandWord, settingsFileName, logger)` and add its on/off command with `UpdateChecker.updatesCommand(commandWord)`. |
| **Config files** (`SettingsFile`) | Build `.properties` config files with comments and limits using `new SettingsFile.Builder()`. |

---

If something's missing from the API or you find a bug, please open an issue on [GitHub](https://github.com/Samp-ul/Samp-Physics/issues)! :D