---
title: "Vehicle-to-Vehicle Communication using Free Space Optics"
collection: talks
permalink: /talks/ocn
level: Undergraduate
year: "2020"
category: exploratory
order: 4
header:
  teaser: /images/ocn_block.png
teaser: /images/ocn_block.png
tags: ["Free-Space Optics", "Embedded Systems", "Link-Layer Protocols"]
affiliation: "Optical Communication Networks (ECE4005) | VIT"
excerpt: "A laser-and-photodetector link that sends braking, lane-change and speed messages between vehicles, using a 17-bit frame with bit stuffing and stop-and-wait retransmission."
---

Radio frequency (RF) bands utilized for vehicular communications face increasing spectrum congestion and susceptibility to electromagnetic interference. Free-Space Optics (FSO) offers an alternative, highly directional line-of-sight communication medium with high data integrity.

In this project, developed for *ECE4005 - Optical Communication Networks* at Vellore Institute of Technology, I designed and prototyped an end-to-end Free-Space Optical Vehicle-to-Vehicle (V2V) telemetry system from scratch, complete with custom transceivers, a physical-layer framing protocol, and error-recovery mechanisms.

## Hardware

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/ocn_block.png" alt="Transmitter and receiver block diagram">
  <figcaption><strong>Figure 1.</strong> Transmitter and receiver block diagram.</figcaption>
</figure>

**Transmitter.** A microcontroller reads the braking state, the lane-change indicator and the speed, packs them into a frame, and switches a laser diode on and off.

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/ocn_cir1.png" alt="Laser transmitter circuit">
  <figcaption><strong>Figure 2.</strong> Laser transmitter and driver stage.</figcaption>
</figure>

**Receiver.** A photodetector and threshold stage recover the bit stream, and a second microcontroller synchronises on frames and decodes them.

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/ocn_cir2.png" alt="Optical receiver circuit">
  <figcaption><strong>Figure 3.</strong> Optical receiver with signal conditioning.</figcaption>
</figure>

## Protocol

Each frame is 17 bits: a 4-bit header (`1011`), 9 data bits, and a 4-bit trailer (`1010`). The data bits are 1 bit for lane change (left/right), 1 bit for braking, and 7 bits for speed (0–127 km/h).

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/ocn_frame.png" alt="17-bit frame layout">
  <figcaption><strong>Figure 4.</strong> Frame layout.</figcaption>
</figure>

- **Bit stuffing** keeps the header and trailer patterns from appearing inside the data, so the receiver does not lock onto a false frame boundary.
- **Stop-and-wait ARQ.** The sender waits for an optical ACK and resends the frame after a 1.5 s timeout. If bits are lost, the receiver resynchronises on the next header.

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/ocn_op.jpg" alt="Oscilloscope traces of transmitted and received pulses">
  <figcaption><strong>Figure 5.</strong> Oscilloscope traces of the transmitted and received pulse trains.</figcaption>
</figure>
