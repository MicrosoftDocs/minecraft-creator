---
author: mammerla
ms.author: mikeam
title: "Particles Documentation - minecraft:particle_curve_chain_entry"
description: "Describes the minecraft:particle_curve_chain_entry particle component"
ai-usage: ai-assisted
ms.service: minecraft-bedrock-edition
ms.date: 02/11/2025 
---

# Particles Documentation - minecraft:particle_curve_chain_entry


## Client Particles Particle Curve Chain Entry Properties

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| node | *not set* | [Node](#client-particles-particle-curve-bezier-chain-node) item | Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence. | 
| time | *not set* | String |  | 

### node

Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence.  Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`.


### Client Particles Particle Curve Bezier Chain Node
Requires `value` or both `left_value`/`right_value`, and `slope` or both `left_slope`/`right_slope`; combined fields take precedence.


#### Client Particles Particle Curve Bezier Chain Node Properties

**JSON path:** `node`

|Name       |Default Value |Type |Description |
|:----------|:-------------|:----|:-----------|
| left_slope | *not set* | Decimal number |  | 
| left_value | *not set* | Decimal number |  | 
| right_slope | *not set* | Decimal number |  | 
| right_value | *not set* | Decimal number |  | 
| slope | *not set* | Decimal number |  | 
| value | *not set* | Decimal number |  | 