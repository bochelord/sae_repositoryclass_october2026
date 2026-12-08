# 5. Damage zone

**Goal:** a hazard that takes health from the player, and restarts the level when
health reaches zero.

**You will learn:** writing your own function with an input, Clamp, calling a function
on another Blueprint, and a lose condition.

## Part A: health on the player

1. Open `BP_ThirdPersonCharacter`.
2. Add a variable `Health`, type **Float**, default `100`.
3. In the **My Blueprint** panel click **+** next to **Functions**. Name it
   `ChangeHealth`.
4. Select the purple function entry node. In the Details panel add an **Input** named
   `Amount`, type **Float**.

### ChangeHealth graph

```
ChangeHealth -> Set Health -> Print String -> Branch
                                               True -> Open Level (by Name)
```

- **Set Health:** the new value is `Health + Amount`, passed through a
  **Clamp (Float)** node with Min `0` and Max `100`.
- **Print String:** **Append** `Health: ` and the new value.
- **Branch:** condition `Health <= 0`.
- **Open Level (by Name):** connect a **Get Current Level Name** node to
  **Level Name**. This reloads the level, which resets everything.

Compile and Save.

## Part B: build the zone

1. In `SAE/05_DamageZone`, create an **Actor** Blueprint named `BP_DamageZone`.
2. Components:
   - **Cube** named `Mesh`, scale 2, 2, 0.1, so it looks like a floor plate.
     Set **Collision Presets** to **NoCollision**.
   - **Box Collision** named `Trigger`, **Box Extent** 100, 100, 50,
     location 0, 0, 50.
3. Variable `Damage`, type **Float**, default `25`, Instance Editable.

### Zone graph

```
On Component Begin Overlap (Trigger)
  -> Cast To BP_ThirdPersonCharacter
  -> Change Health
```

- **Change Health:** drag from the blue **As BP Third Person Character** pin.
  **Amount** is `Damage * -1`.

## Test

Place the zone and step onto it four times. Health prints 75, 50, 25, 0 and the level
restarts.

## Things to try

- Make a healing pad: place a second zone and set **Damage** to `-25`. Health stops at
  100 because of the Clamp.
- Hurt the player for as long as they stand on it: use **Set Timer by Event** with
  **Looping** ticked on Begin Overlap, and **Clear and Invalidate Timer by Handle** on
  End Overlap.
- Give the plate a red material so players can see the danger.

## Going further

Unreal has a built-in damage pair: **Apply Damage** on the thing that hurts, and
**Event AnyDamage** on the thing that gets hurt. It does the same job as `ChangeHealth`
without the Cast, and is the usual approach in larger projects. Content Examples uses it
in `BP_Pickup_Child_Health`.

## Common mistakes

- **Health goes up when it should go down:** the `* -1` is missing.
- **The level restarts immediately:** the Branch is wired from the wrong value, or
  `Health` has a default of 0.
- **Change Health does not appear in the search:** the character Blueprint was not
  compiled after adding the function.
