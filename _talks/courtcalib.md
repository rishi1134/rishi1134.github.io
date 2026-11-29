---
title: "Automatic Calibration of Tennis Court Images via Projective Invariants"
collection: talks
permalink: /kala/courtcalib
level: Industry
year: "2021"
category: core-cv
order: 5
header:
  teaser: /images/courtcalib_out.png
teaser: /images/courtcalib_out.png
tags: ["Projective Geometry", "Homography Estimation", "Camera Calibration", "Sports Analytics"]
affiliation: "Computer Vision Intern | PlaEye LLC"
excerpt: "Single-view court calibration for sports analytics. When court corners are occluded or outside the frame, cross-ratios along visible court lines recover the missing landmarks, so the image-to-court homography can still be solved."
---

Player tracking, ball trajectories and line calls all need a mapping from image pixels to positions on the court. For a single camera this mapping is a planar homography. I built the calibration step at PlaEye LLC during a computer vision internship. Implementation details are proprietary, so this page covers only the geometry and some example outputs.

## Problem

Image points $$(u, v)$$ and court-model points $$(X, Y)$$ are related by a homography $$H \in \mathbb{R}^{3 \times 3}$$ with 8 degrees of freedom:

$$
\begin{bmatrix} u \\ v \\ 1 \end{bmatrix} \sim H \begin{bmatrix} X \\ Y \\ 1 \end{bmatrix}
$$

Solving for $$H$$ requires at least four point correspondences, no three of them collinear. Court corners are the obvious choice. But with a zoomed-in or low-mounted camera, players, the net or the frame edge often hide them, and with too few visible landmarks $$H$$ cannot be determined.

## Recovering hidden landmarks with cross-ratios

The cross-ratio of four collinear points is preserved under perspective projection:

$$
\operatorname{Cr}(A, B; C, D) = \frac{(x_A - x_C)(x_B - x_D)}{(x_B - x_C)(x_A - x_D)}, \qquad \operatorname{Cr}(A, B; C, D) = \operatorname{Cr}(a, b; c, d)
$$

Here $$A, B, C, D$$ are points on a court line and $$a, b, c, d$$ are their images. Court dimensions are fixed by the ITF rules, so each cross-ratio on the court model is known. If three points on an image line are visible, for example two line intersections and the centre mark, the fourth can be placed in the image even when it is occluded or out of frame. These recovered points add the correspondences needed to solve for $$H$$.

## Pipeline

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/courtcalib_flow.png" alt="Calibration pipeline flowchart">
  <figcaption><strong>Figure 1.</strong> Pipeline. The court surface is segmented by colour, court lines and their intersections are extracted, and missing intersections are filled in with cross-ratios. The homography is then solved from four correspondences with the court model.</figcaption>
</figure>

## Results

### 1. Canonical Court Calibration
In standard full-court views, the algorithm automatically extracts court line primitives, matches intersection candidates, and estimates the metric court plane with sub-pixel reprojection accuracy:

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/courtcalib_out.png" alt="Court model projected onto a broadcast frame">
  <figcaption><strong>Figure 2.</strong> Broadcast view. The cyan lines are the court model projected into the frame with the estimated homography.</figcaption>
</figure>

### 2. Extreme Occlusion & Partial Field-of-View Recovery
When the camera view is severely cropped or occluded (a scenario where conventional feature-matching pipelines fail completely), the cross-ratio formulation accurately recovers the full court model:

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/courtcalib_out2.png" alt="Calibration output on four partial courtside views">
  <figcaption><strong>Figure 3.</strong> Courtside cameras with partial views, where some court corners are outside the frame. <strong>The yellow lines are the calibrated output</strong>: the court model projected into each image with the estimated homography. Where they line up with the painted court lines, the calibration is correct.</figcaption>
</figure>
