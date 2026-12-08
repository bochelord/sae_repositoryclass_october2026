# 7. Sprint key

**Goal:** hold Left Shift to run faster.

**You will learn:** how the keyboard reaches a Blueprint in Unreal 5: an Input Action,
a Mapping Context, and the Started and Completed pins.

## The idea

Unreal separates *what the player wants to do* from *which key does it*:

- An **Input Action** is the intention, for example "sprint".
- An **Input Mapping Context** is the list that says which key triggers which action.
- The Blueprint listens for the action, not the key. Changing the key later needs no
  Blueprint change.

Open `IMC_Default` to see this for the existing controls: W, A, S, D all feed `IA_Move`.

## Build

1. In `SAE/07_SprintKey`, right-click > **Input > Input Action**. Name it `IA_Sprint`.
   Open it and check **Value Type** is **Digital (bool)**.
2. Open `IMC_Default`. Click the **+** next to **Mappings**, choose `IA_Sprint`, then
   click the keyboard icon and press **Left Shift**.
3. Open `BP_ThirdPersonCharacter` and add two variables:

| Name | Type | Default |
|---|---|---|
| `WalkSpeed` | Float | 500 |
| `SprintSpeed` | Float | 1000 |

## Graph

In the character's Event Graph, right-click and search for `IA_Sprint`. Choose the
entry under **Enhanced Action Events**.

```
EnhancedInputAction IA_Sprint (Started)   -> Set Max Walk Speed
EnhancedInputAction IA_Sprint (Completed) -> Set Max Walk Speed
```

- Drag the **Character Movement** component into the graph and drag from it for
  **Set Max Walk Speed**.
- On **Started** the value is `SprintSpeed`; on **Completed** it is `WalkSpeed`.

The pins mean: **Started** fires once when the key goes down, **Triggered** fires every
frame while it is held, **Completed** fires once when it is released.

## Test

Press Play, run, and hold Left Shift. Release it to slow down again.

## The quick version

For a first experiment you can skip the Input Action: in the character's Event Graph,
right-click and search for `Left Shift` under **Keyboard Events**. It has **Pressed**
and **Released** pins and works straight away. It is fine for testing, but the key is
then fixed inside the Blueprint, which is why real projects use Input Actions.

Keyboard events only fire in the Blueprint the player controls. In an ordinary Actor
you must first set **Auto Receive Input** to **Player 0** in its Class Defaults.

## Things to try

- Add a second mapping for `IA_Sprint` on a gamepad button. No Blueprint change needed.
- Make an `IA_Interact` on the E key that prints "Interact". Lesson 8 can use it.
- Drain a `Stamina` variable while sprinting, using the **Triggered** pin.

## A conflict to notice

Lesson 6's speed zone restores the speed it saw on entry. If you enter mud while
sprinting and release Shift inside it, you leave the mud at sprint speed. Ask the class
why, and what would fix it. The fix is built in [lesson 6b](06b_SpeedZones_Robust.md)
and [lesson 7b](07b_SprintKey_Robust.md).

## Common mistakes

- **Nothing happens:** the mapping was added to a different Mapping Context than the
  one the game adds at start.
- **Sprint never stops:** the second node is wired to **Triggered** or left off
  **Completed**.
- **IA_Sprint is not in the search:** search with **Context Sensitive** ticked, inside
  the character Blueprint, after saving the Input Action.
