---
author: mammerla
ms.author: mikeam
title: "Entity Documentation - minecraft:behavior.look_at_trading_player"
description: "Describes the minecraft:behavior.look_at_trading_player ai behavior component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Documentation - minecraft:behavior.look_at_trading_player

Compels an entity to look at the player that is currently trading with the entity.

> [!Note]
> Requires the ability to trade in order to work properly.

> [!Note]
> In 1.26.0 the schema is stricter and rejects invalid JSON. The `min_look_time` and `max_look_time` fields are deprecated and replaced by a single `look_time` range (with `min` and `max`). Existing uses of `min_look_time` / `max_look_time` are upgraded automatically.


## Entity Look At Trading Player Behavior Properties

|Name       |Default Value |Type |Description |Example Values |
|:----------|:-------------|:----|:-----------|:------------- |
| angle_of_view_horizontal | 360 | Integer number | The horizontal (left-right) angle of view, in degrees, within which the mob can see a target. Value must be <= 360. |  | 
| angle_of_view_vertical | 360 | Integer number | The vertical (up-down) angle of view, in degrees, within which the mob can see a target. Value must be <= 360. |  | 
| control_flags | [] | [Control Flags](#control-flags-choices) choices |  |  | 
| look_distance | 8 | Decimal number | The maximum distance, in blocks, at which the mob will look at the nearest entity matching the filters. |  | 
| look_time | {"max":4,"min":2} | [Look Time](#legacy-floatrange) item | The range of time, in seconds, that the mob keeps looking at the nearest entity matching the filters. |  | 
| priority | 0 | Integer number | As priority approaches 0, the priority is increased. The higher the priority, the sooner this behavior will be executed as a goal. | Villager: `2`, Villager v2: `7`, Wandering Trader: `4` | 
| probability | 0.019999999552965164 | Decimal number | The probability, from 0.0 to 1.0, that the mob starts looking at a target. A value of 1.0 is 100%. Value must be <= 1. |  | 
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

#### [Villager](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/villager.json)


```json
"minecraft:behavior.look_at_trading_player": {
  "priority": 2
}
```

#### [Villager v2](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/villager_v2.json)


```json
"minecraft:behavior.look_at_trading_player": {
  "priority": 7
}
```

#### [Wandering Trader](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/wandering_trader.json)


```json
"minecraft:behavior.look_at_trading_player": {
  "priority": 4
}
```
