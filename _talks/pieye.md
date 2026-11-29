---
title: "Pi-Eye: Embedded Assistive Vision System for Visual Impairments"
collection: talks
permalink: /talks/pieye
level: Undergraduate
year: "2020"
category: edge-systems
order: 2
header:
  teaser: /images/pieye_arch.svg
teaser: /images/pieye_arch.svg
teaser_fit: contain
tags: ["Assistive Vision", "Embedded Systems", "Object Detection"]
affiliation: "Embedded Systems Design (ECE4003) | VIT"
excerpt: "A wearable camera that names objects and their colours aloud for people with low vision or colour-vision deficiency. It switches between a continuous pointer-guided mode and a low-power on-demand mode based on battery level."
---

Pi-Eye is a wearable prototype for people with low vision or colour-vision deficiency. A small camera captures the scene, an embedded board identifies an object and its colour, and the result is read out through an earphone. I built it for the course *ECE4003 Embedded Systems Design* at VIT.

## System design

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/pieye_arch.svg" alt="Pi-Eye system architecture with MaxMode and MinMode pipelines">
  <figcaption><strong>Figure 1.</strong> System architecture. A battery-driven state machine routes camera input to one of two pipelines. Both end in the same step, which names the object and the dominant colour inside its region and speaks the result.</figcaption>
</figure>

The board has a limited power budget, so the device runs in one of two modes.

**MaxMode** (battery above a threshold). The camera streams continuously, and every 10th frame goes into a buffer. The user points at an object with a pen. A small CNN locates the pen tip, the region around the tip is cropped, and the object in that region is classified and its colour named. The user can ask about one specific object in a cluttered scene.

**MinMode** (battery below the threshold). The device stays idle until the user presses a button. The interrupt triggers a single capture, a TensorFlow object detector runs on that frame, and the device reports each detected object with the dominant colour inside its box.
