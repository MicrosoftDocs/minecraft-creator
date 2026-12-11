---
author: mammerla
ms.author: mikeam
title: "Particles Documentation - minecraft:particle_curve_bezier_chain"
description: "Describes the minecraft:particle_curve_bezier_chain particle component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Particles Documentation - minecraft:particle_curve_bezier_chain

Creates smooth, organic animation curves using chained bezier segments. Unlike linear curves, bezier chains produce natural-feeling motion with acceleration and deceleration. Define control nodes that the curve passes through, with automatic smooth interpolation between them. Used for lifelike particle behaviors like gentle floating, heartbeat pulses, or wind gusts.


## Client Particles Particle Curve Bezier Chain Properties

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| input | *not set* | Keyed set of strings |  | 
| input (as Named set of objects) | *not set* | Key/item pairs of [Input (Legacy Molang Expression)](#legacy-molang-expression) items |  | 
| input (as Decimal number) | *not set* | Decimal number |  | 
| nodes | *not set* | Array of [Nodes](#client-particles-particle-curve-chain-entry) items |  | 
| type | *not set* | [Type](#type-choices) choices |  | 

### Legacy Molang Expression

#### Legacy Molang Expression Properties

**JSON path:** `input`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| expression | *not set* | String |  | 
| version | *not set* | Integer number |  | 

### Client Particles Particle Curve Chain Entry

#### Client Particles Particle Curve Chain Entry Properties

**JSON path:** `nodes`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| node | *not set* | [Node](#client-particles-particle-curve-bezier-chain-node) item | Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence. | 
| time | *not set* | String |  | 

#### node

Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence.  Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`.


#### Client Particles Particle Curve Bezier Chain Node
Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence.


##### Client Particles Particle Curve Bezier Chain Node Properties

**JSON path:** `nodes > node`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| left_slope | *not set* | Decimal number |  | 
| left_value | *not set* | Decimal number |  | 
| right_slope | *not set* | Decimal number |  | 
| right_value | *not set* | Decimal number |  | 
| slope | *not set* | Decimal number |  | 
| value | *not set* | Decimal number |  | 

### Type choices

|Value       |Title |Description |
|:-----------|:-----|:-----------|
| bezier_chain | Bezier chain | |