## 2. Baseline design: FEM

> **[To add]** Ansys setup (mesh, fixed support on the upper 0.4 in of the drive, 37.5 lbf lateral force at 16 in), normal stress contour, deflection contour, and a mesh convergence table.

| Quantity | Hand calc | FEM | Difference |
|---|---|---|---|
| Max normal stress | 35.56 ksi | **[FEM]** | **[%]** |
| Load-point deflection | 0.421 in | **[FEM]** | **[%]** |

> **[To add after FEM]** How do the FEM and hand-calculated maximum normal stresses compare, and why?

> **[To add after FEM]** How do the FEM and hand-calculated load-point deflections compare, and why?

---

## 3. Improving the design

### A useful design relationship

Substituting I = Mh/(2σ) into the deflection equation gives:

<p style="text-align:center; font-size:1.2em"><strong>δ = 2 σ L² / (3 E h)</strong></p>

So for a fixed length, deflection depends only on the **allowable working stress σ**, the **stiffness E** and the **depth h**. The thickness *b* drops out entirely, and I choose it afterwards to hold the stress at the allowable value (b = 6M / σh²). The best materials are the ones with a high allowable stress relative to their modulus. The allowable stress is set by whichever of the three failure modes governs:

<p style="text-align:center">σ<sub>allow</sub> = min( S / 2,&nbsp; S<sub>f</sub> / 1.5,&nbsp; K<sub>IC</sub> / (2 × 1.12√(π·0.04)) )</p>

<img src="{{ '/assets/images/torque-wrench-design-map.svg' | relative_url }}" alt="Design map of allowable stress versus handle depth for several Young's moduli" style="width:100%">

The design map shows the minimum allowable stress needed for 1 in of deflection at each handle depth. For the baseline steel, crack growth limits σ<sub>allow</sub> to about 18.9 ksi, which falls well short of what is needed at h = 0.45 in. A good design needs a material with enough **toughness** and fatigue strength, combined with a thinner handle.

