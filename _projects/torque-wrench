---
layout: project
title: Torque Wrench Design
description: Designing a 600 in-lbf indicating torque wrench with hand calculations, materials selection and FEM
technologies: [Python, Ansys Mechanical, Autodesk Fusion, Ansys Granta EduPack]
image: /assets/images/torque-wrench-photo.svg
---

For the final design project in MAE 3270, I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for **600 in-lbf**. The handle works as a cantilever spring. Its bending deflection at the grip, read against an indicator bar, measures the applied torque. So the goal was to make the handle as **flexible** as possible while making sure it never fails by yielding, crack growth or fatigue.

The project combined hand calculations (written as a Python script so I could iterate quickly), materials selection in Granta EduPack, CAD in Autodesk Fusion, and finite element analysis in Ansys Mechanical.

### Requirements

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | **≥ 1.0 in** (more = more sensitive) |
| Static strength safety factor, X<sub>o</sub> | ≥ 2 |
| Crack growth safety factor, X<sub>K</sub> (0.04 in edge crack) | ≥ 2 |
| Fatigue safety factor, X<sub>S</sub> (±600 in-lbf, 10<sup>5</sup> cycles) | ≥ 1.5 |
| Secondary goals | Low cost, machinable, light, recyclable, corrosion resistant |

<img src="{{ '/assets/images/torque-wrench-model.svg' | relative_url }}" alt="Cantilever model of the wrench handle with fixed drive and lateral load" style="width:100%">
*Analysis model: the drive is clamped over its upper 0.4 in and a lateral force F = T/L is applied at L = 16 in.*

---

## 1. Baseline design: hand calculations

I modeled the handle as an Euler-Bernoulli cantilever with a rectangular section (depth *h* in the load direction, thickness *b*):

- Bending stress at the root: **σ = 6M / (b h²)**
- Load-point deflection: **δ = F L³ / (3 E I)**, with I = b h³/12
- Stress intensity for an edge crack of depth a: **K = 1.12 σ √(πa)**
- Safety factors: X<sub>o</sub> = S/σ, X<sub>K</sub> = K<sub>IC</sub>/K, X<sub>S</sub> = S<sub>f</sub>/σ

Assumptions: linear elastic material, small deflections, rigid drive and head, point load at L, and weight counted for the handle only.

For the provided baseline (M42 tool steel, L = 16 in, h = 0.45 in, b = 0.5 in), my script gives:

| Output | Baseline value | Requirement |
|---|---|---|
| Load-point deflection | 0.421 in | ≥ 1.0 in ✗ |
| Max normal stress | 35.56 ksi | – |
| X<sub>o</sub> (strength) | 10.4 | ≥ 2 ✓ |
| X<sub>K</sub> (crack growth) | 1.06 | ≥ 2 ✗ |
| X<sub>S</sub> (fatigue) | 4.22 | ≥ 1.5 ✓ |
| Weight / material cost | 1.04 lb / $6.26 | – |

<img src="{{ '/assets/images/torque-wrench-baseline-check.svg' | relative_url }}" alt="Bar chart of baseline performance relative to each requirement" style="width:100%">

The baseline fails on deflection and on crack growth, while having a large margin on yield. The steel is very strong but brittle (K<sub>IC</sub> = 15 ksi√in), so its strength cannot be used.

{% include torque-wrench-2.md %}

{% include torque-wrench-3.md %}

{% include torque-wrench-4.md %}
