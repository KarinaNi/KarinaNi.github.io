+++
title = "ControlNet Image Generation and Evaluation"
date = "2026-11-01"
weight = 3
tags = ["ML", "Stable Diffusion", "Evaluation"]
summary = "Edge-conditioned image generation with Stable Diffusion 1.5 + ControlNet (Canny), evaluated on COCO with FID, CLIP score and edge F1. In progress."
+++

**Status:** in progress

Generates images from Canny edge maps with Stable Diffusion 1.5 and ControlNet, then measures quality three ways on COCO:
- **FID** for overall image realism
- **CLIP score** for how well the image matches its caption
- **Edge F1** for how faithfully the output follows the input edges

**Stack:** Python, Stable Diffusion 1.5, ControlNet, COCO
