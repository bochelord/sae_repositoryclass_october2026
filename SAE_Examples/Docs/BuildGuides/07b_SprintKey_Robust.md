# 7b. Sprint key, the robust way

**Alternative path for lesson 7.** Build [lesson 7](07_SprintKey.md) and
[lesson 6b](06b_SpeedZones_Robust.md) first. This guide is short: it changes two nodes.

**Goal:** sprinting that works together with speed zones. Sprinting in mud is faster
than walking in mud, but still slower than sprinting on open ground, and the speed is
always right after leaving.

**You will learn:** storing state (what the player is doing) and letting one function
turn that state into a result.

## What was wrong

In lesson 7 the Shift key sets Max Walk Speed straight to 1000 or 500. That ignores any
zone the player is standing in, and the old zone then restores whatever speed it saw
on entry.

## The change

The key no longer sets a speed. It only records whether the player is sprinting, then
asks the character to recalculate.

Open `BP_ThirdPersonCharacter`. Find the `IA_Sprint` event from lesson 7 and delete the
two **Set Max Walk Speed** nodes after it.

## Graph

```
EnhancedInputAction IA_Sprint (Started)   -> Set bIsSprinting -> Update Speed
EnhancedInputAction IA_Sprint (Completed) -> Set bIsSprinting -> Update Speed
```

- On **Started** tick the `bIsSprinting` box (true).
- On **Completed** leave it unticked (false).
- `UpdateSpeed` is the function from lesson 6b.

That is the whole change.

## Test

Use the `BP_SpeedZone_Robust` zones from lesson 6b, with mud at `0.3`.

| Situation | Expected speed |
|---|---|
| Walking on open ground | 500 |
| Sprinting on open ground | 1000 |
| Walking in mud | 150 |
| Sprinting in mud | 300 |
| Enter mud sprinting, release Shift inside, leave | 500 |
| Enter mud walking, press Shift inside, leave still holding | 1000 |

To see the numbers, add a **Print String** inside `UpdateSpeed` showing the value sent
to Set Max Walk Speed.

## Keeping both versions for the class

The character can only have one sprint graph at a time. To show both:

- Keep the lesson 7 nodes in the graph, disconnected, inside a **Comment** box
  (select them and press C) labelled "Lesson 7: direct version".
- Put the new nodes in a second comment box labelled "Lesson 7b: robust version".
- Move the two execution wires from the event to switch between them in class.

## Discussion

- There are now three things that affect speed: walking or sprinting, and any number of
  zones. How many places set Max Walk Speed? One.
- What would it take to add a fourth, such as a slowing spell or carrying something
  heavy? Only a call to `ApplySpeedModifier`. Nothing existing needs to change.
- The stop zone still calls Disable Movement directly. Is that a problem? Try sprinting
  into it.

## Common mistakes

- **Sprint does nothing:** `UpdateSpeed` is not called after setting `bIsSprinting`.
- **Sprint is stuck on:** both branches tick the box; Completed must set it to false.
- **Speeds are doubled or halved:** an old lesson 6 `BP_SpeedZone` is still in the level
  and writing the speed directly.
