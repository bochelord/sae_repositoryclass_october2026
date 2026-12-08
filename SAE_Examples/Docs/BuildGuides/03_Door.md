# 3. Door

**Goal:** a door that swings open when the player walks up to it and closes when they
walk away.

**You will learn:** collision components, Begin and End Overlap events, Cast To (is this
the player?), and a Timeline for smooth movement.

## Two versions

The `BP_Door` already in the project was built by script
(`Tools/make_lessons_2_3.py`). Scripts cannot create Timeline tracks, so that door has
no Timeline: every Tick it moves a `CurrentAngle` variable towards `OpenAngle` or `0`
with **FInterp To**, and applies it to the `Hinge`. It has the same components and the
same overlap events as below.

This guide builds the Timeline version by hand. To keep both, name yours
`BP_Door_Timeline`. Comparing the two is a good exercise: Tick runs every frame forever,
the Timeline only runs while the door is moving.

## Build

1. In `SAE/03_Door`, create an **Actor** Blueprint named `BP_Door`.
2. Add these components. The indentation shows what is attached to what: drag one
   component onto another to attach it.

```
DefaultSceneRoot
  Hinge        (Scene)
    DoorMesh   (Cube)
  Trigger      (Box Collision)
```

3. Set the values in the Details panel:

| Component | Location | Scale / Extent |
|---|---|---|
| `Hinge` | 0, 0, 0 | |
| `DoorMesh` | 0, 50, 100 | Scale 0.1, 1.0, 2.0 |
| `Trigger` | 0, 50, 100 | Box Extent 150, 100, 100 |

The door rotates around the `Hinge`, which sits at the door's edge. Rotating the cube
itself would spin it around its centre.

## Timeline

1. In the Event Graph, right-click and add **Add Timeline**. Name it `TL_Open`.
2. Double-click it. Click **Track > Add Float Track** and name the track `Alpha`.
3. Set **Length** to `1.0`.
4. Right-click in the track and **Add Key** twice: time `0` value `0`, and time `1`
   value `1`.

## Graph

Select `Trigger`, and in the Details panel under **Events** click the **+** next to
**On Component Begin Overlap** and **On Component End Overlap**.

```
On Component Begin Overlap (Trigger) -> Cast To Character -> TL_Open (Play)
On Component End Overlap (Trigger)   -> Cast To Character -> TL_Open (Reverse)

TL_Open (Update) -> Set Relative Rotation (Hinge)
```

- **Cast To Character:** connect **Other Actor** from the overlap event to the
  **Object** pin. Use the top execution pin (success) to continue; leave
  **Cast Failed** empty.
- **Set Relative Rotation:** drag `Hinge` into the graph, drag from it and choose
  **Set Relative Rotation**. Right-click the **New Rotation** pin and
  **Split Struct Pin**. Feed **Z (Yaw)** with a **Lerp** node: A = `0`, B = `90`,
  Alpha = the `Alpha` pin of the timeline.

## Test

Place the door in the level and walk into the trigger box. The door opens over one
second and closes when you leave.

## Things to try

- Add an Instance Editable Float `OpenAngle` and use it for the Lerp's B value. Place a
  second door that opens the other way with `-90`.
- Change the timeline length to 0.3 for a snappy door.
- In the timeline, make the curve ease in and out: select both keys, right-click,
  **Auto**.

## Common mistakes

- **The door stays shut when the player starts the level already inside the trigger:**
  Begin Overlap only fires when something moves in. Start the player outside.
- **Nothing happens on overlap:** the event was created for `DoorMesh`, not `Trigger`.
- **The door opens for anything:** the Cast is missing, so any object triggers it.
- **The door spins around its middle:** `DoorMesh` is not attached under `Hinge`, or its
  Y location is 0.
- **The door jumps instead of swinging:** the rotation is wired to **Finished** on the
  timeline, not **Update**.
