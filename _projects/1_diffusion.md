---
layout: page
title: Task-Aware Adaptive Noise for Diffusion-Based Image Purification
description: Choosing the diffusion purification strength for each image by its expected benefit to the classifier, including the option to skip. University of Michigan, EECS 542.
importance: 1
category: research
---

## Problem

Image classifiers often fail when inputs are corrupted by noise, blur, weather, or compression. Diffusion purification can help without retraining the classifier: it adds noise to the input, then removes it with a pretrained diffusion model before classification. The key choice is how much noise to add. Too little leaves the corruption in place, and too much erases details of the object.

Most methods use one noise level for every image, and recent adaptive methods set it from how corrupted an image looks. This project argued that corruption severity is the wrong target. What matters is whether purification will help the classifier on that particular image, and for many corrupted images the best choice is not to purify at all. An oracle that picks the best strength per image reaches 96.3% accuracy on corrupted CIFAR-10-C images, against 82.3% for the best single strength, and most of that gap comes from images that should not be purified.

## Approach

A small selector network was trained to predict, for each image, the purification strength that maximizes the classifier's probability of the correct class, with k = 0 (skip purification) as one of the options. The targets came from purifying training images at seven strengths (k = 0, 10, 25, 50, 75, 100, 150 diffusion steps) and recording the classifier's confidence in the true class after each. Both the diffusion model and the classifier stayed frozen.

The final selector is a transformer that treats each strength as one token. Cheap one-step diffusion previews, which cost 6 network calls in total, give each token the classifier's embedding of that preview. Attention lets the strengths be compared with each other, and the image is then purified once at the highest-scoring strength.

{% include figure.liquid loading="eager" path="assets/img/diffusion_selector.png" class="img-fluid rounded z-depth-1" zoomable=true caption="The transformer selector. One-step previews at six strengths, plus the input itself (k = 0), are encoded by the frozen classifier. A small transformer lets the strengths attend to each other and predicts the probability the classifier will assign to the correct class after full purification at each strength. The image is purified at the best-scoring strength, or classified directly if k = 0 wins." %}

## Results

All results are on CIFAR-10-C, using DiffPure's diffusion model and a standard WRN-28-10 classifier. Accuracy is top-1 on the 75,000 test images with core corruptions, and harm is the share of corrupted images the classifier got right without purification but wrong after it. NFE is the mean number of diffusion network calls per image.

| Method                                  | Corrupted acc. (%) | Clean acc. (%) | Harm (%) | NFE      |
| --------------------------------------- | -----------------: | -------------: | -------: | -------- |
| No purification                         |              73.22 |          94.77 |     0.00 | 0        |
| Best fixed strength (k = 75)            |              82.33 |          90.88 |     7.59 | 75       |
| DiffPure default (k = 100)              |              81.24 |          88.64 |     9.44 | 100      |
| SSNI (tuned)                            |              82.23 |          90.72 |     7.69 | 77.3     |
| Confidence rule                         |              83.77 |          93.20 |     4.94 | 39.1     |
| Cascade                                 |              84.57 |          93.48 |     4.28 | 37.8     |
| MLP selector                            |              86.84 |          94.41 |     2.79 | 34.7     |
| **Transformer selector**                |          **88.69** |      **94.79** | **1.74** | **28.4** |
| _Oracle (uses true labels; reference)_ |              96.28 |          98.60 |     0.00 | 15.1     |

- The transformer selector was **6.4 points above the best fixed strength** and 7.5 points above DiffPure's default on corrupted images, while using 28 diffusion steps per image instead of 75 or 100.
- It cut the harm rate on corrupted images from 7.6% to 1.7% and kept clean-image accuracy at the no-purification level.
- On four corruption types never used in training or tuning, it reached 89.8%, against 86.5% for the best fixed strength.
- DDA, evaluated on a 17,000-image subset, reached 84.3% on corrupted images against 86.6% for the MLP selector, and ran about 14× slower per image.
- In a controlled comparison with the same network and features, training the selector to predict benefit beat predicting severity by 1.6 points (83.9% vs. 82.3%) at a third of the compute.
