---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: We are finding the minimum weight a Warren Truss Bridge needs for a 12m pedestrian bridge given design requirements
technologies:
  - Statics
  - Truss analysis
featured: false  
image: /assets/images/initial-sketch2.jpg
imagealt: Initial sketch of the Warren Truss Bridge
---

## Design Requirments

|Parameter | Design Specification|
|Bridge span | 12 m|
|Truss height | 2.0–3.0 m|
|Bridge width | 2.0 m|
|Maximum vertical load | 30 kN|
|Minimum factor of safety | 2.0 |
|Maximum allowable vertical deflection | 25 mm|
|Support conditions | Pin and roller|
|Structural configuration | Planar, pin-jointed truss|

The design must also be:
- Rigid
- Constructed from straight members connected by idealized pin joints
- Symmetrical about the centerline of the bridge

## Loading Conditions
- The bridge carries a uniformly distributed pedestrian load of 30 kN total
- The loading must be transferred symmetrically to the two longitudinal trusses
- Include the self-weight of the truss members in the final design verification

## Initial Sketches
![Initial sketch]({{ "/assets/images/initial-sketch.jpg" | relative_url }})

## Truss Configurations
I chose a Warren truss, where it has six 2m panels for a 12m span and is 2m tall. There is a pin at the left support and a roller at the right. The truss is rigid and statically indeterminate. I chose the Warren because it requires fewer parts and lower fabrication costs.

## Data and Final Design
The full analysis, calculations and final design drawing are in the report below.

<iframe src="{{ "/assets/2020-Portfolio-Project.pdf" | relative_url }}" width="100%" height="800px" style="border:none;"></iframe>