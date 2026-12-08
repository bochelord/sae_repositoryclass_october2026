# 4. Pickup

**Goal:** a coin that adds to the player's score and disappears when touched.

**You will learn:** reaching into another Blueprint after a Cast, changing a variable
that lives on the player, building a text message, and Destroy Actor.

## Part A: give the player a score

1. Open `BP_ThirdPersonCharacter`.
2. Add a variable `Score`, type **Integer**, default `0`.
3. Compile and Save.

## Part B: build the pickup

1. In `SAE/04_Pickup`, create an **Actor** Blueprint named `BP_Pickup`.
2. Components:
   - **Sphere** named `Mesh`, scale 0.4. In its Details panel set
     **Collision Presets** to **NoCollision**, so the player does not bump into it.
   - **Sphere Collision** named `Trigger`, **Sphere Radius** `60`.
   - **Rotating Movement**. This spins the actor with no nodes at all.
3. Variable `Value`, type **Integer**, default `1`, Instance Editable.

## Graph

Create **On Component Begin Overlap** for `Trigger`.

```
On Component Begin Overlap (Trigger)
  -> Cast To BP_ThirdPersonCharacter
  -> Set Score
  -> Print String
  -> Destroy Actor
```

- **Cast To BP_ThirdPersonCharacter:** Object = **Other Actor**.
- **Set Score:** drag from the blue **As BP Third Person Character** pin and type
  `Set Score`. The new value is `Score + Value`: drag from the same blue pin for
  **Get Score**, add a **+** node, and connect your own `Value`.
- **Print String:** use an **Append** node with A = `Score: ` and B = the new score,
  taken from the output pin on the right of **Set Score**.
  The integer converts to text automatically when you connect it.
- **Destroy Actor:** leave Target as **self**.

## Test

Place five pickups in a line and run through them. The score counts up to 5 and each
coin disappears.

## Things to try

- Select one pickup in the level and set **Value** to `10`. Make it bigger so it looks
  special.
- Play a sound before destroying: **Play Sound at Location**, using
  **Get Actor Location**.
- Why does the Cast matter here? Without it there is no way to reach `Score`: Other
  Actor could be anything, and only the character has that variable.

## Common mistakes

- **Set Score cannot be found:** you dragged from Other Actor, not from the blue
  **As BP Third Person Character** pin of the Cast.
- **The message shows one more than the real score:** Print String is reading the **+**
  node. That node is recalculated when Print String runs, after Score was already
  raised. Take the value from the output pin on the right of **Set Score** instead.
- **The score is always 1:** the + node adds `Value` to nothing. It must add to
  **Get Score** from the character.
- **The player gets blocked by the coin:** the mesh still has collision. Set it to
  NoCollision.
