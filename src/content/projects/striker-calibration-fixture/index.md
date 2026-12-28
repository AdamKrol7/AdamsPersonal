---
title: "Striker calibration fixture"
label: "Tesla"
order: 4.6
placeholder: "Tesla"
standfirst: "One adjustable reference part, so that three production lines set the liftgate striker in the same place."
cover: ./cover.png
coverAlt: "CAD model of the striker calibration fixture, two black blocks joined by a bar that holds the striker"
cutout: true
---

The striker is the metal loop that a car's rear liftgate latches onto. If it's in the wrong position, the liftgate won't pull itself fully closed. I designed this "golden" fixture as a mechanical engineering intern at Tesla in fall 2023.

## The problem

Three production lines each used their own jig to position the striker, and the jigs didn't always match. Strikers were ending up in different positions on the Model S, and fixing them was one of the top three repairs by hours.

## The design

![CAD of the fixture from behind](./model.png)

The idea is a single reference that every jig can be checked against. If a jig doesn't fit the golden fixture, the jig is what needs adjusting.

![Top view of the fixture, with its adjustment ranges marked](./top-view.png)

The blocks at each end move by up to 5 mm in two directions, and the plate that holds the striker moves by up to 3 mm. Slotted, countersunk holes make the adjustment possible. The two holes marked in green line up with the jig.

## Calibrating it

![Photo of the calibrated fixture with 6 mm of shims under each side of the striker](./calibrated.png)

I used shims to set the final position: 6 mm under each side of the striker.

![Photo of the fixture from above, with 1 mm of shims on the left and 8 mm on the right](./shims.png)

From above, it needed 1 mm on one side and 8 mm on the other.

## The result

The final version went into production as a 3D-printed part in December 2023. I estimated that it would prevent about half of the weekly repair hours for this problem and save one to three minutes at inspection.
