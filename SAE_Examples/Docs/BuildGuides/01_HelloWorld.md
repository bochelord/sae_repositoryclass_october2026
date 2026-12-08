# 1. Hello World

**Goal:** an object in the level that prints a message when the game starts.

**You will learn:** what a Blueprint class is, the Event Graph, an event, an execution
wire, and the difference between a Blueprint and its copies in the level.

## Build

1. In `SAE/01_HelloWorld`, right-click > **Blueprint Class** > **Actor**.
   Name it `BP_HelloWorld`.
2. Double-click to open it.
3. In the **Components** panel click **Add** and choose **Cube**, so the actor is
   visible in the level.
4. Go to the **Event Graph** tab.

## Graph

```
Event BeginPlay -> Print String
```

- Drag from the white pin of **Event BeginPlay**, release, and type `Print String`.
- In the **In String** box type `Hello from SAE`.

Compile and Save.

## Place it

Drag `BP_HelloWorld` from the Content Drawer into the level.

## Test

Press **Play**. The message appears in the top-left corner for two seconds.

## Things to try

- Drag a second copy into the level. The message prints twice: one Blueprint, two
  instances.
- Expand the Print String node (small arrow at the bottom) and change **Duration** and
  **Text Color**.
- Replace BeginPlay with **Event Tick**. The message now prints every frame. Put
  BeginPlay back afterwards.

## Common mistakes

- **Nothing prints:** the white wire is not connected, or the Blueprint was not placed
  in the level.
- **The event looks greyed out:** the ghost BeginPlay node is fine to use; it becomes
  solid once something is wired to it.
