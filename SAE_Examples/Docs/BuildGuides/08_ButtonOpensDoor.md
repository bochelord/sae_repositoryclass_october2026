# 8. Button opens door

**Goal:** a floor button that opens a door somewhere else in the level.

**You will learn:** custom events, object reference variables, picking a target in the
level, and Is Valid. This is the simplest form of one Blueprint talking to another.

This lesson changes `BP_Door` from lesson 3.

The finished version in the project is a separate Blueprint,
`SAE/08_ButtonOpensDoor/BP_Door_Lesson8`, so the lesson 3 door stays as it was. Like the
scripted lesson 3 door it uses FInterp To on Tick, not a Timeline: `OpenDoor` and
`CloseDoor` set `bIsOpen` where this guide plays or reverses `TL_Open`.

## Part A: make the door controllable

Open `BP_Door`.

1. Add a variable `bAutomatic`, type **Boolean**, default `true`, Instance Editable.
2. In the Event Graph, right-click > **Add Custom Event**. Create two: `OpenDoor` and
   `CloseDoor`.
3. Rewire so the timeline is driven by the custom events:

```
OpenDoor  -> TL_Open (Play)
CloseDoor -> TL_Open (Reverse)

On Component Begin Overlap (Trigger) -> Cast To Character -> Branch -> OpenDoor
On Component End Overlap (Trigger)   -> Cast To Character -> Branch -> CloseDoor
```

- Both Branch nodes use `bAutomatic` as the condition and continue from **True**.
- To call a custom event, right-click and search for its name.

Compile, Save and test: existing doors must still work exactly as before.

## Part B: build the button

1. In `SAE/08_ButtonOpensDoor`, create an **Actor** Blueprint named `BP_Button`.
2. Components:
   - **Cylinder** named `Mesh`, scale 1, 1, 0.1.
   - **Box Collision** named `Trigger`, **Box Extent** 50, 50, 50,
     location 0, 0, 50.
3. Variable `TargetDoor`: for the type, search `BP_Door` and choose
   **Object Reference**. Make it Instance Editable.

### Graph

```
On Component Begin Overlap (Trigger) -> Cast To Character -> Is Valid -> Open Door
On Component End Overlap (Trigger)   -> Cast To Character -> Is Valid -> Close Door
```

- **Is Valid:** use the one with execution pins (the **?** icon). Input Object =
  `TargetDoor`. Continue from **Is Valid**.
- **Open Door / Close Door:** drag from a **Get TargetDoor** node and search for the
  event name.

## Connect them in the level

1. Place a `BP_Door` and untick **Automatic** in its Details panel.
2. Place a `BP_Button` a few metres away.
3. Select the button. In the Details panel find **Target Door** and either choose the
   door from the dropdown or use the eyedropper and click the door in the viewport.

## Test

Stand on the button: the far door opens. Step off: it closes.

## Why Is Valid

`TargetDoor` is empty until someone sets it in the level. Calling an event on an empty
reference causes an "Accessed None" error. Is Valid checks first.

## Things to try

- One button, two doors: add a second reference variable, or change `TargetDoor` to an
  **Array** and use **For Each Loop**.
- Keep the door open: remove the End Overlap chain.
- Require a key press: use `IA_Interact` from lesson 7 so the button only works while
  the player is inside the trigger and presses E.

## Where to go next

This is direct communication: the button must know exactly what a `BP_Door` is. Unreal
has two looser ways, both shown in the Content Examples `Blueprint_Communication` map:

- **Blueprint Interfaces:** the button says "activate" to anything that understands it.
- **Event Dispatchers:** the button announces "I was pressed" and anyone can listen.

## Common mistakes

- **"Accessed None" errors:** the button's Target Door was not set in the level.
- **The door opens on its own as well:** **Automatic** is still ticked on that door.
- **Open Door is not found:** the door Blueprint was not compiled after adding the
  custom events, or you dragged from the wrong variable.
