---
title: "3D Surgical Instrument Asset Generation with SAM3 and NeuS2"
collection: talks
permalink: /talks/instrument3d
level: Graduate
venue_badge: "Ongoing"
year: "2026"
category: core-cv
order: 2
header:
  teaser: /images/i3d_card.jpg
teaser: /images/i3d_card.jpg
tags: ["3D Reconstruction", "Neural Surfaces", "Segmentation", "Synthetic Data"]
affiliation: "Ongoing research | University at Buffalo"
excerpt: "My first work in 3D reconstruction: a custom SAM3 and NeuS2 pipeline that turns iPhone photos into true-scale 3D assets of surgical instruments, toward scaling synthetic training data and digital-twin-based verification."
---

3D reconstruction is a new area for me. I am building a custom SAM3 and NeuS2 pipeline to construct a 3D model catalog of surgical instruments, meant to scale synthetic datasets and to support digital-twin-based verification in future architectures. This is ongoing work: the pipeline runs end to end, and the assets below are my first results from it.

## Pipeline

<div class="hflow-wrap">
<div class="hflow">

  <!-- row 1: camera calibration -->
  <div class="hflow-tile" style="grid-area: v1;">
    <video autoplay muted loop playsinline preload="auto" poster="{{ site.baseurl }}/images/i3d_calibration.jpg" aria-label="Calibration photos of the ChArUco board">
      <source src="{{ site.baseurl }}/assets/videos/i3d_calibration.mp4" type="video/mp4">
    </video>
    <span>Calibration set, 26 photos</span>
  </div>
  <div class="hflow-arrow" style="grid-area: a1;"></div>
  <div class="hflow-node" style="grid-area: p1;">Camera calibration <small>ChArUco board &rarr; pose per photo, in mm</small></div>
  <div class="hflow-line" style="grid-area: l1;"></div>
  <div class="hflow-join hflow-join--top" style="grid-area: m1;"></div>

  <!-- row 2: segmentation -->
  <div class="hflow-tile" style="grid-area: v2;">
    <video autoplay muted loop playsinline preload="auto" poster="{{ site.baseurl }}/images/i3d_input.jpg" aria-label="Turntable photos of the instrument">
      <source src="{{ site.baseurl }}/assets/videos/i3d_input.mp4" type="video/mp4">
    </video>
    <span>iPhone photos, 350</span>
  </div>
  <div class="hflow-arrow" style="grid-area: a2;"></div>
  <div class="hflow-node hflow-node--model" style="grid-area: p2;">SAM3 <small>fine-tuned on surgical instruments</small></div>
  <div class="hflow-arrow" style="grid-area: b2;"></div>
  <div class="hflow-tile hflow-tile--tail" style="grid-area: o2;">
    <video autoplay muted loop playsinline preload="auto" poster="{{ site.baseurl }}/images/i3d_masked.jpg" aria-label="Instrument masks from SAM3">
      <source src="{{ site.baseurl }}/assets/videos/i3d_masked.mp4" type="video/mp4">
    </video>
    <span>Instrument masks</span>
  </div>
  <div class="hflow-join hflow-join--bottom" style="grid-area: m2;"></div>

  <!-- shared stages -->
  <div class="hflow-arrow" style="grid-area: x;"></div>
  <div class="hflow-node hflow-node--model" style="grid-area: n;">NeuS2 <small>neural surface reconstruction</small></div>
  <div class="hflow-arrow" style="grid-area: c;"><span>mesh</span></div>
  <div class="hflow-node hflow-node--blender" style="grid-area: bl;">Blender <small>cleanup, PBR material, studio scene</small></div>
  <div class="hflow-arrow" style="grid-area: d;"></div>
  <div class="hflow-tile hflow-tile--wide" style="grid-area: f;">
    <video autoplay muted loop playsinline preload="auto" poster="{{ site.baseurl }}/images/i3d_senn.jpg" aria-label="Turntable render of the reconstructed Senn retractor">
      <source src="{{ site.baseurl }}/assets/videos/i3d_senn.mp4" type="video/mp4">
    </video>
    <span>3D asset</span>
  </div>

</div>
</div>

**Capture.** The instrument sits on a turntable next to a printed ChArUco board, a checkerboard with coded markers. All photos are taken with an iPhone as the turntable rotates, from 3 camera heights: 350 photos in all.

**Camera calibration.** A separate set of 26 board photos calibrates the phone's lens. The board visible in each turntable photo then gives that photo's exact camera position and angle, in millimetres.

**Segmentation with SAM3.** A SAM3 model fine-tuned on surgical instruments outlines the instrument in every photo and separates it from the board, the cup and the turntable. A rough polygon tells it where to look, and SAM3 traces the true edges, including the gaps between the tines of a rake retractor.

**Reconstruction with NeuS2.** NeuS2 takes the masked photos and their camera poses and learns a single 3D surface that agrees with every view. The result is a watertight mesh at true scale.

**Finishing.** In Blender the mesh is cleaned up and smoothed, then given a polished surgical-steel material and rendered on a turntable.

## The hard part

Surgical instruments are close to the worst case for photo-based 3D reconstruction. They are polished stainless steel, so they are highly reflective: the highlights move with every camera angle, and mirror-like surfaces are a known failure case for neural surface methods. They are also thin, with tiny crevices, serrations and tines that only show up if the capture has enough resolution. Getting both right from ordinary iPhone photos, rather than a dedicated scanner, is the main open problem in this project.

## Initial generated assets

These are first results, not finished models. The overall shape and true scale come through, but fine detail is still soft and reflections leave artifacts on the surface. Improving the capture and the reconstruction of reflective, finely detailed parts is what I am working on next.

<div class="model-stack">
  <figure class="asset-row">
    <div class="asset-ref">
      <img src="{{ site.baseurl }}/images/i3d_ref_senn.jpg" alt="Photo of a real Senn retractor" loading="lazy">
      <span>Real instrument</span>
    </div>
    <div class="asset-render">
      <video autoplay muted loop playsinline preload="metadata" poster="{{ site.baseurl }}/images/i3d_senn.jpg" aria-label="Senn retractor turntable render">
        <source src="{{ site.baseurl }}/assets/videos/i3d_senn.mp4" type="video/mp4">
      </video>
      <span>Generated 3D asset</span>
    </div>
    <figcaption>Senn retractor</figcaption>
  </figure>
  <figure class="asset-row">
    <div class="asset-ref">
      <img src="{{ site.baseurl }}/images/i3d_ref_s_retractor.jpg" alt="Photo of a real S-retractor" loading="lazy">
      <span>Real instrument</span>
    </div>
    <div class="asset-render">
      <video autoplay muted loop playsinline preload="metadata" poster="{{ site.baseurl }}/images/i3d_s_retractor.jpg" aria-label="S-retractor turntable render">
        <source src="{{ site.baseurl }}/assets/videos/i3d_s_retractor.mp4" type="video/mp4">
      </video>
      <span>Generated 3D asset</span>
    </div>
    <figcaption>S-retractor</figcaption>
  </figure>
  <figure class="asset-row">
    <div class="asset-ref">
      <img src="{{ site.baseurl }}/images/i3d_ref_army_navy.jpg" alt="Photo of a real Army-Navy retractor" loading="lazy">
      <span>Real instrument</span>
    </div>
    <div class="asset-render">
      <video autoplay muted loop playsinline preload="metadata" poster="{{ site.baseurl }}/images/i3d_army_navy.jpg" aria-label="Army-Navy retractor turntable render">
        <source src="{{ site.baseurl }}/assets/videos/i3d_army_navy.mp4" type="video/mp4">
      </video>
      <span>Generated 3D asset</span>
    </div>
    <figcaption>Army-Navy retractor</figcaption>
  </figure>
</div>
