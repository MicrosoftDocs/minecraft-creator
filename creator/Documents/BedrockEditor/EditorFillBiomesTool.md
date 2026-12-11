---
author: brian-schwartz
ms.author: brisch
title: Minecraft Bedrock Editor Fill Biomes Tool
description: "An overview of the Fill Biomes Tool in Minecraft Bedrock Editor"
ms.service: minecraft-bedrock-edition
ms.date: 11/18/2026
---

# Fill Biomes Tool

The Fill Biomes tool lets you reassign the biome of any region in your world without affecting blocks or terrain shape. Simply select an area, choose a target biome, and apply the change. You can also use mask filters to limit which existing biomes or biome tags are replaced.

## Using Fill Biomes

1. Open **Fill Biomes** by selecting it from the tool rail or Action Bar. You can also open **Biome Data Assignment** from the **World** menu.

2. Use **Selection** to highlight the region where you want to change the biome. By default, the selection defines the affected 3D volume. Options to include the area above or below the selection can extend it to the dimension's height limits.

3. Choose a **Target Biome** from the biome dropdown. This is the biome that will be applied to the selected region.

4. (Optional) Configure mask settings to restrict the fill to only replace specific biomes within the selection.

5. (Optional) Enable **Mask by Biome Tag** to filter by biome tags instead of individual biomes. Use the allow/exclude lists to control which biome tags are included or excluded from the fill operation.

6. Click **Fill** to apply the biome change. A confirmation dialog appears before the operation is committed.

   > [!NOTE]
   > The fill respects the selection's vertical extent unless you enable the options to include the area above or below it. Larger selections take longer to process. Changes to loaded chunks synchronize in real time.

## Mask options

The Fill Biomes tool provides biome and biome-tag lists that can contribute to the same fill:

- **Mask by Biome**: Filters specific biome types. Choose between an **Allowed** list (only replace these biomes) or an **Excluded** list (replace everything except these biomes).

- **Mask by Biome Tag**: Filter by biome tags rather than individual biomes. This is useful when you want to target broad categories such as all ocean biomes or all mountain biomes. When the allowed list contains multiple tags, a biome is eligible if it has any of those tags.

> [!TIP]
> You can use the search feature within the mask configuration to quickly find biomes or tags to add to your allow/exclude lists.

When you populate both allowed lists, a biome can match either an allowed biome or an allowed tag; it doesn't need to match both. Excluded biomes or tags take precedence over allowed matches.

> [!IMPORTANT]
> Turning off a mask control hides its list editor but doesn't clear entries you've already added. Clear any lists you no longer want to use before filling.

## Region management

The Fill Biomes tool tracks reassigned regions so you can review which biomes have been changed within your project. Region assignments persist across sessions.
