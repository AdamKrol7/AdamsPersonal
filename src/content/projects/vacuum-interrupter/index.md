---
title: "Vacuum interrupter"
label: "S&C"
order: 1
placeholder: "S&C Electric"
standfirst: "A simulation and a test rig for the hammer blow that breaks a vacuum interrupter's contacts apart."
cover: ./cover.png
coverAlt: "Cutaway of a vacuum interrupter with copper contacts inside a white housing"
cutout: true
home: 3
---

A vacuum interrupter is the part of high-voltage switchgear that cuts the current when something goes wrong. Two contacts sit inside a sealed vacuum chamber. When a fault is detected, one of them has to pull away from the other very quickly.

From September 2024 to May 2025 I led a team of four on a contract project with S&C Electric to model and test that motion.

![Labeled cutaway of a vacuum interrupter showing the fixed and movable contacts, conductors, arc shield, bellows and insulator](./parts.png)

The two contacts in the middle are what matter here. The lower one moves, and the bellows below it lets it travel without breaking the vacuum seal.

## The problem

As the contacts close, an arc can jump the gap just before they touch. It melts the surfaces, and they weld together as they cool. To open again, the mechanism has to break that weld first.

It does this with a hammer blow: a moving mass strikes the movable contact.

![Section drawing of the drive mechanism connected by a rod to the interrupter](./mechanism.png)

The drawing shows the full assembly from the side. The spring mechanism is on the left and the interrupter is the large block on the right. The rod between them carries the blow.

We set out to deliver at least 600 N within 8 ms, using no more than 5 J of stored energy and keeping each mass under 1,000 g.

## The model

We built the impact in ANSYS Explicit Dynamics, including friction, plastic deformation and heat. The inputs are adjustable, so an engineer can change the masses and speeds and see how the force responds.

![ANSYS stress plot of the impactor and rod](./stress.png)

The plot shows the stress in the parts 6 milliseconds into the simulation. Red is the highest, near the far end of the rod.

## The test rig

To check the model, we built a physical rig with parts from S&C. We replaced the usual springs with pneumatic actuators so that every hit used the same energy. A load cell and high-speed data acquisition recorded the peak force, and that data fed a MATLAB algorithm.

![CAD model of the vertical test rig](./test-rig.png)

## The result

![Scatter chart of reaction force against mass ratio, falling as the ratio rises](./force-chart.png)

Each dot is one combination of masses. As the impactor gets heavier compared with the contact, the peak force drops.

- Lighter, faster impactors gave higher peak forces and used their energy better.
- A mass ratio between 0.9 and 1.1 gave the best balance of sharp force and contact time.
- Peak forces in the simulation and on the rig agreed to within about 5 to 10%.

S&C received a validated model that its engineers can adjust for future designs.

Building the rig alongside the model was worth it. Agreement within 10% is what makes the simulation something S&C can trust for designs we never tested.
