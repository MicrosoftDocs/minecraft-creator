---
author: mammerla
ms.author: mikeam
title: "Entity Documentation - minecraft:entity_sensor"
description: "Describes the minecraft:entity_sensor entity component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Documentation - minecraft:entity_sensor

A component that owns multiple subsensors, each one firing an event when a set of conditions are met by other entities within the defined range.


## Entity Sensor Properties

|Name       |Default Value |Type |Description |Example Values |
|:----------|:-------------|:----|:-----------|:------------- |
| find_players_only | false | Boolean true/false | Limits the search to Players only for all subsensors. |  | 
| relative_range | true | Boolean true/false | If true the subsensors' range is additive on top of the entity's size. |  | 
| subsensors | *not set* | Array of [Subsensors](#subsensors) items | The list of subsensors which sense for entities and emit events when all their conditions are met. | Parrot: `[{"event":"minecraft:on_riding_player","event_filters":{"all_of":[{"test":"is_riding","operator":"equals","subject":"self","value":true},{"test":"has_component","operator":"equals","subject":"self","value":"minecraft:behavior.look_at_player"}]},"range":[2,2]}]`, `[{"event":"minecraft:on_not_riding_player","event_filters":{"all_of":[{"test":"is_riding","operator":"equals","subject":"self","value":false},{"test":"has_component","operator":"not","subject":"self","value":"minecraft:behavior.look_at_player"}]},"range":[2,2]}]` | 

### Subsensors
The list of subsensors which sense for entities and emit events when all their conditions are met.


#### Subsensors Properties

**JSON path:** `subsensors`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| cooldown | -1 | Decimal number | How many seconds should elapse before the subsensor can once again sense for entities. | 
| event | *not set* | [Minecraft Event Trigger](../Definitions/NestedTables/triggers.md) | Event to fire when the conditions are met. | 
| event_filters | *not set* | Minecraft filter | The set of conditions that must be satisfied to fire the event. | 
| maximum_count | -1 | Integer number | The maximum number of entities that must pass the filter conditions for the event to send. | 
| minimum_count | 1 | Integer number | The minimum number of entities that must pass the filter conditions for the event to send. | 
| range | *not set* | String |  | 
| range_max | [10, 10] | a, b coordinate array | The maximum horizontal and vertical distance another entity can be from this and have the filters checked against it. | 
| range_min | [0, 0] | a, b coordinate array | The minimum horizontal and vertical distance another entity has to be from this and have the filters checked against it. | 
| require_all | false | Boolean true/false | If true requires all nearby entities to pass the filter conditions for the events to send. | 
| shape | box | String | Shape of the area around the entity: `box`, `sphere`, `cylinder` or `ellipsoid`. | 
| trigger_for_each_entity | false | Boolean true/false | Trigger the event for each entity that meets the conditions. | 
| y_offset | 0 | Decimal number | Vertical offset applied to the entity's position when computing the distance from other entities. | 

#### cooldown

How many seconds should elapse before the subsensor can once again sense for entities. The cooldown is applied on top of the base 1 tick (0.05 seconds) delay. Negative values will result in no cooldown being used.

#### shape

Shape of the area around the entity: `box`, `sphere`, `cylinder` or `ellipsoid`. For `box`, `cylinder` and `ellipsoid`, the ranges are horizontal and vertical distances; `sphere` uses only the horizontal distance as its radius.


## Samples

#### [Parrot](https://github.com/Mojang/bedrock-samples/tree/preview/behavior_pack/entities/parrot.json)

At /minecraft:entity/component_groups/minecraft:parrot_not_riding_player/minecraft:entity_sensor/: 

```json
"minecraft:entity_sensor": {
  "relative_range": false,
  "subsensors": [
    {
      "event": "minecraft:on_riding_player",
      "event_filters": {
        "all_of": [
          {
            "test": "is_riding",
            "operator": "equals",
            "subject": "self",
            "value": true
          },
          {
            "test": "has_component",
            "operator": "equals",
            "subject": "self",
            "value": "minecraft:behavior.look_at_player"
          }
        ]
      },
      "range": [
        2,
        2
      ]
    }
  ]
}
```

At /minecraft:entity/component_groups/minecraft:parrot_riding_player/minecraft:entity_sensor/: 

```json
"minecraft:entity_sensor": {
  "relative_range": false,
  "subsensors": [
    {
      "event": "minecraft:on_not_riding_player",
      "event_filters": {
        "all_of": [
          {
            "test": "is_riding",
            "operator": "equals",
            "subject": "self",
            "value": false
          },
          {
            "test": "has_component",
            "operator": "not",
            "subject": "self",
            "value": "minecraft:behavior.look_at_player"
          }
        ]
      },
      "range": [
        2,
        2
      ]
    }
  ]
}
```
