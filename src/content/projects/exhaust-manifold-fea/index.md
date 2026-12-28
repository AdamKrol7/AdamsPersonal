---
title: "Exhaust manifold FEA"
label: "ANSYS"
order: 8
placeholder: "ANSYS"
standfirst: "Can a stainless steel exhaust manifold survive its own heat? I compared it with titanium in ANSYS to find out."
cover: ./cover.png
coverAlt: "Simulation plot of an exhaust manifold with three inlets, colored from blue to red"
cutout: true
home: 5
---

An exhaust manifold collects hot gas from the engine's cylinders and sends it down a single pipe. The three openings in the picture are the inlets, where gas enters at 525 K. The colors show the safety factor for stainless steel: blue areas are safe, and red ones are at risk.

This was the final project for ME 396 at the University of Illinois at Chicago.

![Simulation plot of an exhaust manifold with three inlets, colored from blue to red](./cover.png)

## What I tested

- Stainless steel with realistic cooling, as the baseline
- Stainless steel with no outside cooling, to see how heat moves through the metal alone
- Titanium, as a stronger alternative

![Temperature plot of the manifold, with a hot red pipe and cooler flanges](./temperature.png)

The pipe gets close to the temperature of the gas, while the flanges stay cooler.

## What I found

| | 316 stainless steel | Titanium |
|---|---|---|
| Peak stress | 802 MPa | 309 MPa |
| Maximum deformation | 1.26 mm | 0.99 mm |
| Safety factor | 0.64 | 3.0 |

A safety factor below 1 means the part is expected to fail. For stainless steel, the weakest areas were around the inlet flanges, where cracks could form over time.

![Stress plot of the stainless steel manifold](./stress.png)

I also ran the gas flow in Fluent and found a slight imbalance near the outlet. That could put uneven back pressure on the cylinders and cost some performance.

![Lines showing the speed of the gas through the manifold](./flow.png)

The gas speeds up as the three inlets join and head for the outlet.

## The result

The stainless steel design wasn't strong enough for long-term use under these conditions. I recommended titanium, which had a much larger margin of safety.

Titanium costs a lot more than stainless steel, so a next step would be to see whether thicker flanges or a better shape could get stainless steel over the line.
