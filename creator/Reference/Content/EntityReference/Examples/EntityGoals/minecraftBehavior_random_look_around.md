---
author: mammerla
ms.author: mikeam
title: "Entity Documentation - minecraft:behavior.random_look_around"
description: "Describes the minecraft:behavior.random_look_around ai behavior component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Documentation - minecraft:behavior.random_look_around

Allows the mob to randomly look around.


## Entity Random Look Around Behavior Properties

|Name       |Default Value |Type |Description |Example Values |
|:----------|:-------------|:----|:-----------|:------------- |
| control_flags | [] | [Control Flags](#control-flags-choices) choices |  |  | 
| look_time | {"max":40,"min":20} | [Look Time](#block-intrange) item | The range of time in seconds the mob will stay looking in a random direction before looking elsewhere |  | 
| max_angle_of_view_horizontal | 180 | Decimal number | The rightmost angle a mob can look at on the horizontal plane with respect to its initial facing direction. |  | 
| min_angle_of_view_horizontal | -180 | Decimal number | The leftmost angle a mob can look at on the horizontal plane with respect to its initial facing direction. |  | 
| priority | 0 | Integer number | As priority approaches 0, the priority is increased. The higher the priority, the sooner this behavior will be executed as a goal. | Blaze: `5`, Bogged: `8`, Cave Spider: `7` | 
| probability | 0.019999999552965164 | Decimal number | The probability of randomly looking around. |  | 
| turn_speed_horizontal | 3600 | Decimal number | The maximum speed, in degrees per second, at which the mob turns its head left or right (yaw) toward the random direction. Value must be <= 3600. |  | 
| turn_speed_vertical | 3600 | Decimal number | The maximum speed, in degrees per second, at which the mob turns its head up or down (pitch) toward the random direction. Value must be <= 3600. |  | 

### Control Flags choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| jump | Jump | |
| look | Look | |
| move | Move | |

### Block IntRange

#### Block IntRange Properties

**JSON path:** `look_time`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| max | 0 | Integer number |  | 
| min | 0 | Integer number |  | 

## Samples

#### [Blaze](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/blaze.json)


```json
"minecraft:behavior.random_look_around": {
  "priority": 5
}
```

#### [Bogged](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/bogged.json)


```json
"minecraft:behavior.random_look_around": {
  "priority": 8
}
```

#### [Cave Spider](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/cave_spider.json)


```json
"minecraft:behavior.random_look_around": {
  "priority": 7
}
```
