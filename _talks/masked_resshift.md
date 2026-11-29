---
title: "Masked-ResShift: Pixel-Level Residual Shift for Image Inpainting"
collection: talks
permalink: /talks/masked
level: Graduate
year: "2025"
category: core-cv
order: 4
header:
  teaser: /images/masked_resshift_teaser.png
teaser: /images/masked_resshift_teaser.png
tags: ["Diffusion Models", "Image Inpainting", "Generative Vision"]
affiliation: "Graduate Research (Deep Learning) | University at Buffalo"
codeurl: "https://github.com/rishi1134/masked-resshift"
paperurl: "/files/dl_report.pdf"
excerpt: "Adapts ResShift, a 4-step diffusion model for super-resolution, to face inpainting by restricting the forward process to the missing region. Both variants we derived keep the known pixels exactly, but both leave seams at the mask boundary. The report works out why."
---

Joint project with Yash Rathi (equal contribution).

- **Code:** [github.com/rishi1134/masked-resshift](https://github.com/rishi1134/masked-resshift)
- **Checkpoints:** [Box folder](https://buffalo.box.com/s/5mubxvt18kjl9q0mhjddazv0uishtsgu)
- **Report:** [PDF]({{ site.baseurl }}/files/dl_report.pdf)

## Question

ResShift reaches good super-resolution quality in only 4 sampling steps. It does this by shifting the residual between the low- and high-resolution images instead of diffusing all the way to pure noise:

$$
q(x_t \mid x_0, y_0) = \mathcal{N}\!\left(x_t;\; x_0 + \eta_t e_0,\; \kappa^2 \eta_t \mathbf{I}\right), \qquad e_0 = y_0 - x_0 .
$$

In inpainting, part of the image is already known and should not change. We asked whether limiting the residual shift and the noise to the missing region would keep ResShift's speed while making better use of the known pixels.

## Two variants

### 1. Masked-Variance Diffusion (MVD)
In conventional diffusion inpainting, Gaussian noise is injected uniformly across all pixels during the forward process. In MVD, we constrain the stochastic perturbation strictly to the unobserved/corrupted regions $$\Omega_m$$, while leaving the observed context $$\Omega_{\text{obs}}$$ unperturbed:
- Prevents drift and distribution shifts in known image content.
- Anchors the reverse denoising trajectory directly to true boundary textures.
- Stabilizes early-step sampling, allowing larger step sizes with reduced iterations.

### 2. Exact Masked-Markov Diffusion (EMMD)
To address non-Markovian boundary artifacts in spatial masking, EMMD explicitly defines a true pixel-wise Markov forward process. By deriving the exact analytical posterior:

$$q(x_{t-1} \mid x_t, x_0, m)$$

conditioned on the binary spatial mask $$m$$, the reverse transitions adhere strictly to the true data distribution without heuristic boundary blending.

## What we found

Setup: CelebA faces at 256 × 256 (64 × 64 latents), 4 diffusion steps, and ResShift's training recipe otherwise unchanged.

- **MVD** reached lower training MSE and LPIPS than ResShift. Validation PSNR and LPIPS were mixed, and the outputs show visible seams at the mask boundary. The posterior assumption fails exactly where noisy and noise-free pixels meet.
- **EMMD** did worse than MVD, and on some validation metrics worse than the baseline. We trace this to two causes. First, the variance jumps from zero outside the mask to the full schedule inside it, so any small prediction error at the edge shows up as an artifact. Second, the U-Net has to learn an identity map on known pixels and a multi-step denoiser on unknown pixels simultaneously.
- **Smoothing the mask** with a Gaussian filter, so the variance changes gradually, reduced the seams in early experiments. A natural next step is to denoise only the unknown tokens, as in region-adaptive sampling for diffusion transformers.

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/masked_resshift_teaser.png" alt="Inpainting results: ResShift (top row) and MVD (bottom row)">
  <figcaption><strong>Figure 1.</strong> Inpainting on CelebA. Top row: ResShift. Bottom row: MVD. MVD keeps every known pixel unchanged, but seams remain where the filled region meets the original image.</figcaption>
</figure>
