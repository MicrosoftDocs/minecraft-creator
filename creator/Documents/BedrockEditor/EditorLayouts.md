---
author: brian-schwartz
ms.author: brisch
title: Minecraft Bedrock Editor Layouts
description: "Create reusable layouts from structures, place linked instances, and bake them into blocks in Minecraft Bedrock Editor"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Layouts

Layouts let you arrange saved structures into reusable groups and place instances of those groups in your project. For example, combine a house, a garden, and a tree into a layout, and then place that layout in several locations.

Until you bake an instance, it remains linked to the layout. Baking converts the instance into world blocks and removes that link. Before baking, changes to the layout or its underlying structures update the linked instances, so you don't have to replace each copy manually.

![Animation showing structures arranged into a layout and placed together in the world](Media/GIFs/layouts.gif)

## Create a layout

1. Save the structures you want to reuse in the [Structures panel](EditorStructures.md).
1. Open **Layouts Management** from the Action Bar, or open it from the **Layouts** tool. If it isn't on your Action Bar, use **+** to add it.
1. Select **New Layout** to open the **Layout Editor**.
1. Choose an existing structure from the structure dropdown, position it with the cursor, and click to add it to the layout.
1. Add more structures as needed. Select a structure in the layout to reposition or mirror it, change which structure it uses, or remove it.

Layout changes are saved automatically; there's no separate save step.

![Animation showing structures positioned in the Layout Editor](Media/GIFs/create-layout.gif)

### Manage layout tags

Use the **Tags** pane in **Layouts Management** to add or edit tags for a layout. The panel refreshes changes made by other users while it's open.

### Layout Editor shortcuts

These shortcuts edit the selected structure inside the **Layout Editor**, not a placed layout instance in the world. Offset movements are one block per keypress.

| Action | Shortcut |
| :--- | :--- |
| Move along X (negative/positive) | **Left Arrow** / **Right Arrow** |
| Move along Z (negative/positive) | **Up Arrow** / **Down Arrow** |
| Move along Y (positive/negative) | **Page Up** / **Page Down** |
| Rotate 90 degrees clockwise | **R** |
| Mirror X / Z | **Ctrl+Shift+X** / **Ctrl+Shift+Z** |
| Deselect | **Ctrl+D** |
| Remove the selected structure | **Delete** |

## Place and edit instances

1. Select **Layouts** from the tool rail.
1. Set **Mode** to **Place** and choose a layout.
1. Click in the world to place an instance.

After placing one instance, the tool switches to **Edit** mode. Enable **Continuous Placement** to stay in **Place** mode and place multiple instances.

In **Edit** mode, select a placed instance to adjust its transform, rotate it, mirror it, or access its layout. Editing the shared layout updates its linked instances; changing one instance's placement changes that instance.

The **Layouts** tool and **Layouts Management** panel don't have default activation shortcuts. You can configure shortcuts in [Keyboard Settings](EditorKeyboardInputs.md).

## Bake an instance into blocks

Baking writes an instance into the world as blocks and removes its link to the layout. Later changes to the layout or its structures no longer update that baked copy.

1. In the **Layouts** tool's **Edit** mode, select an instance.
1. Select **Bake**.
1. Review the **Bake Layout Instance** confirmation before continuing.

> [!WARNING]
> Manually baking a layout instance can't be undone. Export a **Backup Editor Project** before baking if you need to preserve an editable, linked version.

![Animation showing a linked layout instance converted into world blocks](Media/GIFs/bake-layout.gif)

The animation uses an earlier confirmation label. The command is **Bake** and the confirmation is **Bake Layout Instance**.

### Bake all layouts

In **Layouts Management**, select **Bake All Layouts**, review the confirmation, and select **Bake All** to continue.

During **Bake All**, select **Stop** in the progress dialog to end the operation after the current instance finishes. Instances that have already been baked remain baked; stopping doesn't undo them.

![Confirming Bake All Layouts and showing the progress dialog with its Stop button before baking completes](Media/GIFs/layouts-bake-all-stop.gif)

## Export a project that contains layouts

World exports contain baked layout instances so that players can use them outside Editor. Your working project retains its editable, linked instances after export.

Select **File** > **Export**, and then choose **Backup Editor Project** to preserve the editable project without baking its layouts. For export types and the differences between playable worlds and project backups, see [Editor Workflow](EditorWorkflow.md).
