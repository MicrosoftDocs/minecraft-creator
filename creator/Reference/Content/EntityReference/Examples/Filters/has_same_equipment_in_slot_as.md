---
author: mammerla
ms.author: mikeam
title: "Entity Filters Documentation - minecraft:has_same_equipment_in_slot_as"
description: "Describes the minecraft:has_same_equipment_in_slot_as entity filter element"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Entity Filters Documentation - minecraft:has_same_equipment_in_slot_as

Returns whether the subject entity has the same item equipped in the specified slot as calling entity. Only supports specified slots: "main_hand", "head", "torso", "leg", "feet", and "body".

> [!Note]
> Added in 1.26.20. Returns true when the subject entity has the same item equipped in the specified equipment slot as the referenced target (calling) entity. Supports the `main_hand`, `head`, `torso`, `leg`, `feet`, and `body` slots.

> [!Note]
> This item requires a format version of at least 1.26.20.


## Has Same Equipment In Slot As Properties

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| domain | any | [Domain](#domain-choices) choices | (Optional) The equipment location to test | 
| operator | equals | [Operator](#operator-choices) choices | (Optional) The comparison to apply with 'value'. | 
| subject | self | [Subject](#subject-choices) choices | (Optional) The subject of this filter test. | 
| value | *not set* | Boolean true/false | (Required) true or false. | 

### Domain choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| any | Any | |
| armor | Armor | |
| body | Body | |
| feet | Feet | |
| hand | Hand | |
| head | Head | |
| interaction_hand | Interaction Hand | |
| inventory | Inventory | |
| leg | Leg | |
| main_hand | Main Hand | |
| torso | Torso | |

### Operator choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| != | != | Test for inequality.|
| < | < | Test for less-than the value.|
| <= | <= | Test for less-than or equal to the value.|
| <> | <> | Test for inequality.|
| = | = | Test for equality.|
| == | == | Test for equality.|
| > | > | Test for greater-than the value.|
| >= | >= | Test for greater-than or equal to the value.|
| equals | Equals | Test for equality.|
| not | Not | Test for inequality.|

### Subject choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| block | Block | The block involved with the interaction.|
| damager | Damager | The damaging actor involved with the interaction.|
| other | Other | The other member of an interaction, not the caller.|
| parent | Parent | The caller's current parent.|
| player | Player | The player involved with the interaction.|
| self | Self | The entity or object calling the test|
| target | Target | The caller's current target.|

## Samples

At Full..: 

```json
{ "test": "has_same_equipment_in_slot_as", "subject": "self", "domain": "any", "operator": "equals", "value": "true" }
```

At Short (using Defaults)..: 

```json
{ "test": "has_same_equipment_in_slot_as", "value": "true" }
```
