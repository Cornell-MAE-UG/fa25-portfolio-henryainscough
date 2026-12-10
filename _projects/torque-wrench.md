---
layout: project
title: "Torque Wrench Design"
description: "MAE 3270 design project: redesigning a 600 in-lbf indicating torque wrench for sensitivity, strength and fatigue life"
technologies: [Ansys Mechanical, Fusion 360, Granta EduPack]
image: /assets/images/Screenshot%202026-12-09%20at%2017.34.59.png
imagealt: "Ansys total deformation of our Ti-6Al-4V torque wrench handle at 600 in-lbf"
---

## Full Report

<div id="report-viewer"><p><em>The full report is being finalised and will be posted here soon.</em></p></div>
<script>
fetch("{{ '/assets/torque-wrench-report.pdf' | relative_url }}", { method: "HEAD" }).then(function (r) {
  if (r.ok) {
    document.getElementById("report-viewer").innerHTML = '<p><a href="{{ '/assets/torque-wrench-report.pdf' | relative_url }}">Open or download the full report (PDF)</a></p><iframe src="{{ '/assets/torque-wrench-report.pdf' | relative_url }}" width="100%" height="800" style="border: 1px solid #ccc;" title="Torque wrench design report"></iframe>';
  }
});
</script>

## Overview

For our MAE 3270 design project, my partner Katherine Krishtopa and I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The handle works as a cantilever spring: when torque is applied it bends, and its deflection at the grip is read against an indicator bar. The handle therefore has to be flexible enough to read clearly, with at least 1.0 in of deflection at 600 in-lbf, without yielding, growing a 0.04 in edge crack, or failing in fatigue over 10<sup>5</sup> fully reversed cycles.

We analysed the given baseline design with hand calculations and Ansys, then used what we learned to design, model and check an improved wrench in Fusion 360, Ansys Mechanical and Granta EduPack.

## The Baseline

The baseline handle is M42 tool steel, 16 in from the drive to the grip, with a 0.50 in by 0.45 in section. By hand it deflects only 0.421 in at 600 in-lbf (0.467 in in Ansys), and its safety factor against crack growth is 1.06, so it fails both the sensitivity and the fracture requirements. M42 is very strong but brittle: crack growth limits its working stress to about 19 ksi, far below what its strength would allow.

## Our Design

Combining the beam equations gives the key design relationship for the deflection at the grip, δ = 2σL<sup>2</sup>/(3Eh). For a fixed length, a sensitive wrench needs a high working stress σ, a low modulus E and a shallow section h. We compared candidate materials on the stress each safety factor allows and on weight and cost, and chose **Ti-6Al-4V (Grade 5, annealed)**: it has a low modulus for its strength, high fracture toughness, good fatigue strength, low density and excellent corrosion resistance. Our handle keeps the 16 in length with a 0.375 in by 0.625 in section.

| Result at 600 in-lbf | Baseline (M42) | Our design (Ti-6Al-4V) | Requirement |
|---|---|---|---|
| Load-point deflection (hand / FEM) | 0.421 in / 0.467 in | 1.13 in / 1.14 in | at least 1.0 in |
| Nominal bending stress | 35.6 ksi | 41.0 ksi | - |
| Static safety factor, X<sub>o</sub> | - | 2.78 | at least 2 |
| Crack growth safety factor, X<sub>K</sub> | 1.06 | 4.69 | at least 2 |
| Fatigue safety factor, X<sub>S</sub> | - | 1.54 | at least 1.5 |
| Handle weight | 1.04 lb | 0.60 lb | - |
| Material cost | $6.26 | $6.96 | - |

Our wrench is about 2.4 times as sensitive as the baseline (0.191 in of deflection per 100 in-lbf against 0.078 in), meets every safety factor using the lower end of each Granta property range, and is 42% lighter for about 11% more material cost.

## Checking the FEM

In both models Ansys shows a much higher peak stress than the beam formula (96.2 ksi against 35.6 ksi for the baseline, 70.2 ksi against 41.0 ksi for our design). The peak sits at the sharp corner where the handle meets the head, which is a stress singularity, not the stress the handle carries. To check this we placed probes along an outer edge of each handle. In both models the probed stress fell linearly toward the grip and matched beam theory to within 1%, extrapolating to 35.3 ksi (baseline) and 40.9 ksi (our design) at the drive. The safety factors are therefore based on the nominal stress; in a real wrench a fillet at the corner would keep the local stress close to it.

## Key Takeaways

- **Sensitivity and strength pull against each other.** A more flexible handle reads more clearly but runs at a higher stress, so material choice is about the allowable stress for a given stiffness, not strength alone.
- **The weakest failure mode sets the design.** For the baseline, crack growth, not yield, limited the stress, which is why a tougher material made the biggest difference.
- **FEM peaks need interpreting.** A sharp corner gives a stress that keeps rising as the mesh is refined; probing the handle away from the corner showed the model and the hand calculations agree.
- **Hand calculations and FEM check each other.** The design deflection agreed to within 1.2% (1.13 in by hand, 1.14 in in Ansys), which gave us confidence in both.
