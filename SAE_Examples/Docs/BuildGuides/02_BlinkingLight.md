# 2. Blinking light

**Goal:** a lamp that switches on and off at a speed you can set per lamp.

**You will learn:** variables and their types, basic maths, Branch (if), Event Tick and
Delta Seconds, and Instance Editable values.

## Build

1. In `SAE/02_BlinkingLight`, create an **Actor** Blueprint named `BP_BlinkingLight`.
2. Components:
   - **Sphere** (the lamp body). Scale it to 0.3.
   - **Point Light**. Leave it at the same position as the sphere.
3. Variables (use the **+** next to Variables, then set the type in the Details panel):

| Name | Type | Default | Instance Editable |
|---|---|---|---|
| `BlinkInterval` | Float | 1.0 | Yes |
| `Timer` | Float | 0.0 | No |
| `bIsOn` | Boolean | true | No |

Compile once so the default values can be typed in.

## Graph

```
Event Tick -> Set Timer -> Branch
                            True -> Set bIsOn -> Set Timer -> Set Visibility
```

Step by step:

1. **Event Tick -> Set Timer.** The new value is `Timer + Delta Seconds`.
   Drag `Timer` in as a Get, add a **+** node, and connect the **Delta Seconds** pin of
   Event Tick.
2. **-> Branch.** The condition is `Timer >= BlinkInterval`.
3. From **True -> Set bIsOn.** The new value is `NOT bIsOn` (Get `bIsOn`, then a
   **NOT Boolean** node).
4. **-> Set Timer** to `0.0`.
5. **-> Set Visibility.** Drag the **Point Light** component into the graph, drag from
   it and choose **Set Visibility**. Connect `bIsOn` to **New Visibility**.

Leave the **False** pin of the Branch empty.

## Test

Place two copies in the level. Select one and, in the Details panel, set
**Blink Interval** to `0.2`. Press Play: one blinks slowly, one quickly.

## Why Delta Seconds

Tick runs once per frame, and frames are not all the same length. Adding Delta Seconds
(the time since the last frame) makes the timer count real seconds on any computer.

## Things to try

- Print `Timer` every tick to watch it count up and reset.
- Change the light colour when it comes on with **Set Light Color**.
- Add a second Branch so the lamp stops blinking after ten blinks. This needs an
  Integer variable that counts.

## Common mistakes

- **The light never changes:** the second Set Timer (to zero) is missing, or the Branch
  compares the wrong way round.
- **Blink Interval is not in the Details panel:** the eye icon next to the variable is
  closed.
