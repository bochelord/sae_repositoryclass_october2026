# 6. Speed and stop zones

**Goal:** one zone that slows the player down or speeds them up, and another that
freezes them for two seconds.

**You will learn:** the Character Movement component, remembering a value to restore it
later, Delay, and how one Blueprint can make very different exhibits through Instance
Editable values.

## Look first

Open `BP_ThirdPersonCharacter` and select the **Character Movement** component. In the
Details panel find **Max Walk Speed** (500 by default). This is the number the zones
will change.

## Part A: speed zone

1. In `SAE/06_SpeedZones`, create an **Actor** Blueprint named `BP_SpeedZone`.
2. Components:
   - **Cube** named `Mesh`, scale 3, 3, 0.05. **Collision Presets**: **NoCollision**.
   - **Box Collision** named `Trigger`, **Box Extent** 150, 150, 100,
     location 0, 0, 100.
3. Variables:

| Name | Type | Default | Instance Editable |
|---|---|---|---|
| `NewSpeed` | Float | 150 | Yes |
| `OriginalSpeed` | Float | 500 | No |

### Graph

```
On Component Begin Overlap (Trigger)
  -> Cast To Character
  -> Set OriginalSpeed
  -> Set Max Walk Speed

On Component End Overlap (Trigger)
  -> Cast To Character
  -> Set Max Walk Speed
```

- From the blue **As Character** pin, drag and choose **Get Character Movement**.
- **Set OriginalSpeed:** from Character Movement, **Get Max Walk Speed**.
- **Set Max Walk Speed** (begin): from Character Movement, value `NewSpeed`.
- **Set Max Walk Speed** (end): value `OriginalSpeed`.

Place two copies. Leave one at 150 (mud) and set the other to 1200 (boost pad).

## Part B: stop zone

1. Create an **Actor** Blueprint named `BP_StopZone` with the same two components.
2. Variable `FreezeTime`, type **Float**, default `2.0`, Instance Editable.

### Graph

```
On Component Begin Overlap (Trigger)
  -> Cast To Character
  -> Disable Movement
  -> Delay
  -> Set Movement Mode
```

- **Disable Movement:** drag from **Get Character Movement**.
- **Delay:** Duration = `FreezeTime`.
- **Set Movement Mode:** also from Character Movement, **New Movement Mode** =
  **Walking**.

## Test

- Run through the mud: you slow down inside it and return to normal on leaving.
- Run through the boost pad: the same, faster.
- Step on the stop zone: you freeze, then regain control after two seconds.

## Things to try

- Freeze the player's keys instead of their movement: **Get Player Controller**, then
  **Disable Input** and later **Enable Input** on the character. Notice the difference:
  with Disable Input the character keeps sliding to a stop.
- Combine with lesson 5: a mud zone that also hurts.
- Make a bounce pad with **Launch Character** and a Z velocity of 1000.

## Common mistakes

- **The player stays slow forever:** End Overlap is not wired, or it sets `NewSpeed`
  again.
- **The player stays frozen:** Set Movement Mode is missing after the Delay.
- **Two overlapping speed zones leave the wrong speed:** the second zone stored the
  first zone's speed as "original". Keep the zones apart for now; the proper fix is
  [lesson 6b](06b_SpeedZones_Robust.md).
