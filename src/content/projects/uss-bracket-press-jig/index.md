---
title: "USS bracket press jig"
label: "Tesla"
order: 2
placeholder: "Tesla"
standfirst: "A quick-release jig that presses ultrasonic sensor brackets onto Falcon doors while the adhesive takes hold."
cover: ./cover.png
coverAlt: "CAD model of the final aluminum press jig, a Y-shaped black part"
cutout: true
home: 1
---

Ultrasonic sensors in the Model X Falcon doors help the doors open without hitting anything. Each sensor sits in a bracket that is glued to the door. I worked on this as a mechanical engineering intern at Tesla in Fremont in fall 2023.

## The problem

Some brackets weren't bonding well enough, and a loose bracket can stop the door from opening or closing properly. The adhesive needs firm, even pressure to spread across the whole surface, and the bracket's own design and the heating and cooling of the outer panel affected that too.

![CAD of the jig mounted on the inside of a Falcon door, with a close-up of the lock](./on-door.png)

The picture shows the jig on the inside of the door. The close-up on the right shows the lock that holds it in place.

## The design

I went through several versions of the part that holds the bracket, then designed a quick-release lock so that an operator could clamp the jig and remove it quickly. I modeled it in CATIA and 3D printed each version, which let me test ideas on real doors before anything was machined.

![Seven versions of the jig body, from a simple plate to the final aluminum design](./versions.png)

The picture shows the versions in order. The two on the right are the final 3D-printed test part and the final aluminum design.

![Parts of the quick-release lock: housing, washer, pin, spring and red knob](./lock-parts.png)

The lock is a spring-loaded pin with a knob on the end. I designed the three parts on the left; the spring and the knob are off the shelf.

## The result

The lock parts were machined, and a 3D-printed version of the aluminum design ran for a full shift on the line and held up. Testing showed that the adhesive spread further across the bracket, which gives a stronger bond. The next step was machining the whole jig.

The jig was part of a wider effort with five other engineers to improve bracket adhesion, with projected savings of $2.2M a year.

## The rest of the internship

In four months at Tesla I completed 21 projects, with 15 original CAD designs and more than 150 iterations. I also:

- Ran tolerance analysis to fix fit problems in earlier designs
- Took on projects outside the process team
- Supported reviews of CNC machining, injection molding, stamping, anodizing and adhesives

What I took from it: get a rough part into someone's hands early, because the operator will find the problem faster than I will at a desk.

Other projects from the same internship are the [trim guards](/design/trim-guards/), the [busbar jig](/design/busbar-jig/) and the [striker calibration fixture](/design/striker-calibration-fixture/).

The [sensor support fixture](/design/sensor-support-fixture/) was designed to work alongside the press jig.
