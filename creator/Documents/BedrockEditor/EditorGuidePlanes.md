---
author: rpoerschke
ms.author: ropoer
title: Minecraft Bedrock Editor Guide Planes
description: "Create shared reference planes for positioning and building in Minecraft Bedrock Editor"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Guide Planes

Guide planes provide reference surfaces that Editor tools can target, including Air blocks. Use them to build at a particular height or align work to a vertical plane without needing to place temporary blocks.

![Moving a horizontal guide plane and building blocks along it](Media/GIFs/guide-planes-building.gif)

Guides are shared within the project and saved separately for each dimension.

## Create a guide plane

1. Select **View** > **Guide Planes**, or add **Guide Planes** to the Action Bar and open it there. **Guide Planes** isn't a tool-rail button.
1. Under **Add Guide Plane**, choose a type:

   | Type | Orientation | Position control |
   | :--- | :--- | :--- |
   | **Global Horizontal** | Parallel to the X-Z plane | **Y Position** |
   | **Global Vertical X** | Parallel to the Y-Z plane | **X Position** |
   | **Global Vertical Z** | Parallel to the X-Y plane | **Z Position** |

1. The new guide appears in front of you. Expand its entry in **Guides** and give it a recognizable **Name**.
1. Set its position with the coordinate control or drag its move gizmo (the arrow handle shown on the guide). Position adjustments snap to half-block increments. A horizontal guide's height is limited to the current dimension's height range.

You can have up to six guide planes in a dimension.

![Creating a horizontal guide, renaming it, and adjusting its height in the Guide Planes panel](Media/GIFs/guide-planes-settings.gif)

## Build against a guide

Activate the editing tool you want to use, then point its cursor at the guide. Editor targets the nearest visible guide under the cursor if the guide is closer than a block or displayed entity. A closer block or entity still takes precedence.

A guide can also provide a target where there aren't any blocks. The tool's usual block or face targeting still applies.

> [!NOTE]
> When a tool constrains the cursor to movement along an axis, it doesn't use guide-plane targeting.

## Adjust appearance and visibility

Use the controls beside an entry in **Guides** to change its color or visibility. Expand an entry to edit its name, position, or tags.

Under **Render Settings**:

- **Hide All Guides** hides the guides together.
- **Grid Size** changes the visual grid for all guides. Choose **None**, **1**, **4**, **8**, or **16**. The default is **16**.

**Grid Size** controls the displayed grid, not the spacing at which tools place blocks.

Hidden guides don't intercept the cursor. Closing the **Guide Planes** panel doesn't hide the guides; use their visibility controls when you want tools to target the world without them.

## Keyboard shortcuts

Press **Ctrl+;** in the viewport to toggle guide visibility. Opening the panel doesn't have a default shortcut. To assign one, use [Keyboard Settings](EditorKeyboardInputs.md).