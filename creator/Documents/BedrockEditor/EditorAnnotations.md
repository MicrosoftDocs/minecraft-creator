---
author: rpoerschke
ms.author: ropoer
title: Minecraft Bedrock Editor Annotations
description: "Add shared text, drawings, and comments to your Minecraft Bedrock Editor project"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Annotations

Use annotations to plan builds, mark areas that need work, and leave feedback for other creators in your project. Annotations are shared between players, so your team can use text, drawings, and comments to communicate in the world.

![Text marking an encounter area and a freehand arrow drawn over the terrain](Media/GIFs/annotations-drawing.gif)

## Open Annotations

Select **Annotations** from the tool rail, or press **Ctrl+Shift+A**. To open **Annotation Management**, select **World** > **Annotations**, use the **Annotations** Action Bar entry, or press **Ctrl+Alt+Shift+A**. You can also select **Open Management Panel** in the tool.

## Place an annotation

1. Select **Place** mode.
1. Choose an annotation type:
   - **Text**: Place a text note in the world.
   - **Drawing**: Draw freehand lines on solid blocks to mark routes, boundaries, or areas of interest.
   - **Comment**: Leave feedback at a location. Comments can also be placed while using **Crosshair Mode** or **Test World**.
1. Configure the text or drawing settings for the type you chose.
1. For **Text** or **Comment**, click in the world to place the annotation. For **Drawing**, click-and-drag over solid blocks to draw a line.

**Auto Edit** is enabled by default. After placement, the tool switches to **Edit** so you can adjust the annotation. For drawings, you can continue adding line segments. Turn **Auto Edit** off when you want to keep placing separate annotations.

## Edit or delete annotations

Choose **Edit** and select an annotation to change it. For drawings, expand **Line Segments** to select individual segments and change their color. **Line weight** accepts values from 1 to 50.

![Selecting a drawing segment and changing its color in the annotation editor](Media/GIFs/annotations-editing.gif)

Choose **Delete** mode to remove annotations. You can also press **Delete** to remove a selected annotation while in **Edit** mode.

## Manage and export notes

Use **Annotation Management** to review annotations and export notes for sharing outside Editor.

1. Select the checkboxes beside the annotations you want to export.
1. Open the menu in the lower-right corner of **Annotation Management** and select **Export As...**.
1. Under **Format**, choose **Text** (`.txt`) or **CSV** (`.csv`).
1. Select **Export**, then choose a destination in the save dialog. There isn't a fixed export folder.

![Selecting annotations in Annotation Management, opening Export As, and choosing a text export](Media/GIFs/annotations-export.gif)

Press **Ctrl+Alt+Shift+I** to toggle annotation visibility.

## Comments while testing

In the [Test World panel](EditorWorldOptions.md#test-world), **Keep Annotations** is enabled by default. Comment changes made during the in-app Test World session are carried back to the Editor project when you return to editing. This is an exception to the usual rule that gameplay changes made in Test World don't change your project.

Use the `editor:comment` item, available in the Creative inventory, to place comments in **Crosshair Mode** or **Test World**.

In the **Comment Block** screen:

1. Enter a **Name/Title** and **Body Text**. Select **Expand Body Text** if you need more room to write.
1. Choose whether to **Show Title in World** and **Show Body in World**, and adjust the text sizes or colors as needed.
1. Set **Facing** to **Camera Facing** or **Manual**. Use **Width Limit** and **Anchor Orientation** to adjust the layout.
1. Select **Done** to submit your changes.

When you're finished testing, press **Esc** and select **Return to Editor**.

![Starting Test World, finding the Comment item in the Creative inventory, and editing a comment in the Comment Block screen](Media/GIFs/annotations-comments-testing.gif)

## Back up or export the project

Use **Backup Editor Project** to preserve annotations with the editable project. Ordinary playable-world exports remove Editor data and don't retain annotations. **Keep Annotations** is a **Test World** option, not an extra checkbox in the **Export** panel. See [Editor Workflow](EditorWorkflow.md).

## Keyboard shortcuts

The mode and type shortcuts below apply while the Annotations tool is active.

| Action | Shortcut |
| :--- | :--- |
| Open **Annotations** | **Ctrl+Shift+A** |
| Open **Annotation Management** | **Ctrl+Alt+Shift+A** |
| Toggle annotation visibility | **Ctrl+Alt+Shift+I** |
| **Place** mode | **Shift+P** |
| **Edit** mode | **Shift+E** |
| **Delete** mode | **Shift+X** |
| **Text** type | **Shift+T** |
| **Drawing** type | **Shift+D** |
| **Comment** type | **Shift+C** |
| Place at the cursor | **Enter** |
| Delete the selected annotation in **Edit** mode | **Delete** |

For your current bindings, open [Control Help](EditorControlHelp.md) or [Keyboard Settings](EditorKeyboardInputs.md).
