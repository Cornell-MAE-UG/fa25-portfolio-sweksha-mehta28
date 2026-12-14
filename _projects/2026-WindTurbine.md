---
layout: project
title: Designing a Wind Turbine Blade 
description: MAE 4272 - Fluids and Heat Transfer Laboratory, Cornell University, Fall 2026. Team - Sweksha Mehta, Maya Watts, Lucas Libshutz 
technologies: [MATLAB, Fusion 360]
image: /assets/images/IMG_1427.jpeg
---
**Project Overview**

Our team was asked to design a single 3D-printed blade for a small wind turbine, then build it and test it in a wind tunnel. The challenge was to extract as much power as possible from a 15 m/s wind while using as little material as possible. The blade also had to meet real manufacturing and structural limits. It had to fit a 6 inch length, stay under 2 inches of axial depth, and keep every feature thick enough to print. It also had to stay strong and stiff enough to survive worst-case loading if the generator disconnected. We started from a reference blade from an earlier lab and set out to beat it, with the hypothesis that a slim, linearly tapered blade could match the power of much larger blades with about a third of the material.

**Design Process**

Rather than refine one design by hand, we built a physics-based model of the blade and searched the design space systematically. We used blade element momentum theory, which accounts for how a spinning blade slows the wind passing through it and keeps the model from simply favoring the widest blade. We swept 17,667 candidate blades across four parameters including the design tip-speed ratio, the design angle of attack that sets the twist, and the chord at the root and at the tip. Every candidate had to pass a set of constraints before its power counted. The geometric limits came from the course pre-print checklist. The blade could be no longer than 6 inches beyond the hub and no deeper than 2 inches along the wind direction. We designed to 1.9 inches to leave room for the hub attachment. Every feature had to be at least 0.025 inches thick to print reliably, which set a minimum tip chord of 5.29 mm. The root chord was capped at 70 mm so the blade would fit the supplied hub.

We added structural limits of our own, because without them the least-material design is just the thinnest blade, and an early unconstrained run picked a blade that would have broken and bent more than 300 mm. We required a factor of safety of at least 2 on the strength of the printed Accura 25 resin and a tip deflection of no more than 10% of the tip radius (17.8 mm). Both were checked at free rotation, the worst case if the generator disconnects and nothing limits rotor speed. Among the designs that passed every constraint, we picked the lowest-volume one within 95% of the best possible power. The constraints shaped the result directly. The tip chord sits just above the printability limit at 5.5 mm, and the predicted tip deflection of 16.7 mm is close to its limit, so stiffness governs the design while strength has a factor of safety above 5. The final blade is predicted to deliver 81.4 W from 9.6 cm³ per blade, which is 96% of the best feasible power at about a third of the material. Compared with the reference blade, it delivers about 2% more power with 30% less material. Below is a CAD model of our finalized design. 

![Blade CAD Model]({{ '/assets/images/blade_cad.jpg' | relative_url }})


**Testing Summary**

As mentioned previously, we printed 3 blades in Accura 25 and mounted them on the supplied hub on a brake that measures rotation speed, torque, and power. At wind speeds of about 4, 5, 6, and 7 m/s, we increased the brake load in small steps and recorded corresponding RPM, torque, and power until the rotor stalled. Power rose sharply with wind speed, reaching 0.686 W at 5.25 m/s, 1.76 W at 6.25 m/s, and 3.42 W at 7.15 m/s. The most useful finding was that the best-performing RPM shifted with wind speed, so no single fixed RPM was optimal. The tunnel speeds were well below our 15 m/s design condition, so our tests characterized how the blade behaves rather than confirming the model's peak prediction directly. If we iterated, we would design around tip-speed ratio instead of a fixed RPM and refine the twist and chord over the mid-to-outer span. Below is the data collected for RPM vs Wind Speed visualized. 

![Best Power RPM vs Wind Speed]({{ '/assets/images/best_power_rpm_vs_wind_speed.jpg' | relative_url }})

**My Contribution**

I designed the experimental protocol used to evaluate our blade in the wind tunnel. This included choosing the wind speeds to test (about 4, 5, 6, and 7 m/s), defining the brake-loading procedure (stepping up the brake current in small increments and recording rotation rate, torque, and power until the rotor stalled), and deciding which measurements would let us compute power and torque curves for the blade. I also ran the tests and processed the data in MATLAB to produce the power and torque curves. This work ties the design to the physical hardware, because the experiment determines whether a model prediction can be checked against measured performance. 