---
title: "Chain-of-Look Spatial Reasoning for Dense Surgical Instrument Counting"
collection: talks
permalink: /talks/colsr
level: Graduate
venue_badge: "WACV 2026"
year: "2026"
category: core-cv
order: 1
header:
  teaser: /images/colsr_card.jpg
teaser: /images/colsr_card.jpg
tags: ["Visual Reasoning", "Dense Counting", "Surgical Vision", "Open-World Detection"]
affiliation: "First-author paper, WACV 2026 | University at Buffalo"
paperurl: "https://openaccess.thecvf.com/content/WACV2026/html/Bhyri_Chain-of-Look_Spatial_Reasoning_for_Dense_Surgical_Instrument_Counting_WACV_2026_paper.html"
paperlabel: "Paper"
codeurl: "https://github.com/rishi1134/CoLSR"
videourl: "https://www.youtube.com/watch?v=L23A99SjE4w"
posterurl: "/images/wacv_poster.pdf"
excerpt: "Counts tightly packed surgical instruments by predicting an ordered chain of handle locations instead of an unordered set of detections, with a loss that constrains spacing along the chain. On SurgCount-HD, a new 1,464-image dataset, MAE is 0.88, against 2.82 for the strongest baseline."
---

**Rishikesh Bhyri**, Brian R. Quaranto, Junsong Yuan, Peter C. W. Kim\*, Nan Xi\* &nbsp;(\*equal advising)<br>
*IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), 2026*

<div class="project-links">
  <a class="project-btn project-btn--primary" href="https://openaccess.thecvf.com/content/WACV2026/html/Bhyri_Chain-of-Look_Spatial_Reasoning_for_Dense_Surgical_Instrument_Counting_WACV_2026_paper.html" target="_blank" rel="noopener noreferrer"><i class="fas fa-file-pdf fa-fw"></i> Paper</a>
  <a class="project-btn" href="https://github.com/rishi1134/CoLSR" target="_blank" rel="noopener noreferrer"><i class="fab fa-github fa-fw"></i> Code &amp; dataset</a>
  <a class="project-btn" href="https://www.youtube.com/watch?v=L23A99SjE4w" target="_blank" rel="noopener noreferrer"><i class="fas fa-video fa-fw"></i> Video</a>
  <a class="project-btn" href="{{ site.baseurl }}/images/wacv_poster.pdf" target="_blank" rel="noopener noreferrer"><i class="fas fa-image fa-fw"></i> Poster</a>
</div>

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_teaser.jpg" alt="Input tray image, predicted visual chain, and counting result">
  <figcaption><strong>Figure 1.</strong> Left to right: input tray, the visual chain predicted by CoLSR, and the final count. Each dot marks one detected instrument handle. Top row: 57 predicted, 57 in the ground truth. Bottom row: 16 and 16.</figcaption>
</figure>

## Problem

Surgical teams count every instrument before and after an operation so that nothing is left inside the patient. The count is still done by hand. In our timing study a person needed 25.1 ± 11.6 s to count one tray image, and operating-room time costs roughly $100 per minute.

Trays are hard for vision models as well. Instruments are stacked and overlapping, and their metallic finish makes neighbouring handles look almost the same. Detection-based counters predict an unordered set of boxes and tend to merge or skip items inside a tight cluster. Density-based counters return a total without saying where each item is, so a nurse cannot check the result. General-purpose VLMs do worse still: on one tray with 57 instruments, GPT-5 answered 84.

## Approach

People count clutter in order. They move along a row and tag each item once. CoLSR builds that ordering into the model: instead of an unordered set, it predicts a **visual chain**, a sequence of handle locations that follows a path across the tray.

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_arch.png" alt="CoLSR architecture: visual chain generator and neighboring loss">
  <figcaption><strong>Figure 2.</strong> (a) Visual chain generator, built on CountGD. Learnable class-specific text tokens (green) are added to the text and exemplar prompts. (b) Neighboring loss. After Hungarian matching, the spacing between consecutive predicted handles is compared with the spacing between the matched ground-truth handles.</figcaption>
</figure>

**Visual chain generator.** The backbone is CountGD, an open-world counter that takes text and visual-exemplar prompts and uses a Swin-B image encoder. A generic prompt such as "scissor handle" is too weak to separate adjacent handles, so we add class-specific learnable text tokens. Each token is initialised from the projected text embedding plus Gaussian noise and then trained. Their attention maps are contrastive: the tokens attend mostly to the clutter around the handles and very little to the handles themselves. Filtering out that clutter is what lets the rest of the model lock onto the handles.

**Neighboring loss.** Predicted handles are matched to ground truth with the Hungarian algorithm. Let $$d_P^{i}$$ be the distance between the $$i$$-th and $$(i{+}1)$$-th predicted handles along the chain, and $$d_G^{i}$$ the same distance for their matched ground-truth handles. The loss penalises any mismatch in spacing:

$$
\mathcal{L}_{\text{neigh}} = \sum_{i=1}^{N_G} \big\lVert d_P^{i} - d_G^{i} \big\rVert_2
$$

This discourages a chain that skips a handle (one gap too large) or counts one twice (one gap too small). The full objective adds it to the localisation and focal classification losses:

$$
\mathcal{L} = \lambda_{\text{loc}}\,\mathcal{L}_{\text{loc}} + \lambda_{\text{neigh}}\,\mathcal{L}_{\text{neigh}} + \lambda_{\text{cls}}\,\mathcal{L}_{\text{cls}}
$$

## What the attention maps show

The attention maps show where the chain comes from. The neighboring loss changes how the decoder's queries attend to each other: without it, each predicted handle attends to scattered handles across the tray. With it, attention in the first decoder layer forms a narrow band along the diagonal, so each handle looks mainly at its immediate neighbours. This is the "snake-like" chain the model counts along. In the last layer, the model draws on clearly visible handles (anchors) to resolve the dense cluster it is unsure about, which keeps it from skipping or double-counting overlapping instruments.

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_attn_neigh.jpg" alt="Decoder self-attention between ten predicted handles with and without the neighboring loss">
  <figcaption><strong>Figure 3.</strong> Decoder self-attention among the 10 handles of the tray on the left, without (−L<sub>neigh</sub>) and with (+L<sub>neigh</sub>) the neighboring loss. Top, layer 0: the loss turns scattered, high-entropy attention into a band along the diagonal, so each handle attends to its neighbours. Bottom, layer 5: confident anchor handles are used to resolve the uncertain, tightly packed region.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_attn_csl.jpg" alt="Feature-enhancer attention maps with and without class-specific learnable tokens">
  <figcaption><strong>Figure 4.</strong> Attention in the feature enhancer. With the class-specific tokens, image–text attention concentrates on the row of handles. The image–CSL attention (right) is high on the background and low on the handles: the tokens learn a contrastive signal that filters out clutter.</figcaption>
</figure>

## SurgCount-HD dataset

We collected and annotated **SurgCount-HD**: 1,464 images of densely packed instrument trays from real clinical settings, with a box on every instrument handle. The dataset is released with the code.

## Results

All counting baselines were fine-tuned on SurgCount-HD. Qwen2.5-VL was evaluated zero-shot.

<table class="results-table">
  <thead><tr><th>Method</th><th>MAE ↓</th><th>RMSE ↓</th></tr></thead>
  <tbody>
    <tr><td>CountGD</td><td>7.84</td><td>10.71</td></tr>
    <tr><td>DQ-DETR</td><td>4.24</td><td>6.81</td></tr>
    <tr><td>CrowdDiff</td><td>18.63</td><td>22.93</td></tr>
    <tr><td>REC</td><td>2.82</td><td>4.50</td></tr>
    <tr><td>Qwen2.5-VL-7B-Instruct</td><td>17.06</td><td>21.72</td></tr>
    <tr class="is-ours"><td>CoLSR (ours)</td><td>0.88</td><td>1.27</td></tr>
  </tbody>
</table>
<p class="table-caption"><strong>Table 1.</strong> Counting error on the SurgCount-HD test set.</p>

<table class="results-table">
  <thead><tr><th>Variant</th><th>MAE ↓</th><th>RMSE ↓</th></tr></thead>
  <tbody>
    <tr><td>without neighboring loss</td><td>1.81</td><td>2.73</td></tr>
    <tr><td>without class-specific tokens</td><td>2.05</td><td>3.30</td></tr>
    <tr><td>without visual exemplars</td><td>1.50</td><td>2.21</td></tr>
    <tr><td>without post-processing</td><td>0.996</td><td>1.48</td></tr>
    <tr class="is-ours"><td>full model</td><td>0.88</td><td>1.27</td></tr>
  </tbody>
</table>
<p class="table-caption"><strong>Table 2.</strong> Ablations. Removing the neighboring loss roughly doubles the error, and removing the class-specific tokens has the largest effect.</p>

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_sota.jpg" alt="Comparison of CoLSR with CountGD, REC, DQ-DETR and CrowdDiff on one tray">
  <figcaption><strong>Figure 5.</strong> One tray with 69 instruments. Green dots are ground truth and red dots are predictions. All four baselines undercount (CountGD 61, REC 63, DQ-DETR 66, CrowdDiff 25) because they lose handles where instruments overlap (insets). CoLSR predicts 69.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/colsr_inthewild.jpg" alt="CoLSR predictions on operating-room images outside the training distribution">
  <figcaption><strong>Figure 6.</strong> Operating-room photos taken outside the dataset's capture setup, with different trays, backgrounds and lighting. Counts stay within two of the ground truth.</figcaption>
</figure>

The model also runs in a mobile app at 0.28 ± 0.02 s per image (0.32 s worst case), roughly 100× faster than a manual count.

## Poster

<figure class="project-figure">
  <a href="{{ site.baseurl }}/images/wacv_poster.pdf" target="_blank" rel="noopener noreferrer"><img src="{{ site.baseurl }}/images/colsr_poster.jpg" alt="WACV 2026 poster for Chain-of-Look Spatial Reasoning"></a>
  <figcaption><strong>Figure 7.</strong> WACV 2026 poster. Click for the full-resolution PDF.</figcaption>
</figure>

## Video

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/L23A99SjE4w" title="Chain-of-Look Spatial Reasoning, WACV 2026" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
</div>

## Citation

```bibtex
@InProceedings{Bhyri_2026_WACV,
    author    = {Bhyri, Rishikesh and Quaranto, Brian R. and Yuan, Junsong and Kim, Peter C. W. and Xi, Nan},
    title     = {Chain-of-Look Spatial Reasoning for Dense Surgical Instrument Counting},
    booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
    month     = {March},
    year      = {2026}
}
```
