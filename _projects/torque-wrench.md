---
layout: project
title: Torque Wrench Design
description: Designing a 600 in-lbf indicating torque wrench with hand calculations, materials selection and FEM
technologies: [Python, Ansys Mechanical, Autodesk Fusion, Ansys Granta EduPack]
image: /assets/images/torque-wrench-photo.svg
---
<style>
.tw-toc{background:#f4f6f9;border:1px solid #dde2ea;border-radius:8px;padding:12px 18px;margin:16px 0}
.tw-toc ol{margin:6px 0 0 0;padding-left:22px}.tw-toc li{margin:3px 0}.tw-toc ol ol{list-style:none;padding-left:14px}
.tw-back{text-align:right;font-size:0.85em;margin-top:4px}
table{display:block;overflow-x:auto;font-size:0.92em}
blockquote{background:#fff8e6;border-left:4px solid #e0a800;color:#333;padding:8px 12px;margin:12px 0}
blockquote p{margin:0}
</style>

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

<a id="contents"></a>
<div class="tw-toc" markdown="0">
<strong>Contents</strong>
<ol>
<li><a href="#baseline-hand">Baseline design: hand calculations</a></li>
<li><a href="#baseline-fem">Baseline design: FEM</a></li>
<li><a href="#improving">Improving the design</a>
<ol><li><a href="#design-relationship">3.1 A useful design relationship</a></li>
<li><a href="#material-selection">3.2 Material selection</a></li>
<li><a href="#final-dimensions">3.3 Final dimensions</a></li></ol></li>
<li><a href="#final-design">Final design: CAD and FEM</a></li>
<li><a href="#reflection">Reflection</a></li>
<li><a href="#script">Appendix: hand-calculation script</a></li>
</ol>
</div>

{% include tw-sec1.md %}

{% include tw-sec2.md %}

{% include tw-sec3.md %}

{% include tw-sec4.md %}

{% include tw-sec5.md %}

