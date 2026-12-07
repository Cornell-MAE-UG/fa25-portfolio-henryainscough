---
layout: project
title: "No Hands On Deck: Autonomous Sailboat Steering"
description: "MAE 3260 group project on autopilot and windvane steering for the Vaimos sailboat robot"
technologies: [MATLAB]
image: /assets/images/istockphoto-830496096-612x612.jpg
---

## Full Report

[Open or download the full report (PDF)]({{ "/assets/MAE%203260%20Final%20Group%20Work_%20Exploring%20a%20System%20of%20Interest.pdf" | relative_url }})

## Overview

For our MAE 3260 (System Dynamics) final project, my group (Kayla Palumbo, Sofia Savoia, Katherine Krishtopa and I) looked at how a robotic sailboat can hold and change its own heading. Autonomous sailboats can collect ocean data for months on wind power alone, but with nobody at the helm the heading wanders: weather helm turns the bow toward the wind, waves push it around, and nothing brings it back.

Our starting point was Clement's published nonlinear model of the Vaimos sailboat robot. With boat speed held constant and small angles assumed, its yaw equation reduces to a first-order Nomoto steering model, G(s) = K / (s(Ts + 1)), with T ≈ 0.167 s and K ≈ 0.29 1/s. Working from one shared model let each of us take on a different part of the same boat:

- **Open-loop model (Kayla):** state-space and transfer-function forms, Bode plots at three boat speeds, and rudder-step tests against the full nonlinear model.
- **Course-change autopilot (me):** a proportional heading controller for 30° turns with a ±25° rudder limit and a 0.5 s servo lag, plus a Routh analysis of the highest gain before the turn oscillates.
- **Disturbance rejection (Sofia):** P versus PI control against weather helm and wave disturbances.
- **Passive windvane self-steering (Katherine):** a wind vane linked to the rudder that steers the boat with no motor or battery.

### My part: course-change autopilot

I first designed the autopilot with an ideal rudder. Commanding the rudder in proportion to the heading error with a gain of 1.2 gives two real closed-loop poles at −0.37 and −5.6 rad/s, so the boat turns through 30° with no overshoot, and because the boat itself acts as an integrator it ends exactly on the new heading. The catch is that at the start of the turn this controller asks for 36° of rudder, well past the 25° stall limit, so it could never be built as designed.

I then added the real actuator: a ±25° rudder limit and a servo modeled as a 0.5 s first-order lag. The limit pins the rudder at 25° for the first 1.4 s, and the servo makes the loop third order, but the turn still completes cleanly, settling in 9.2 s with no overshoot and a peak rudder angle of 24.5°. Using the Routh criterion on the third-order loop, I found that the turn starts to oscillate once the gain passes about 27.6, with a swing period of about 1.8 s. A high-gain test at 20 started the turn faster but overshot by 2.1°, swung the rudder from +25° to −18°, and took no less time to settle, so a gain of about 1.2 gives the best turn for this boat.

## Key Takeaways

- **A linear model goes a long way.** The Nomoto model was within 1.3% of the full nonlinear model for a 5° rudder step, but overestimated the yaw rate by 6.5% for a 20° step because rudder drag slows the boat. It is reliable for small corrections and less so for hard turns.
- **Boat speed changes steering strength, not steering speed.** Going from 0.5 to 1.74 m/s raised the rudder-to-heading gain by about 10.9 dB while the 6 rad/s break frequency stayed put.
- **The actuator sets the real limits.** The ideal autopilot is stable at any gain, but the 0.5 s servo lag caps it at about 27.6, and the 25° rudder limit rules out the ideal design altogether.
- **More gain is not a faster turn.** Raising the gain from 1.2 to 20 got the turn started sooner but added overshoot and rudder work without settling any faster (10.8 s versus 9.2 s).
- **Constant disturbances need integral action.** Weather helm is equivalent to a 5.4° rudder offset. Proportional control leaves the boat about 4.5° off course, while PI control removes the error in about 25 s. A 3° wave disturbance at about 1 rad/s produced only about 0.9° of heading oscillation with either controller.
- **Passive steering can keep up with active steering.** The windvane's dynamics are much faster than the boat's, so it steered a 30° turn almost exactly like the proportional autopilot with no power at all, though it shares the same weather-helm offset and follows the wind rather than a compass heading.
