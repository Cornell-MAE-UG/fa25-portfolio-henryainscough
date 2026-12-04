<a id="baseline-hand"></a>

## 1. Baseline design: hand calculations

<img src="{{ '/assets/images/torque-wrench-model.svg' | relative_url }}" alt="Cantilever model of the wrench handle with fixed drive and lateral load" style="width:100%">
*Analysis model: the drive is clamped over its upper 0.4 in and a lateral force F = T/L is applied at L = 16 in.*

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

<p class="tw-back"><a href="#contents">&uarr; Back to contents</a></p>
