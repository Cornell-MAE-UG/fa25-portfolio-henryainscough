---
layout: project
title: Fluid Mechanical Dissection
description: "Team Spear's teardown of a Troy-Bilt TB75SS string trimmer and a fluid-mechanics analysis of its diaphragm carburetor"
technologies: [Fluid Mechanics, Mechanical Teardown, Video Scripting and Editing]
---

## Dissection Video

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 1.5em;">
  <iframe src="https://www.youtube.com/embed/HpwQU-yUUuI" title="Team Spear: Fluid Mechanical Dissection" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

## Teardown Walkthrough

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 1.5em;">
  <iframe src="https://www.youtube.com/embed/cnSGU9MQO_w" title="Weed Whacker Disassembly Walkthrough" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

## Overview

For the Fluid Mechanical Dissection project in How Fluid Machines Work, my team, Team Spear, took apart a Troy-Bilt TB75SS gas string trimmer and explained how air and fuel move through it. The trimmer runs on a 31 cc two-stroke engine fed by a diaphragm carburetor. We disassembled the whole machine, from the drive shaft and bump-feed head to the air intake, carburetor, cylinder and crankcase, then built a simplified model of the carburetor to answer a design question: what happens to the fuel supply if the venturi throat is made 25% wider?

## My Contributions

- **Teardown:** I removed the cylinder block and took apart the carburetor myself, taking out the screws and covers to expose the metering chamber, diaphragm and fuel-mixture adjustment.
- **Script:** I wrote the script for the dissection video, turning the team's carburetor model and calculations into a single explanation that runs from how the carburetor works to the design question.
- **Editing:** I edited the final submitted dissection video.
- **Narration and filming:** Narration was split evenly across the team, and I narrated my share. All of us filmed.

The other parts of the teardown and the analysis itself were team work, and I don't claim them as my own.

## The Analysis

Air drawn through the carburetor speeds up as the passage narrows from the 0.550 in inlet to the 0.312 in throat. By continuity, the throat velocity is (0.550 / 0.312)² ≈ 3.11 times the inlet velocity. Bernoulli's equation then gives the pressure drop at the throat. With an inlet velocity of 15 m/s and air density of 1.2 kg/m³, the drop is about 1.17 kPa. That pressure difference pulls fuel through a 0.075 in jet. Treating the jet as an orifice (Q = C<sub>d</sub>A√(2Δp/ρ<sub>f</sub>), with C<sub>d</sub> = 0.7 and gasoline at 740 kg/m³) gives about 214 mL/min of fuel.

Widening the throat by 25%, to 0.390 in, cuts the velocity ratio to about 1.99 and the pressure drop to about 0.40 kPa. Fuel flow falls to about 125 mL/min, roughly 42% less, so the engine would run much leaner. The model assumes steady, incompressible, one-dimensional, inviscid flow up to the throat (valid here since the Mach number stays below 0.3) and a constant discharge coefficient.

## What I Learned

- **Why a trimmer uses a diaphragm carburetor.** A float-bowl carburetor relies on gravity to hold the fuel level, so it only works upright. A string trimmer is swung around at every angle, so it uses a flexible diaphragm instead. Low pressure in the metering chamber pulls the diaphragm in against atmospheric pressure, which presses the metering lever and opens the inlet needle valve to let fuel in. It made sense once I saw it, but taking the carburetor apart and seeing the diaphragm and lever in place made the mechanism concrete.
- **Small geometry changes have large effects.** A 25% change in throat diameter changes fuel delivery by about 42%, because the pressure drop depends on the square of the velocity ratio.
