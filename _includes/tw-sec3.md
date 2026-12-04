<a id="improving"></a>

## 3. Improving the design

<a id="design-relationship"></a>

### 3.1 A useful design relationship

Substituting I = Mh/(2σ) into the deflection equation gives:

<p style="text-align:center; font-size:1.2em"><strong>δ = 2 σ L² / (3 E h)</strong></p>

So for a fixed length, deflection depends only on the **allowable working stress σ**, the **stiffness E** and the **depth h**. The thickness *b* drops out entirely, and I choose it afterwards to hold the stress at the allowable value (b = 6M / σh²). The best materials are the ones with a high allowable stress relative to their modulus. The allowable stress is set by whichever of the three failure modes governs:

<p style="text-align:center">σ<sub>allow</sub> = min( S / 2,&nbsp; S<sub>f</sub> / 1.5,&nbsp; K<sub>IC</sub> / (2 × 1.12√(π·0.04)) )</p>

<img src="{{ '/assets/images/torque-wrench-design-map.svg' | relative_url }}" alt="Design map of allowable stress versus handle depth for several Young's moduli" style="width:100%">

The design map shows the minimum allowable stress needed for 1 in of deflection at each handle depth. For the baseline steel, crack growth limits σ<sub>allow</sub> to about 18.9 ksi, which falls well short of what is needed at h = 0.45 in. A good design needs a material with enough **toughness** and fatigue strength, combined with a thinner handle.

<a id="material-selection"></a>

### 3.2 Material selection

> **[To add]** Candidates from Granta EduPack, with σ<sub>allow</sub> and σ<sub>allow</sub>/E computed for each, and why the winner was chosen (cost, machinability, corrosion resistance, recyclability).

| Material | E (Msi) | S (ksi) | S<sub>f</sub> 10<sup>5</sup> (ksi) | K<sub>IC</sub> (ksi√in) | σ<sub>allow</sub> (ksi) | Governing mode | $/lb |
|---|---|---|---|---|---|---|---|
| M42 steel (baseline) | 32 | 370 | 150 | 15 | 18.9 | crack growth | 6 |
| [candidate 1] | | | | | | | |
| [candidate 2] | | | | | | | |
| [candidate 3] | | | | | | | |

<a id="final-dimensions"></a>

### 3.3 Final dimensions

> **[To add]** Chosen material, h and b, and the full script output showing every requirement met. Method: choose σ ≈ σ<sub>allow</sub> with some margin, pick a target deflection with margin (e.g. 1.2 to 1.5 in), then h = 2σL²/(3Eδ) and b = 6M/(σh²), rounded to practical stock sizes.

<p class="tw-back"><a href="#contents">&uarr; Back to contents</a></p>
