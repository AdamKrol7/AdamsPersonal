---
title: "Busbar jig"
label: "Tesla"
order: 4.3
placeholder: "Tesla"
standfirst: "A jig that replaced a crowbar for seating a stiff power cable on the assembly line."
cover: ./cover.png
coverAlt: "CAD model of the final busbar jig, a black part with one arm and a stem for a handle"
cutout: true
---

On the Model S and Model X line, one busbar didn't line up with its slot, so an operator had to force it into place with a crowbar. I took this on as a mechanical engineering intern at Tesla in fall 2023.

A busbar is a stiff, heavy-duty conductor. The orange ones here carry high-voltage power between the charge port and the battery.

## The problem

The busbar sat about 23 mm off in one direction and 7 mm in another. Using the crowbar took 20 to 30 lb of force, kept the operator from turning freely and could cause injury. The safety team wanted crowbars out of the factory, and I had only seen two people on the day shift do this job.

## Finding the cause

I followed the busbar from bending and inspection to the station where it goes in, then walked the line with the engineers. It was meant to be installed battery side first, but it was going in charge port side first. On the tester, installing it that way shifted it by the same amount.

Changing the install order would have been the real fix, but that takes time. The jig was something operators could use right away.

## The design

![CAD of the first version, clamped over the busbar connector](./version-1.png)

The first version was hard to position, only worked on the Model X and needed as much force as the crowbar.

![Stress plot and side view of the second version, attached to a lever clamp](./version-2.png)

The second version went through five iterations. It was a 3D-printed part on a lever clamp, with arms to guide the busbar sideways. The thin shape was too weak, and the lever pushed the busbar up instead of down into its slot.

![CAD of the final jig](./cover.png)

The final version is much thicker and has no moving parts. The arm hooks the connector, and the stem on top bolts to a long handle, so the operator can push from a comfortable position.

## The result

![The jig in use inside a car, with a long handle](./in-use.png)

The final jig was machined out of aluminum and used on the line. The associates who used it told me how much they appreciated it.

That feedback meant more to me than any of the numbers.
