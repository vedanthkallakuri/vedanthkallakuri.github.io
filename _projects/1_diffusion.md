---
layout: page
title: Classification-Guided Adaptive Diffusion Purification
description: Predicting per-image diffusion noise levels for robust classification (Sep 2026)
importance: 1
category: research
---

Diffusion purification defends classifiers against corrupted or adversarial inputs by adding noise and then denoising. The amount of noise matters a lot: too little leaves the corruption in, and too much destroys the image. Most methods use one fixed strength for every image.

## Approach

I trained a lightweight model to predict the best diffusion noise level for each corrupted image. It's supervised by exhaustive search: for each training image, I try a range of noise levels and keep the one that works best. This makes purification adaptive without the cost of searching at test time.

## Evaluation

I'm evaluating accuracy, image fidelity, and compute cost on CIFAR-10-C against fixed-strength purification and published adaptive methods such as SSNI and DDA.
