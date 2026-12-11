---
author: mammerla
ms.author: mikeam
title: "Entity Documentation - minecraft:behavior.look_at_player"
description: "Describes the minecraft:behavior.look_at_player ai behavior component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Documentation - minecraft:behavior.look_at_player

Compels an entity to look at the player by rotating the `head` bone pose within a set limit.

> [!Note]
> In 1.26.0 the schema is stricter and rejects invalid JSON. The `min_look_time` and `max_look_time` fields are deprecated and replaced by a single `look_time` range (with `min` and `max`). Existing uses of `min_look_time` / `max_look_time` are upgraded automatically.


## Entity Look At Player Behavior Properties

|Name       |Default Value |Type |Description |Example Values |
|:----------|:-------------|:----|:-----------|:------------- |
| angle_of_view_horizontal | 360 | Integer number | The horizontal (left-right) angle of view, in degrees, within which the mob can see a target. Value must be <= 360. | Ravager: `45` | 
| angle_of_view_vertical | 360 | Integer number | The vertical (up-down) angle of view, in degrees, within which the mob can see a target. Value must be <= 360. |  | 
| control_flags | [] | [Control Flags](#control-flags-choices) choices |  |  | 
| look_distance | 8 | Decimal number | The maximum distance, in blocks, at which the mob will look at the nearest entity matching the filters. | Bogged: `8`, Breeze: `16`, Cave Spider: `6` | 
| look_time | {"max":4,"min":2} | [Look Time](#legacy-floatrange) item | The range of time, in seconds, that the mob keeps looking at the nearest entity matching the filters. | Zombie Horse: `[2,4]`, Campghost: `[0,100]` | 
| max_look_time | *not set* | Decimal number |  | Armadillo: `80` | 
| min_look_time | *not set* | Decimal number |  | Armadillo: `40` | 
| priority | 0 | Integer number | As priority approaches 0, the priority is increased. The higher the priority, the sooner this behavior will be executed as a goal. | Allay: `8`, Armadillo: `7`, Axolotl: `10` | 
| probability | 0.019999999552965164 | Decimal number | The probability, from 0.0 to 1.0, that the mob starts looking at a target. A value of 1.0 is 100%. Value must be <= 1. | Allay: `0.02`, Elder Guardian: `0.01`, Enderman: `8` | 
| target_distance | *not set* | Decimal number |  | Allay: `6` | 
| turn_speed_horizontal | 200 | Decimal number | The maximum speed, in degrees per second, at which the mob turns its head left or right (yaw) toward the target. Value must be <= 3600. |  | 
| turn_speed_vertical | 800 | Decimal number | The maximum speed, in degrees per second, at which the mob turns its head up or down (pitch) toward the target. Value must be <= 3600. |  | 

### Control Flags choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| jump | Jump | |
| look | Look | |
| move | Move | |

### Legacy FloatRange

#### Legacy FloatRange Properties

**JSON path:** `look_time`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| max | 0 | Decimal number |  | 
| min | 0 | Decimal number |  | 

## Samples

#### [Bogged](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/bogged.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 7,
  "look_distance": 8
}
```

#### [Breeze](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/breeze.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 7,
  "look_distance": 16
}
```

#### [Cave Spider](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/cave_spider.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 7,
  "look_distance": 6,
  "probability": 0.02
}
```

#### [Allay](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/allay.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 8,
  "target_distance": 6,
  "probability": 0.02
}
```

#### [Armadillo](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/armadillo.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 7,
  "target_distance": 6,
  "probability": 0.02,
  "min_look_time": 40,
  "max_look_time": 80
}
```

#### [Axolotl](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/axolotl.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 10,
  "target_distance": 6,
  "probability": 0.02
}
```

#### [Camel](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/camel.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 7,
  "target_distance": 6,
  "probability": 0.02
}
```

#### [Cat](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/cat.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 9
}
```

#### [Copper Golem](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/copper_golem.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 6,
  "look_distance": 6,
  "probability": 0.02
}
```

#### [Creeper](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/creeper.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 6,
  "look_distance": 8
}
```

#### [Dolphin](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/dolphin.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 8,
  "look_distance": 6
}
```

#### [Drowned](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/drowned.json)


```json
"minecraft:behavior.look_at_player": {
  "priority": 8,
  "look_distance": 6,
  "probability": 0.02
}
```
