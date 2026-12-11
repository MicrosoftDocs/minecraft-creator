---
author: mammerla
ms.author: mikeam
title: "Molang Documentation - minecraft:query_is_cooldown_category"
description: "Describes the minecraft:query_is_cooldown_category molang"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Molang Documentation - minecraft:query_is_cooldown_category

Returns 1.0 if the specified held or worn item has the specified cooldown category, otherwise returns 0.0. First argument is the cooldown name to check for, second argument is the equipment slot name, and if required third argument is the numerical slot id. For second and third arguments, uses the same name and id that the replaceitem command takes when querying entities, and also accepts 'main_hand' and 'off_hand'.

> [!Note]
> Available without an experimental toggle starting in 1.20.60. Referenced as `query.is_cooldown_type` in some early 1.20.60 release notes.

> [!Note]
> This item requires a format version of at least 1.20.60.
