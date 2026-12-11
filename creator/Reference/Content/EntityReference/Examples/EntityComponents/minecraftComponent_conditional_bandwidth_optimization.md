---
author: mammerla
ms.author: mikeam
title: "Entity Documentation - minecraft:conditional_bandwidth_optimization"
description: "Describes the minecraft:conditional_bandwidth_optimization entity component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Documentation - minecraft:conditional_bandwidth_optimization

Defines the Conditional Spatial Update Bandwidth Optimizations of this entity.


## Conditional Bandwidth Optimization Properties

|Name       |Default Value |Type |Description |Example Values |
|:----------|:-------------|:----|:-----------|:------------- |
| conditional_values | *not set* | Array of [Conditional Values](#conditional-values) items | The object containing the conditional bandwidth optimization values. |  | 
| default_values | *not set* | [Default Values](#default-values) item | The object containing the default bandwidth optimization values. | Arrow: `{"max_dropped_ticks":7,"max_optimized_distance":80,"use_motion_prediction_hints":true}` | 

### Conditional Values
The object containing the conditional bandwidth optimization values.


#### Conditional Values Properties

**JSON path:** `conditional_values`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| conditional_values | *not set* | Minecraft filter | Conditions that must be met for these optimization values to be used. | 
| max_dropped_ticks | 10 | Integer number | In relation to the optimization value, determines the maximum ticks spatial update packets can be not sent. Value must be >= 0. | 
| max_optimized_distance | 80 | Decimal number | The maximum distance considered during bandwidth optimizations. | 

#### max_optimized_distance

The maximum distance considered during bandwidth optimizations. Any value below the max is interpolated to find optimization, and any value greater than or equal to this max results in max optimization.


### Default Values

#### Default Values Properties

**JSON path:** `default_values`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| max_dropped_ticks | 10 | Integer number | Determines the maximum ticks spatial update packets can be not sent. | 
| max_optimized_distance | 80 | Decimal number | The maximum distance considered during bandwidth optimizations. | 
| use_motion_prediction_hints | false | Boolean true/false | When true, smaller motion packets will be sent during drop packet intervals. | 

## Samples

#### [Area Effect Cloud](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/area_effect_cloud.json)


```json
"minecraft:conditional_bandwidth_optimization": {}
```

#### [Arrow](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/arrow.json)


```json
"minecraft:conditional_bandwidth_optimization": {
  "default_values": {
    "max_dropped_ticks": 7,
    "max_optimized_distance": 80,
    "use_motion_prediction_hints": true
  }
}
```
