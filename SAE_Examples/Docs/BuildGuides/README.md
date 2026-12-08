# SAE Examples: Blueprint build guides

Eight small Blueprints for an intro class to visual scripting in Unreal Engine 5.8.
Each one shows a single idea, has no parent class, and is built by hand in the editor.
A finished sample of each is included as a starting point; see
[Samples in the project](#samples-in-the-project).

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

## Samples in the project

The guides are meant to be followed by hand in the editor. The project also contains a
finished sample of every lesson, to open, read and use as a starting point or as a
reference when your own version does not behave.

| Lesson | Sample Blueprints | Demo level (`Content/SAE/Maps`) |
|---|---|---|
| 1 | `01_HelloWorld/BP_HelloWorld` | `L_Demo_01_HelloWorld` |
| 2 | `02_BlinkingLight/BP_BlinkingLight` | `L_Demo_02_BlinkingLight` |
| 3 | `03_Door/BP_Door` | `L_Demo_03_Door` |
| 4 | `04_Pickup/BP_Pickup` | `L_Demo_04_Pickup` |
| 5 | `05_DamageZone/BP_DamageZone` | `L_Demo_05_DamageZone` |
| 6 | `06_SpeedZones/BP_SpeedZone`, `BP_StopZone` | `L_Demo_06_SpeedZones` |
| 6b, 7b | `06_SpeedZones/BP_SpeedZone_Robust` | `L_Demo_06b_07b_Robust` |
| 7 | `07_SprintKey/IA_Sprint` | `L_Demo_07_SprintKey` |
| 8 | `08_ButtonOpensDoor/BP_Button`, `BP_Door_Lesson8` | `L_Demo_08_ButtonOpensDoor` |

Open a demo level and press Play to see the sample working. Screenshots of each level
are in `Docs/DemoScreenshots`.

### Working alongside the samples

- To build a lesson yourself without losing the sample, give yours a different name,
  for example `BP_Door_Mine`, and place it in the demo level next to the sample.
- The player is a stand-in character, `TempCharacter/BP_Temp3rdPersonCharacter` (see
  [setup](00_Setup.md)). It already contains the character side of lessons 4, 5 and 7:
  `Score`, `Health`, `ChangeHealth` and the sprint key. Open it to read them, or build
  them yourself on a copy.
- `BP_Temp3rdPersonCharacter_Robust` is the same character with the lesson 6b and 7b
  speed system. `L_Demo_06b_07b_Robust` uses it through `BP_TempGameMode_Robust`.

### Where a sample differs from its guide

- **Lessons 3 and 8, the doors:** the samples use FInterp To on Tick, not a Timeline.
  The guides build the Timeline version; see lesson 3.
- **Lesson 8:** the sample door is a separate Blueprint, `BP_Door_Lesson8`, so the
  lesson 3 door stays as it was. The guide changes `BP_Door` directly.
- **Character names:** the guides say `BP_ThirdPersonCharacter`, `IMC_Default` and
  `IA_Move`, the names in Epic's Third Person pack. The samples use the stand-in names
  listed in [setup](00_Setup.md).

### What has been checked

Each sample was run in its demo level:

- `BP_HelloWorld` prints its message on BeginPlay.
- `BP_BlinkingLight` turns on and off at its Blink Interval.
- `BP_Door` swings to 90 degrees when the character walks up to it.
- `BP_Pickup`: Score printed 1, 2, 3, 4, 5, then 15 after the Value 10 coin.
- `BP_DamageZone`: Health printed 75 after one step on the plate. The restart at 0 and
  the healing plate were not run.
- `BP_SpeedZone` and `BP_StopZone`: Max Walk Speed went 500, 150, 500, 1200, 500, then
  the character froze for two seconds and walked on.
- `BP_SpeedZone_Robust` with the robust character, sprinting: 1000, 300 in mud, 600 in
  the overlap, 2000 on the boost pad, 1000 after, 500 on releasing Shift.
- Sprint (lesson 7): 1000 while Left Shift is held, 500 after.
- `BP_Button` and `BP_Door_Lesson8`: the door opens with the character standing on the
  button. Stepping off was not run.
- The stand-in character moves with W A S D and jumps with Space. Mouse look was not
  checked.

`Content/SAE/Tests` and the `L_Test_*` maps are test fixtures, not class material.

The written steps in the guides have not been followed click by click in the 5.8
editor. Menu and asset names may differ slightly between engine versions; where that is
likely, the guide says so.