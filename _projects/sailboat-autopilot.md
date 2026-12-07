---
layout: project
title: "No Hands On Deck: Autonomous Sailboat Steering"
description: "MAE 3260 group project on autopilot and windvane steering for the Vaimos sailboat robot"
---

For our MAE 3260 (System Dynamics) final project, my group studied how an autonomous sailboat can steer itself. Starting from Clement's published nonlinear model of the Vaimos sailboat robot, we reduced the yaw dynamics to a shared first-order Nomoto steering model. Each member then used that model for a different steering problem: the open-loop model and its speed dependence, a proportional autopilot for course changes, a PI autopilot that rejects weather helm and waves, and a passive windvane self-steering gear.

**My section: Course Change Autopilot.** I designed a proportional heading controller for a 30° course change, added a ±25° rudder limit and a 0.5 s servo lag, and used the Routh criterion to find the highest gain before the turn starts to oscillate (k<sub>p</sub> < 27.6). With the realistic actuator, k<sub>p</sub> ≈ 1.2 gives the fastest clean turn: it settles in 9.2 s with no overshoot while the rudder stays within its limit.

**Team:** Kayla Palumbo, Sofia Savoia, Henry Ainscough, Katherine Krishtopa

[Download the full report]({{ "/assets/MAE%203260%20Final%20Group%20Work_%20Exploring%20a%20System%20of%20Interest.pdf" | relative_url }}) in PDF format.

<iframe src="{{ "/assets/MAE%203260%20Final%20Group%20Work_%20Exploring%20a%20System%20of%20Interest.pdf" | relative_url }}" width="100%" height="900" style="border: none;"></iframe>
