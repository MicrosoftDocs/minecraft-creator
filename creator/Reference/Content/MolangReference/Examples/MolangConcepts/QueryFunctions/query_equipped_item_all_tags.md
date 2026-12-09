---
author: mammerla
ms.author: mikeam
title: "Molang Documentation - minecraft:query_equipped_item_all_tags"
description: "Describes the minecraft:query_equipped_item_all_tags molang"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Molang Documentation - minecraft:query_equipped_item_all_tags

Takes an equipment slot name (see the replaceitem command, or 'main_hand' and 'off_hand') followed by any tag you want to check for in the form of 'tag_name' and returns 1 if all of the tags are on that equipped item, 0 otherwise.


## Samples

#### Example


```json
"query.equipped_item_any_tag('slot.weapon.mainhand', 'minecraft:is_shovel')"
```
