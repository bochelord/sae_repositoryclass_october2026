# 0. Project setup

**Goal:** a level you can press Play in and run around as a third person character.

The project starts empty: no character, no level, no game mode.

## Stand-in character (already in the project)

Until Epic's Third Person pack is added, the project has a stand-in in
`Content/SAE/TempCharacter`, and it is already the project's default game mode.
Wherever a later guide uses an Epic name, use the stand-in's name:

| Guides say | Stand-in |
| --- | --- |
| `BP_ThirdPersonCharacter` | `BP_Temp3rdPersonCharacter` |
| `BP_ThirdPersonGameMode` | `BP_TempGameMode` |
| `IMC_Default` | `IMC_TempDefault` |
| `IA_Move`, `IA_Look`, `IA_Jump` | `IA_TempMove`, `IA_TempLook`, `IA_TempJump` |

The stand-in already contains the finished character side of the later lessons: `Score`
(lesson 4), `Health` and `ChangeHealth` (lesson 5), and sprint on Left Shift with
`WalkSpeed` and `SprintSpeed` (lesson 7; the Input Action is `SAE/07_SprintKey/IA_Sprint`).
To have students build those parts themselves, start them from a copy without them, or
from Epic's character.

A second stand-in, `BP_Temp3rdPersonCharacter_Robust` (spawned by `BP_TempGameMode_Robust`),
has the lesson 6b and 7b speed system instead: `UpdateSpeed`, `ApplySpeedModifier`,
`RemoveSpeedModifier` and a sprint key that only sets `bIsSprinting`. Both exist so the
direct and the robust versions can be shown side by side.

It is a cylinder with a nose (so you can see which way it faces), a camera boom and
WASD, mouse look and Space to jump. It has no mesh or animation. With the stand-in you
can skip steps 1 and 4 below. When you add Epic's pack, change **Default GameMode** in
step 4 to `BP_ThirdPersonGameMode`; the names do not clash.

## 1. Add the third person character

1. Open `SAE_Examples.uproject`.
2. Open the Content Drawer (Ctrl+Space).
3. Click **Add > Add Feature or Content Pack**.
4. On the **Blueprint** tab choose **Third Person**, then **Add to Project**.

You should now have, among others:

- `BP_ThirdPersonCharacter`: the player character.
- `BP_ThirdPersonGameMode`: says which character the player spawns as.
- `IMC_Default` and `IA_Move`, `IA_Look`, `IA_Jump`: the keyboard and mouse mappings.

Use the Content Drawer search box to find them; the folders they land in vary a little
between engine versions.

## 2. Create the lesson folders

In `Content`, create a folder `SAE` and inside it:

```
SAE/Maps
SAE/01_HelloWorld
SAE/02_BlinkingLight
SAE/03_Door
SAE/04_Pickup
SAE/05_DamageZone
SAE/06_SpeedZones
SAE/07_SprintKey
SAE/08_ButtonOpensDoor
```

## 3. Create the playground level

1. **File > New Level > Basic**, then **Create**.
2. **File > Save Current Level As**, into `SAE/Maps`, named `L_Playground`.
3. Select the floor and scale it up (for example X 10, Y 10) so there is room for
   eight exhibits.
4. Check there is a **Player Start** in the level. If not, add one from the
   **Place Actors** panel.

## 4. Tell the project to use them

**Edit > Project Settings > Maps & Modes**:

- **Default GameMode:** `BP_ThirdPersonGameMode`
- **Editor Startup Map:** `L_Playground`
- **Game Default Map:** `L_Playground`

## Test

Press **Play**. You should spawn as the mannequin and be able to move with WASD, look
with the mouse and jump with Space.

## If it does not work

- **You fly around as a camera with no body:** the game mode is not set. Recheck step 4,
  or set **GameMode Override** in **Window > World Settings**.
- **You fall through the world:** the Player Start is below the floor. Move it up.
- **The character does not move:** the mapping context is not being added. Open
  `BP_ThirdPersonCharacter` (or the player controller that came with the pack) and look
  for an **Add Mapping Context** node after BeginPlay that uses `IMC_Default`.

## Optional but recommended

Put the project under version control before the class starts, so a broken Blueprint
can be rolled back.
