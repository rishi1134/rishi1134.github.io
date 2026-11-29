---
title: "EasyGo: Edge Vision-Based Real-Time Parking Space Detection"
collection: talks
permalink: /talks/easygo
level: Undergraduate
year: "2020"
category: edge-systems
order: 3
header:
  teaser: /images/easygo_thumb.svg
teaser: /images/easygo_thumb.svg
tags: ["Edge Inference", "Object Detection", "Raspberry Pi"]
affiliation: "IoT & Edge Computing (CSE3009) | VIT"
codeurl: "https://github.com/rishi1134/EasyGo"
excerpt: "One camera and a Raspberry Pi 3B+ replace per-stall sensors for parking occupancy. Vehicle detections are matched to hand-drawn stall polygons, and the occupancy state is pushed to a cloud database."
---

Most smart-parking systems put a sensor in every stall. **EasyGo** is an edge computer vision solution that eliminates dedicated in-ground hardware by using a single monocular camera paired with an edge microprocessor to continuously detect, track, and report individual parking slot occupancies in real time.

- **Code:** [github.com/rishi1134/EasyGo](https://github.com/rishi1134/EasyGo)

## How it works

1. **Detection.** MobileNet-SSD and YOLOv2 detect vehicles on the Pi.
2. **Stall mapping.** During a one-time setup, an operator draws a polygon around each stall. A stall is marked occupied when a vehicle box overlaps its polygon by more than an IoU threshold.
3. **Sync.** Occupancy changes are pushed to a cloud database, and a web/mobile front end reads the state from there.
