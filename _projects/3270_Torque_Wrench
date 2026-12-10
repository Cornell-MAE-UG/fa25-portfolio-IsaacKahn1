---
layout: project
title: Torque Wrench Analysis
description: MAE 3270
technologies: CAD, FEA, FEM
image: /assets/images/Impeller.png
---

We analyzed a baseline torque wrench with hand calculations and FEM, then designed our own in Aluminum 7075-T6.

| Final design | Value |
|---|---|
| Maximum normal stress (FEM) | 38,406 psi |
| Load point deflection under 30 lbf | 1.13 in |
| Weight | 0.5999 lb |
| Material cost | $1.63 |

## Baseline Design

| Method | Maximum normal stress | Load point deflection |
|---|---|---|
| Hand calculation | TBD | TBD |
| FEM | TBD | TBD |

{% include figure.html src="/assets/images/torque-wrench/baseline-hand-calc.png" caption="Baseline hand calculations" %}
{% include figure.html src="/assets/images/torque-wrench/baseline-fem.png" caption="Baseline FEM results" %}

### Stress comparison

The hand calculated and FEM maximum normal stresses differ by a factor of 3.7, since the hand calculations do not account for the stress concentrations around the wrench head. These concentrations create localized extreme stresses which cannot be predicted by beam bending theory. If you place a line along the center of the wrench (down the z-axis), the stress along that line will reflect the beam bending hand calculations.

### Displacement comparison

The FEM displacements are 11% higher than the hand calculated displacements, which is close agreement. Unlike maximum stress, displacement can be approximated by beam theory, since the geometry of the head has little effect on displacement along the beam.

## Our Design

{% include figure.html src="/assets/images/torque-wrench/cad-dimensions.png" caption="CAD model with key dimensions" %}

### Material

We used Aluminum 7075-T6, a high-strength, heat-treated aluminum alloy with zinc as the main strengthening agent.

| Property | Value |
|---|---|
| Young's modulus | 10.5 × 10<sup>6</sup> psi |
| Yield stress | 71.8 ksi |
| Fracture toughness (K<sub>IC</sub>) | 24.3 ksi√in |
| Fatigue strength at 10<sup>5</sup> cycles | 33.3 ksi |
| Density | 0.101 lb/in<sup>3</sup> |
| Cost | $2.72/lb |

### Loads and boundary conditions

The boundary conditions applied included a displacement located on the outward faces of the driver. The only load applied to the torque wrench was a 30 lbf force applied perpendicular on the face at the tip of the torque wrench.

{% include figure.html src="/assets/images/torque-wrench/boundary-conditions.png" caption="Loads and boundary conditions" %}

### FEM results

{% include figure.html src="/assets/images/torque-wrench/fem-stress.png" caption="Contour plot of maximum normal stress" %}

The maximum normal stress experienced was on the fillet located at the edge of the driver. The maximum normal stress was around 38,406 psi, and it was extremely close to a minimum stress (acting in compression) of magnitude -38,455 psi. This is significantly less than the original design. The load point deflection was 1.13 in at the end of the torque wrench where the load was applied, which is within the requirement.

### Weight, cost, and durability

The final design weighs 0.5999 lb and costs $1.63. It is recyclable: it can be melted and reused. It has good machinability with an ideal machining speed of 250 sfm (well above typical steels). It has excellent corrosion resistance in fresh water, acids, solvents, and UV. Its main weakness is that it is susceptible to corrosion cracking in chloride, halide, or wet environments. This risk is mitigated by the fact that a torque wrench is never under sustained stress, especially in those environments.

## Reflection

### What else would matter for a product we sold?

When creating parts to sell for profit, I’d consider the affordability of the stock required to make the part, ease of access to the material, and ability to scale up for mass production. I would want the torque wrench to be made of a material that is relatively cheap at a large scale and easy to manufacture/machine so that most of the parts pass through quality checks on the first try and to consumers without defects or recalls. Additionally, I would want to choose a material that is easily recyclable or repurposable in the future to ensure that something can still be made in the future after the original design is changed or stops being used. Finally, I would want the torque wrench to have consumer appeal through an aesthetically pleasing appearance - this could be done by polishing the metal parts, adding gripping that increases the ergonomics of the torque wrench, or using different colors to market towards different audiences.

### What would I need to learn?

I would need to understand who the primary consumer market is to understand how I should shape the aesthetics of the product - for example, what should the packaging look like?. Additionally, I would need to know the most common uses of the torque wrench to adjust its design for the comfort of the user and to potentially add new features for usability. What features make the torque wrench multipurpose for users? What lengths allow them to apply reasonable force, and what lengths could cause discomfort or pain? I would also need to understand the cost of the stock, the limitations of machining/manufacturing the torque wrench, comparison of costs of different materials, and comparison of different manufacturing processes with their pros and cons.

### How would I learn it?

I would go to local hardware and general tooling stores to see what kinds of features current torque wrenches being sold have. I’d try to ask questions to the people around me to see if they use torque wrenches, and if so, in which applications they find it useful. This would give me a good background on what kind of torque wrenches commonly exist, how they’re marketed, and their general uses. I would then research different types of materials: I could use some of the resources we’ve explored in class for this, such as materials textbooks and Granta. I would use these to create a trade table of different types of materials, their density (to ensure the torque wrench stays lightweight), and their yield strength. I’d likely add additional material properties, but would try to stay within reason to not overcomplicate the trade study. I could also set up some sort of testing rig to use different types of torque wrenches on a joint, and document how easy or difficult they are to torque a joint. I could test their fatigue life through this and determine which lengths are feasible or unreasonable. Finally, I could talk to manufacturing engineers or other engineering students to see what kind of manufacturing processes may work for this product.

### Why lifelong learning matters

Lifelong learning is essential for engineers as each new perspective aids in the design and creative thinking behind products. We live in a constantly changing world, and if I, as an engineer, cannot grow and adapt with our surroundings, then I cannot be a contributor to that growth. New technologies are being developed and integrated every day, and it is the responsibility of a good engineer to learn about them and understand their impact. I envision myself approaching continuous learning through hard work and an open mind. I think it is really important to continue to seek out new learning opportunities beyond a structured classroom setting. It is also essential to not form preconceptions about new ideas and technologies simply because they are new. By keeping an open mind, I will be able to learn a lot more and grow my perspective throughout my life.
