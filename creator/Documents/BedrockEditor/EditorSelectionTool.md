---
author: cam-wilkerson
ms.author: ropoer
title: Minecraft Bedrock Editor Selection Tool
description: "An overview of the Selection Tool in Minecraft Bedrock Editor"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Selection Tool

Use Selection to select any of the blocks in the world (including air). The Selection menu lets you change the Selection Mode, Transform the selection, Fill the selection with blocks, or Deselect your selection.

![Editor selection tool window](Media/editor_overview_selection_tool_window.png)

> [!Tip]
> Pressing **Ctrl+S** switches to Selection when you're using a different tool.

## Selection Modes

Editor supports three different Selection modes so you can pick the one that makes the most sense for your project's needs.

### Marquee Selection

Marquee creates a rectangular selection. By default, it uses a three-point workflow to define the base and height. Enable **2-Point Selection** for the two-corner workflow below. Use **Ctrl** when adding a separate selection volume, not when choosing the opposite corner of the current volume.

![Animation of how to use Freeform Selection](Media/Freeform.gif)

There's more than one way to specify the coordinates in Marquee mode thanks to the Selection helper features.

#### Gizmos

When you make a selection and click on one of the white corners, a blue, red, and green arrow appears &mdash; that's the **Resize Gizmo**! You can click and drag the **Resize Gizmo** to adjust the size of your selection with your mouse.

![Animation of how to use a resize gizmo](Media/Gizmo1.gif)

You might have noticed another white box, hovering in the center of your selection &mdash; that's a **Move Gizmo**! You can click and drag the **Move Gizmo** around to move your selection with the mouse.

![Selection with a move gizmo in the middle](Media/editor_overview_gizmo_move.gif)

#### Practice using Marquee Selection:

1. Choose **Marquee** as the Selection Mode and enable **2-Point Selection**.

2. Click a block on the ground in front of you with your cursor to choose the block that will hold the X coordinate.

3. Hold **Shift** and click another block to choose the opposite corner in the X-Z plane. A rectangle appears between the two blocks.

4. Adjust the height with a corner's resize gizmo or the Y value under **Transform** > **Size**.

5. Deselect the selection (**Ctrl+D**) before moving on to the next practice.

### Freehand Brush Selection

Creates a selection with the same mechanic as the Brush Paint Tool to create a more seamless integration for creators that heavily rely on Brush Paint in their workflow.

#### Brush Settings

![Brush Settings menu](Media/SelectionScreenshots/BrushSettings.png)

> [!Note]
> These settings are only visible in the Selection menu when Freehand Brush Mode is selected.

- **Brush**

    Choose a cursor with one of the six supported brush shapes.

    - Ellipsoid

    - Cuboid

    - Cylinder

    - Cone

    - Pyramid

    - Single Block

- **Offset**

    Specify the selection's offset from the cursor location.

**Shape Settings**

- Uniform

    *Combines the following three fields into a single one that defines the shape's radius.*

- Width 

    *Defines the selection's width (X-Axis), in blocks.*
    
- Height 

    *Defines the selection's height (Y Axis), in blocks.*

- Depth 

    *Defines the selection's depth (Z Axis), in blocks.*

**Fill Constraints (Block Filters)**

Block Filters determine what type of blocks are included/excluded from the Brush Paint action and how your selection is filled.


![Fill Constraints menu](Media/BrushScreenshots/FillConstraints.png)

- Disabled

    *Uses the type of block currently selected in the Block Picker to fill the entirety of your selection with.*

- Mask

    *Lets you specify a list of block types to exclude from the Brush Paint action, preventing them from changing even when included in your selection.*

- Replace

    *Lets you specify what type of blocks to replace and the type of block to replace them with.*

### Magic Select Mode

Used to select entire structures from blocks that are connected to each other in the world. Magic Select can help you quickly adjust, copy, or paste structures to add richness your world.

> [!Note]
> Magic Select is best used to select isolated structures because it creates a selection from connected blocks beside and above the initial block. Connected structures are grouped together, such as adjacent trees with touching leaves.


## Quick Actions

These are some of the helper tools you'll use the most with Selection, so we put them together at the top to make them easy to find.

![Selection Quick Actions](Media/SelectionScreenshots/QuickActions.png)

### Deselect

Deselects the current selection.

### Fill

Fills the selection with the block selected in the Block Picker.

![Animation of using the fill function of the selection tool](Media/Fill.gif)

#### Practice using Fill

1. Create a selection with any of the selection modes.

2. Use the Block Picker to choose the Block Type you want to fill your selection with.

    > [!Note]
    > The default Block Type is stone.

3. Press Fill (**Ctrl+F**) to fill the current selection with your chosen Block Type.

4. Deselect the shape before moving on.

    > [!Note]
    > You can undo a Fill action by pressing **Ctrl+Z**.

### Delete

Deletes the blocks in the current selection, leaving only air behind.


## Trim Actions

![Trim Actions menu](Media/SelectionScreenshots/TrimActions.png)

### Trim Selection
Trims the current selection to fit only the solid blocks within it.

### Remove Air
Removes air blocks from the selection, leaving only the specified blocks.

### Hollow Selection

Changes the selection to the enclosed interior blocks. This action changes only what is selected; it doesn't remove blocks from the world. To remove the selected interior blocks, use **Delete** afterward.


## Cursor Settings

![Cursor Settings](Media/SelectionScreenshots/CursorSettings.png)

### Input Modes

- **Keyboard Only**

    Uses the directional keys to move the cursor around the world. The mouse and W, A, S, and D keys are still used to move and look around the world, but they're not involved in selecting a block.

- **Mouse & Keys**

    Selects blocks based on the location of the cursor. You can click and drag the mouse to create an initial selection larger than one block, and you can use either Gizmos or the Keyboard to adjust your initial selection.

- **Fixed Distance**

    Selects blocks, air, or a combination of both, based on your Selection Settings, at a fixed location at the center of the Editor screen. You can use the scroll wheel on the mouse to increase or decrease the distance between you and the selection cube.
    
    > [!Tip]
    > Fixed distance is the easiest mode to use if you want to select only air blocks.

    #### Practice using Fixed Distance:

    1. Select Fixed Distance from the Input Mode drop-down menu. You should see a thinly-outlined cube shape in front of you.

    2. Hold down the right mouse button while you move the mouse look around the world. Notice how the pre-selection cube stays in the center of the screen?

    3. Next, roll the mouse's scroll wheel back and forth to zoom in and out.

    4. Next, hold **Shift** while you repeat step 3. See how the fixed distance pre-selection cube changes size and position?

    5. Click to make a selection where the pre-selection cube is on the screen.

    6. Click the Deselect button (or **Ctrl+D**) before moving on to the next practice.

### Target

- **Block**

    Selects the block you highlight with the cursor.

- **Adjacent**

    Selects the air next to, above, or below solid blocks that you highlight with the cursor.

    #### Practice using Adjacent:

    ![A completed adjacent selection](Media/editor_overview_selection_adjacent.png)

    1. Make sure the Selection Target is set to Adjacent.
        
        > [!Note]
        > When you move the mouse around, you will see a faint cube outline move around with the cursor.

    2. Click to choose the outlined cube as your selection.

    3. Deselect the Selection (**Ctrl+D**) before moving on to the next practice.


## Transform

In the Transform section, you can move and fine-tune your selection by entering Origin coordinates or changing the selection Size.

### Origin

Represents the minimum X, Y, and Z world coordinates of the selection's bounding box, not its center.

#### Practice transforming the selection's origin:

1. Create a selection with any of the selection modes.

2. Look in the lower left corner of the UI to see your cursor's coordinates. Compare the position coordinates with the X, Y, and Z coordinates in the Origin.

4. Increase the X coordinate and press enter. Notice how the selection moves.

5. Change the Y and Z coordinates to better understand how the selection is affected.

6. Deselect the selection (**Ctrl+D**) before moving on to the next practice.

### Size

Used to adjust the size of your selection based on the length of each axis.

#### Practice changing the selection's size:

1. Create a selection with any of the selection modes.

2. Increase or decrease each coordinate and notice how the size and shape of the selection is affected.


## Nudge

Nudge lets you move or copy the blocks in your selection one step at a time. Use directional buttons in the pane or keyboard shortcuts to shift the selection precisely.

- **Nudge Move** moves the selected blocks in the chosen direction.
- **Nudge Copy** duplicates the selected blocks one step in the chosen direction.
- **Go-to Position**: Enter exact coordinates to teleport the selection to a specific location.

> [!TIP]
> Nudge is especially useful for fine alignment when gizmo dragging isn't precise enough.


## Keyboard shortcuts

For the full list, see [Editor Hotkeys](../BedrockEditor/EditorKeyboardInputs.md).

| Name | Shortcut |
|:----|:----|
| Activate Selection | **Ctrl+S** |
| Fill Selection | **Ctrl+F** |
| Deselect | **Ctrl+D** |
| Select at cursor | **Enter** |
| Select multiple | **Shift+Enter** |
| Move selection | **Alt+Arrow** / **Alt+PgUp** / **Alt+PgDn** |
| Grow selection | **Shift+Arrow** / **Shift+PgUp** / **Shift+PgDn** |
| Shrink selection | **Ctrl+Arrow** / **Ctrl+PgUp** / **Ctrl+PgDn** |
| Nudge move | **Alt+Shift+Arrow** |
| Nudge copy | **Alt+Ctrl+Arrow** |