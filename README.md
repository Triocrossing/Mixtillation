<div align="center">

# Mixtillation

### Few-Step Pixel Generation from Many Teachers in Any Space

Aditya Anantaraman<sup>1,2,\*,†</sup> · Nizar Benbouchta<sup>1,\*</sup> · Yuanzhi Zhu<sup>1,\*</sup> · Xi Wang<sup>1</sup>

<sup>1</sup>LIX, École Polytechnique, CNRS, IPP &nbsp;&nbsp; <sup>2</sup>UC Berkeley<br>
<sup>\*</sup>Equal contribution &nbsp;&nbsp; <sup>†</sup>Work done while visiting LIX, École Polytechnique

[![arXiv](https://img.shields.io/badge/arXiv-2612.03511-b31b1b.svg)](https://arxiv.org/abs/2612.03511)
[![Project page](https://img.shields.io/badge/Project-page-2b59ff.svg)](https://www.lix.polytechnique.fr/vista/projects/2026_mixtillation/)
[![X thread](https://img.shields.io/badge/X-thread-000000.svg?logo=x)](https://x.com/xiwang92/status/2128589104426410168)
![Code](https://img.shields.io/badge/code-coming%20soon-lightgrey.svg)

<img src="assets/teaser.jpg" width="100%" alt="Images from the 4-step Mixtillation student">

</div>

> [!NOTE]
> **Code coming soon.** We are preparing the code for release in this repository. Watch or star it to be notified.

## TL;DR

Few-step image generators are usually distilled from a single teacher. Mixtillation distills several teachers into one 4-step pixel student, even when they differ in architecture, resolution and generation space, latent or pixel. One teacher, the **prior**, sets the distribution the student learns. Every other teacher is a **judge** that only adds its reward for following the prompt.

With Iris-3B (pixel) as the prior, and SD3.5-M (latent) and MiniT2I-B (pixel, 512²) as judges, the 4-step student surpasses its 100-step prior in preference score, image quality and prompt following, while running 45× faster.

## One prior, many judges

<p align="center"><img src="assets/idea.jpg" width="80%" alt="One prior and two judges distilled into one student"></p>

The DMD loss has two terms. Distribution matching (DM) pulls the student towards the teacher's distribution and needs a fake network that tracks the student. CFG augmentation (CA) acts as the teacher's reward for following the prompt and needs only the frozen teacher.

Across teachers, these terms behave differently. DM terms conflict: their distributions multiply, so far-apart teachers push the student towards samples that neither of them would draw. CA terms do not conflict: their rewards simply add. Mixtillation therefore keeps full DMD (DM + CA) for one teacher, the prior, and only the CA term for every other teacher, the judges. The student learns the prior's distribution, tilted towards what every judge prefers.

## Any space

<p align="center"><img src="assets/method.png" width="100%" alt="One training step of Mixtillation"></p>

The student draws in pixels. Each teacher sees the image through one fixed, differentiable step: a resize, plus a frozen VAE encoder for a latent teacher. Each teacher's update flows back to the pixels through that step, so no learned mapping between spaces is needed. A judge costs two forward passes of a frozen model and needs no fake network, so adding one is cheap. The size of each judge's push relative to the prior's, the push ratio, sets how much it counts.

## Results

| Model | Space | Steps | s / img ↓ | HPSv3 ↑ | ImageReward ↑ | MUSIQ ↑ | GenEval ↑ |
| :-- | :-- | --: | --: | --: | --: | --: | --: |
| *Teachers* | | | | | | | |
| Iris-3B (prior) | pixel | 100 | 24.8 | 10.54 | 1.097 | 71.2 | .807 |
| SD3.5-M (judge) | latent | 28 | 3.10 | 8.85 | 0.841 | 71.5 | .662 |
| MiniT2I-B (judge) | pixel, 512² | 100 | 2.79 | 10.52 | 1.040 | 73.8 | .873 |
| *Few-step models* | | | | | | | |
| SANA-Sprint 1.6B | latent | 4 | 0.16 | 10.35 | 1.013 | 72.5 | .736 |
| FLUX.2-klein-4B | latent | 4 | 0.54 | 10.65 | 1.046 | 71.4 | .823 |
| Z-Image-Turbo | latent | 4 | 0.78 | **11.78** | 0.973 | 72.5 | .764 |
| Iris-3B-Turbo | pixel | 4 | 0.55 | 10.89 | 1.189 | 72.4 | .823 |
| DMD, Iris-3B only | pixel | 4 | 0.55 | 10.50 | 1.128 | 73.7 | .797 |
| **Mixtillation** | pixel | 4 | 0.55 | 11.61 | 1.291 | **75.6** | **.855** |
| **Mixtillation** | pixel | 2 | 0.29 | 11.67 | **1.318** | 75.1 | .854 |

<sub>1024² images. HPSv3, ImageReward and MUSIQ on DrawBench; prompt following on GenEval. Seconds per image on one H100. Bold: best few-step model. Full table in the paper (Table 2).</sub>

At four steps, the student surpasses its 100-step prior on all four scores at 45× lower latency. It also leads every few-step model in ImageReward, MUSIQ and GenEval; only Z-Image-Turbo, a 6B latent model, has a higher HPSv3. Two steps barely change the scores.

<p align="center"><img src="assets/compare.jpg" width="100%" alt="Comparison with the teacher and 4-step baselines"></p>

Same prompt and seed in each row. Iris-3B-Turbo over-sharpens texture and plain DMD from the prior alone washes out color. With the judges, the student keeps the prior's layout with cleaner texture and richer color.

## Why judges only add CA

<p align="center"><img src="assets/roles.jpg" width="100%" alt="Same three teachers as three priors, or as one prior and two judges"></p>

The same three teachers, with different roles. When all three are priors, their distributions conflict and the student settles for a grey, speckled compromise. With one prior and two judges, the rewards add and the image stays clean. Over all 26 ways to assign three teachers to roles, we find that one prior suffices.

## The push ratio picks the look

<p align="center"><img src="assets/push.jpg" width="100%" alt="Moving the judges' push from SD3.5-M to MiniT2I-B"></p>

Moving the judges' push from SD3.5-M to MiniT2I-B shifts the student towards MiniT2I-B's warmer, more saturated look. Every ratio stays above the 100-step Iris-3B teacher in HPSv3, ImageReward and MUSIQ. The paper's model uses 1 : 1.5 : 1.5 (prior : SD3.5-M : MiniT2I-B).

## Gallery

<p align="center"><img src="assets/gallery.jpg" width="100%" alt="More images from the 4-step student"></p>

All images come from the 4-step student at 1024², one seed per prompt. More, with prompts, on the [project page](https://www.lix.polytechnique.fr/vista/projects/2026_mixtillation/).

## Release plan

- [x] Paper on arXiv
- [x] Project page
- [ ] Inference code and the 4-step student
- [ ] Training code

## Citation

```bibtex
@article{anantaraman2026mixtillation,
  title   = {Mixtillation: Few-Step Pixel Generation from Many Teachers in Any Space},
  author  = {Anantaraman, Aditya and Benbouchta, Nizar and Zhu, Yuanzhi and Wang, Xi},
  journal = {arXiv preprint arXiv:2612.03511},
  year    = {2026}
}
```

## Contact

For questions, please open an issue.
