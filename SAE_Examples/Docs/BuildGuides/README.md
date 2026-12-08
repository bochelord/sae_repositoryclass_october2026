# SAE Examples: Blueprint build guides

Eight small Blueprints for an intro class to visual scripting in Unreal Engine 5.8.
Each one shows a single idea, has no parent class, and is built from scratch in the editor.

Do the setup first, then the lessons in order: later lessons reuse earlier ones.

| # | Guide | Idea | Time |
|---|---|---|---|
| 0 | [Project setup](00_Setup.md) | Third person character, level, folders | 15 min |
| 1 | [Hello World](01_HelloWorld.md) | Actor Blueprint, BeginPlay, Print String | 10 min |
| 2 | [Blinking light](02_BlinkingLight.md) | Variables, maths, Branch, Tick | 20 min |
| 3 | [Door](03_Door.md) | Overlap events, Cast, Timeline | 30 min |
| 4 | [Pickup](04_Pickup.md) | Overlap, changing a variable on the player, Destroy | 20 min |
| 5 | [Damage zone](05_DamageZone.md) | Health, a function, a lose condition | 25 min |
| 6 | [Speed and stop zones](06_SpeedZones.md) | Character Movement, slowing and stopping | 25 min |
| 7 | [Sprint key](07_SprintKey.md) | Keyboard input with an Input Action | 20 min |
| 8 | [Button opens door](08_ButtonOpensDoor.md) | One Blueprint talking to another | 25 min |

## Alternative path: the correct solution

Lessons 6 and 7 are deliberately simple and break when combined: overlapping zones or
sprinting through mud leave the player at the wrong speed. The alternative path fixes
both by making the character the only Blueprint that sets its own speed.

| # | Guide | Idea | Time |
|---|---|---|---|
| 6b | [Speed zones, the robust way](06b_SpeedZones_Robust.md) | One owner for a value, functions calling functions | 30 min |
| 7b | [Sprint key, the robust way](07b_SprintKey_Robust.md) | State plus one recalculation | 10 min |

Suggested order: 6, 7, show the bug, then 6b and 7b. Both versions stay in the project
so they can be compared.

## How this maps to the four class topics

- **Third person controller:** setup, then lessons 6 and 7 read and change it.
- **Detecting collisions:** lessons 3, 4, 5, 6 and 8.
- **Damage, speed, stopping:** lessons 5 and 6.
- **Keyboard:** lesson 7.

## Conventions used in every guide

- Blueprints are named `BP_Something` and live in `Content/SAE/NN_LessonName`.
- Boolean variables start with `b`, for example `bIsOn`.
- "Instance Editable" means the eye icon next to the variable is open, so the value
  can be changed per copy in the level.
- Node chains are written left to right with arrows. White execution wires are `->`.
  Data pins are described in the line below the chain.
- Compile and Save after every step. A green tick on Compile means no errors.

## Where the ideas come from

These are simplified rewrites of Epic's Content Examples project
(`Blueprint_Overview` and `Blueprint_Advanced` maps). The originals to compare against:

| Lesson | Content Examples original | What was removed |
|---|---|---|
| 1 | `BP_HelloWorld` | Nothing; it was already minimal |
| 2 | `BP_Variables`, `BP_FlowControl`, `BP_SimpleMath` | Dynamic materials, enum switch |
| 3 | `BP_Door` | Construction Script setup |
| 4 | `BP_Pickup_Parent` and its three children | Inheritance, event dispatcher |
| 5 | `BP_Pickup_Child_Health` | Apply Damage pipeline |
| 6 | No equivalent | |
| 7 | The nine `BP_EnhancedInput_CowDemo_*` Blueprints | Modifiers, trigger states, injection |
| 8 | `BP_Button_*` and `BP_Double_Doors` | Interfaces, dispatchers |

## Status

Lessons 1, 2 and 3 exist in the project as working Blueprints, built by the scripts in
`Tools/` and checked by running the test maps in `Content/SAE/Maps` as a game:

- `BP_HelloWorld` prints its message on BeginPlay.
- `BP_BlinkingLight` was seen on, off, on at the expected times.
- `BP_Door` swings to 90 degrees after a character enters its trigger. It uses
  FInterp To on Tick, not a Timeline; see lesson 3.

- `BP_Temp3rdPersonCharacter` (stand-in for Epic's third person character, see
  [setup](00_Setup.md)) was spawned by `BP_TempGameMode` and moved with W, turned with D
  and jumped with Space, using simulated key presses. Mouse look was not tested.

Lessons 4 to 8 also exist as working Blueprints (`Tools/make_lessons_4_8.py`, with the
character side in `Tools/make_temp_character.py`). Each was checked by running its demo
level as a game with simulated key presses:

- `BP_Pickup`: Score printed 1, 2, 3, 4, 5, then 15 after the Value 10 coin.
- `BP_DamageZone`: Health printed 75 after one step on the plate. The restart at 0 and
  the healing plate were not run.
- `BP_SpeedZone` and `BP_StopZone`: Max Walk Speed went 500, 150, 500, 1200, 500, then
  the character froze for two seconds and walked on.
- `BP_SpeedZone_Robust` with the robust character, sprinting: 1000, 300 in mud, 600 in
  the overlap, 2000 on the boost pad, 1000 after, 500 on releasing Shift.
- Sprint (lesson 7): 1000 while Left Shift is held, 500 after.
- `BP_Button` and `BP_Door_Lesson8`: the door was open in the screenshot taken with the
  character standing on the button. Stepping off was not run.

Every lesson has a demo level in `Content/SAE/Maps` to open and Play: `L_Demo_01_HelloWorld`
to `L_Demo_08_ButtonOpensDoor`, with lessons 6b and 7b together in `L_Demo_06b_07b_Robust`
(that level uses `BP_TempGameMode_Robust`). They are built by `Tools/make_demo_maps.py`;
screenshots from real runs are in `Docs/DemoScreenshots`. `Tools/build_all.py` runs the
character, lesson 4 to 8 and demo level scripts in order.

`Content/SAE/Tests` and the `L_Test_*` maps are test fixtures, not class material.

The written steps themselves have not been followed click by click in the 5.8 editor. Menu and asset names from the Third Person content pack may differ slightly
between engine versions; where that is likely, the guide says so.
