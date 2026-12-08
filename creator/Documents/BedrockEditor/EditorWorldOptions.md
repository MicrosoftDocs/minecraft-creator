---
author: brian-schwartz
ms.author: brisch
title: Minecraft Bedrock Editor World Options
description: "An overview of the World Options in Minecraft Bedrock Editor"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Editor World Options

World Options gives you quick, menu-driven controls for common world state tasks while editing, pausing entities, switching dimensions, testing your world, adjusting time of day, opening the Navigation Panel, and changing weather.


## Pause entities

Toggles entity simulation on or off. When paused (on), entities stop moving and the AI is suspended. Pausing entities can be useful for precise placement and taking screenshots. Unpause entities to resume normal behavior.


## Change dimension

Changes the active editing dimension. Go here to switch to the Nether or the End.

> [!NOTE]
> You start in the Overworld by default. 


## Test World

Opens the Test World panel, where you can test your Editor project as a playable Minecraft world. While you are playing, you can press **Esc** and click **Return to Editor** at any time to end your test and resume editing your project. Gameplay changes made while testing aren't saved to your project. Annotation comments are an exception: comments made during testing can persist when you return to Editor.

> [!Note]
> Test World is available when hosting a local single-player project. It isn't available while editing a project hosted on Realms or a Bedrock Dedicated Server.

Run `/reload all` while testing to reload Test World content without requiring a separate vanilla client connection.

![Test Settings panel with Advanced Settings expanded and Keep Annotations enabled](Media/test-world-keep-annotations.png)

- ### Keep Annotations

    Enabled by default. Keeps annotations available while testing. See [Annotations](EditorAnnotations.md) for comment and collaboration workflows.

- ### Game Mode
    
    Choose Survival, Creative, or Adventure.

- ### Difficulty

    Choose from Peaceful, Easy, Normal, or Hard.

- ### Spawn at Current Location

    If unchecked, the player spawns at the world's default spawnpoint.

- ### Show Coordinates

    Displays your current position while testing.
    
- ### Advanced Settings

    - **Daylight Cycle**

        Normal, Always Day, or LockTime.

     - **Time of Day**

        Choose Default, Day, Noon, Sunset, Night, Midnight, or Sunrise, or Custom.

    - **Custom Time** 

        This will be enabled if you choose Custom from the Time of Day option and lets you set an exact time.

    - **Weather Cycle**

        Toggle on or off.


## Time of Day Settings

Opens **Time Settings**, where you can:

- Set the **Clock Type** (24hr, 12hr, or Minecraft Clock).

- Choose whether the **Daylight Cycle** will be locked in the current position, always daytime, or proceed normally.

- Set the time of day to one of the available presets or use the slider to set a custom time.


## Navigation Panel

Contains a toggle that reveals a bird's-eye view minimap that you can click to teleport to specific coordinates. Hover over the map to see user-friendly biome and block names.

You can add markers to locations in your world, and they'll appear as colored flags in **Stored Locations**. Locations are stored separately for each dimension and shared with all clients in the project. In the Nether, the minimap scans below the bedrock ceiling so useful terrain is visible.

## Annotations

Select **World** > **Annotations** to open **Annotation Management** and organize shared text, drawings, and comments. Use the **Annotations** tool to place and edit them in the world. See [Annotations](EditorAnnotations.md).


## Weather

This option lets you instantly change the weather in your project to Clear, Rain, or Thunder.

> [!NOTE]
> If **Weather Cycle** is enabled, the weather will continue cycling after your change.


## Try it: Test a world

1. After selecting the options you want, open World Options and choose **Test World**.

2. Select a Game mode, Difficulty, and adjust Advanced Settings as needed.

3. Click Test World to render your test. 

4. Whenever you're done testing your world, press **Esc**. From here, you can choose to **Resume Testing** or to **Return to Editor**.
