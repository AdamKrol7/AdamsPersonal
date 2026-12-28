---
title: "Sensor support fixture"
label: "Tesla"
order: 3
placeholder: "Tesla"
standfirst: "A fixture to hold the Falcon door steady from behind while the sensor bracket is pressed on."
cover: ./cover.jpg
coverAlt: "Support fixture prototype pressed against the outside of a red Falcon door"
---

This is the companion to the [USS bracket press jig](/design/uss-bracket-press-jig/). I designed it during my internship at Tesla in fall 2023.

## The problem

The outer side of the Falcon door flexed when an operator pressed on it. Some of the force went into bending the door instead of into the bracket, so a better press jig could only do so much.

## The options

I looked at five ways to support the door:

- a scissor fixture, lifted through the window and clamped to the door and the jig
- a magnetic press fixture
- a moving support on the door carrier arm
- a permanent support on the carts
- a removable support on the carts

## The design

I went with a removable support on the carts: a bar across the outside of the door, with a leg at each end and a pad in the middle that backs up the panel.

![CAD of the support bar across the outside of the door](./fixture-cad.png)

The legs went through a few versions. A magnetic one would have rotated when the pad was pushed, and a two-piece one meant operators would have to put it together every time.

![Earlier leg designs: a magnetic version and a two-piece version](./legs.png)

The pad had to match the curve of the door. A flat pad didn't spread the support evenly, and a pad in two pieces could drift out of line. Bare 3D-printed plastic (PLA) would likely have marked the door.

![Earlier pad designs, including a flat pad and a two-piece curved pad](./pad.png)

The next picture is a section through the later pad. The red layer is the face that touches the door, held on with screws so it can be replaced. The other end slides onto a standard aluminum extrusion.

![Section through the final pad, attached to an aluminum extrusion](./pad-section.png)

## The result

I got as far as a prototype on a real door.

![Support fixture prototype pressed against the outside of a red Falcon door](./cover.jpg)

The project was on hold when I left, because of concerns that the fixture could damage the door's paint. It would have worked together with the press jig.

If I picked it up again, I'd start with the pad material and test it on painted scrap panels before anything touched a car.
