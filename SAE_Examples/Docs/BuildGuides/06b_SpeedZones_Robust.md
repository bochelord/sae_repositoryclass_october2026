# 6b. Speed zones, the robust way

**Alternative path for lesson 6.** Build [lesson 6](06_SpeedZones.md) first, see where it
breaks, then build this one next to it. Both versions stay in the project.

**Goal:** speed zones that still behave correctly when they overlap each other and when
the player sprints through them.

**You will learn:** why one Blueprint should own a value, functions with inputs,
functions calling functions, and Select.

## What was wrong

In lesson 6 the zone reads Max Walk Speed, remembers it, overwrites it, and puts the
remembered value back on exit. That only works if nothing else touches the speed in
between. A second zone or the sprint key breaks it, because each one writes the speed
without knowing about the others.

## The fix in one sentence

Nobody sets the speed except the character. Everyone else tells the character what
changed, and the character works out the final number in one place.

```
final speed = (WalkSpeed or SprintSpeed) x SpeedMultiplier
```

## Part A: the character owns its speed

Open `BP_ThirdPersonCharacter`.

### Variables

| Name | Type | Default |
|---|---|---|
| `WalkSpeed` | Float | 500 |
| `SprintSpeed` | Float | 1000 |
| `bIsSprinting` | Boolean | false |
| `SpeedMultiplier` | Float | 1.0 |

If you already made `WalkSpeed` and `SprintSpeed` in lesson 7, keep them.

### Function `UpdateSpeed`

No inputs. This is the only place in the whole project that sets Max Walk Speed.

```
UpdateSpeed -> Set Max Walk Speed
```

- Drag the **Character Movement** component in and drag from it for
  **Set Max Walk Speed**.
- The value is `Select x SpeedMultiplier`.
- **Select (Float):** A = `SprintSpeed`, B = `WalkSpeed`, **Pick A** = `bIsSprinting`.

### Function `ApplySpeedModifier`

Input `Factor`, type **Float**.

```
ApplySpeedModifier -> Set SpeedMultiplier -> Update Speed
```

- New value: `SpeedMultiplier x Factor`.

### Function `RemoveSpeedModifier`

Input `Factor`, type **Float**.

```
RemoveSpeedModifier -> Set SpeedMultiplier -> Update Speed
```

- New value: `SpeedMultiplier / Factor`.

Compile and Save.

## Part B: the zone

1. In `SAE/06_SpeedZones`, create an **Actor** Blueprint named `BP_SpeedZone_Robust`
   with the same two components as `BP_SpeedZone` (`Mesh` and `Trigger`).
2. One variable: `Factor`, type **Float**, default `0.3`, Instance Editable.
   There is no `OriginalSpeed` variable any more.

### Graph

```
On Component Begin Overlap (Trigger)
  -> Cast To BP_ThirdPersonCharacter
  -> Apply Speed Modifier

On Component End Overlap (Trigger)
  -> Cast To BP_ThirdPersonCharacter
  -> Remove Speed Modifier
```

- Both calls come from the blue **As BP Third Person Character** pin and pass the
  zone's own `Factor`.

Place a mud zone (`0.3`) and a boost pad (`2.0`).

## Test

- Walk through each zone: slower in mud, faster on the pad, normal afterwards.
- Overlap the two zones and walk through both in any order. Inside the overlap the
  speed is 500 x 0.3 x 2.0 = 300. After leaving both it is 500 again.
- Add a **Print String** of `SpeedMultiplier` inside `UpdateSpeed` and watch it return
  to exactly 1.0.

## Why multiplying works

Multiplying and dividing can be done in any order and still cancel out: entering mud
then boost, and leaving boost then mud, always ends back at 1.0. The lesson 6 version
stored a snapshot, and a snapshot goes stale as soon as someone else changes the value.

## Limits to mention

- **`Factor` must never be 0.** Leaving the zone would divide by zero. Stopping the
  player is still the job of `BP_StopZone`.
- **Do not mix the two zone types in one area.** The old `BP_SpeedZone` still writes
  Max Walk Speed directly and will fight with this system.
- **The sprint key from lesson 7 also writes the speed directly.** Fix it with
  [lesson 7b](07b_SprintKey_Robust.md).

## Discussion

- What changed in the zone? It no longer knows anything about speeds, only its own
  factor. It became simpler while the character took on the responsibility.
- Compare with `ChangeHealth` in lesson 5. It is the same idea: the zone says what
  happened, the character decides what it means.

## Common mistakes

- **The player stays slow after leaving:** End Overlap calls Apply, not Remove.
- **Speed creeps up or down over time:** one of the zones in the level has a different
  `Factor` on enter and exit, or an old `BP_SpeedZone` is interfering.
- **The functions are not in the search:** the Cast is to `Character`, not
  `BP_ThirdPersonCharacter`. Only the Blueprint class has these functions.
