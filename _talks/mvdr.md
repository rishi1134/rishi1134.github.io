---
title: "Medical Video Diffusion Reasoning: Interpretable Reasoning Trajectories for Surgical and Endoscopic Video"
collection: talks
permalink: /talks/mvdr
level: Graduate
year: "2026"
category: core-cv
order: 3
header:
  teaser: /images/mvdr_teaser.jpg
teaser: /images/mvdr_teaser.jpg
tags: ["Diffusion Models", "Video Understanding", "Interpretability", "Medical Video"]
affiliation: "Graduate Research | University at Buffalo"
excerpt: "Treats video classification as a denoising process over time. The first frame gives a noisy estimate in a latent reasoning space, and each later frame moves it toward the embedding of the correct label. The path it takes shows how the decision formed, without any step-level labels for training. Matches or exceeds fine-tuned video models on OphNet and HyperKvasir."
---

## Motivation

Models for surgical and endoscopic video can name a procedure or a finding, but they do not show which parts of the video led to the answer. Clinicians need that before they can trust the output. Chain-of-thought methods make reasoning explicit as a list of discrete steps, but they need step-level annotations, and medical video has almost none.

## Idea

I model reasoning as a continuous path rather than a list of steps. The first frame gives an uncertain, "noisy" estimate in a latent reasoning space. Each new frame denoises that estimate, and by the last frame it should sit at the embedding of the video's label. A diffusion model learns this path. Only the endpoint is supervised, so no step-level labels are needed. The intermediate states then give a step-by-step trace of how the prediction formed.

<figure class="project-figure project-figure--narrow">
  <img src="{{ site.baseurl }}/images/mvdr_teaser.jpg" alt="MVDR overview on an ophthalmic surgery video">
  <figcaption><strong>Figure 1.</strong> On an ophthalmic surgery video, the reasoning state moves from a noisy start (red, t = 0) to the label embedding (star) as frames arrive. Grad-CAM maps on intermediate states (right) concentrate on the instruments in use.</figcaption>
</figure>

## Method in brief

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/mvdr_arch.png" alt="MVDR architecture">
  <figcaption><strong>Figure 2.</strong> Frame features from a frozen video backbone are mapped into the reasoning space by a reasoning-space layer. A conditional denoiser runs one reverse step per sampled frame, conditioned on the features seen so far. The final state is aligned with a text embedding of the label and passed to a classifier.</figcaption>
</figure>

- **Reasoning space.** Features from a frozen backbone (VideoMAE or VideoMamba) are projected into a shared latent space. The target point for each video is a text embedding of its label, for example "Inflammation".
- **Conditional denoiser.** A 1D U-Net diffusion model. Its reverse process runs along the video's time axis, and each step is conditioned on the running mean of the frame features observed so far.
- **Training signal.** A standard denoising loss at every step, plus an alignment loss between the final state and the label embedding. Intermediate states get no direct supervision.

## Results

I evaluate MVDR on two datasets: **OphNet** (ophthalmic surgery, 80 procedure classes) and **HyperKvasir** (GI endoscopy, 29 finding classes). MVDR is compared with fine-tuned video classifiers and with open VLMs, both zero-shot and fine-tuned.

<table class="results-table">
  <thead><tr><th>Method</th><th>OphNet Top-1</th><th>HyperKvasir Top-1</th></tr></thead>
  <tbody>
    <tr><td>Best zero-shot VLM</td><td>37.0</td><td>12.9</td></tr>
    <tr><td>Qwen3-VL-2B (fine-tuned)</td><td>61.7</td><td>38.7</td></tr>
    <tr><td>VideoMamba-M (fine-tuned)</td><td>53.3</td><td>32.3</td></tr>
    <tr><td>ViFi-CLIP (fine-tuned)</td><td>83.1</td><td>63.3</td></tr>
    <tr><td>MViTv2-S (fine-tuned)</td><td>85.7</td><td>74.2</td></tr>
    <tr class="is-ours"><td>MVDR (ours)</td><td>85.7</td><td>77.4</td></tr>
  </tbody>
</table>
<p class="table-caption"><strong>Table 1.</strong> Top-1 accuracy (%). MVDR ties the strongest baseline on OphNet and is 3.2 points higher on HyperKvasir, while also producing a reasoning trajectory for every prediction.</p>

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/mvdr_traj.png" alt="Reasoning trajectories on OphNet and HyperKvasir projected with UMAP">
  <figcaption><strong>Figure 3.</strong> Reasoning trajectories projected to 2D with UMAP, for two videos from each dataset. Each path starts far from the label embedding (star) and converges on it. The UMAP axes have no meaning of their own.</figcaption>
</figure>

**Are the trajectories more than interpolation?** I ran two checks:

1. *Perturbation.* Replacing 10 or 20 frame features with blanks pushes the trajectory away from the clean one, and it returns once real frames resume. A straight line between start and end would not react to the frames in between.
2. *Linear probe.* A linear probe on the intermediate states predicts the OphNet surgical phase with 38.3% accuracy, against 30.7% for states interpolated linearly between start and end. The model was never trained on phase labels.
