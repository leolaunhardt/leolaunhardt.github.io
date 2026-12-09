---
layout: post
title: "A Bigger and Cheaper Lunch: what my MSc thesis is about"
description: "How to use machine-learning predictions for statistical inference when labels are scarce, and why the free lunch of PPI++ is not free in small samples."
permalink: /blog/msc-thesis/
categories: research
# linkedin: https://www.linkedin.com/...   # Link zum Original-Post (optional)
# thumbnail: /assets/img/blog/msc-thesis.jpg   # Kachelbild (optional)
---

Labelling data can cost a fortune. Sometimes it takes a human annotator, sometimes a lab experiment, sometimes years of waiting for an outcome. Predictions, on the other hand, are getting cheaper every day. My MSc thesis at Oxford, supervised by Prof. François Caron, asks a simple question: **how do we use those cheap predictions for valid statistical inference when we only have a handful of real labels?**

📄 [Read the full thesis (PDF)](/assets/pdf/msc_thesis.pdf){:target="_blank"} · 💻 [Code on GitHub](https://github.com/leolaunhardt/ppi-finite-sample){:target="_blank"}

## The setup: Prediction-Powered Inference 🌳

Imagine you want to know the average biomass of a tropical tree. To get one true label, you have to cut a tree down and weigh it. But there is a published formula that predicts a tree's weight from its diameter, which you can measure for thousands of trees.

**Prediction-Powered Inference (PPI)** combines the two: average the predictions over all trees, then correct that average by the prediction error you observe on the few trees you actually weighed. The result stays statistically valid, no matter how good or bad the model is.

There is a catch. Plain PPI implicitly assumes the predictor is *calibrated*. If it isn't, PPI can be worse than just averaging your few labels. **PPI++** fixes this with a tuning parameter that decides how much weight the predictions get. Asymptotically, that makes it never worse than the classical mean. People call this the "free lunch".

## The lunch is not free 🍽️

The tuning parameter has to be estimated from the same few labels. In small samples, that estimate is noisy, and the noise costs you. Under normality, PPI++ only beats the classical mean if the squared correlation between predictions and labels exceeds 1/(n−2). With 20 labels, you need a correlation of roughly 0.24 before the predictions help at all.

That is the regime my thesis is about: **small n, where getting the tuning right actually matters.**

## Two fixes: a bigger and a cheaper lunch

**1. DoublePPI: a bigger lunch.** PPI++ uses the unlabelled data to correct the mean of the predictions, but not their variance, which enters the tuning parameter directly. DoublePPI applies the prediction-powered correction a second time, to the tuning parameter itself. Asymptotically nothing changes. In small samples, it removes a lot of noise, especially when predictions have heavy tails or outliers. In the tree example, a few giant trees carry most of the mass, which is exactly where DoublePPI shines.

**2. Guarded Tuning: a cheaper lunch.** When the tuning parameter can't be estimated reliably, Guarded Tuning shrinks it towards zero, so the estimator falls back to the classical mean instead of doing worse than it. The amount of shrinkage depends on the data through a single statistic. You give up a little of the gain in exchange for much less risk.

Combining the two gives the central theoretical result: **when predictions and labels are jointly normal, wherever PPI++ improves on the classical mean, it is itself beaten by Guarded DoublePPI.**

## Does it work on real data? 📊

I tested every estimator on thirteen real datasets with real prediction models, from strong to weak predictors and from well- to badly-calibrated ones.

- On strong predictors, **DoublePPI was never worse than PPI++**, removing between 18% and 99% of its error with 10 labels.
- On weak predictors, the conservatively **guarded estimator never lost against the classical mean**, even at correlations below 0.1.
- And plain PPI should not be underestimated: when the predictor really is well calibrated and n is tiny, it beats everything else, at the risk of failing badly when it isn't.

My practical takeaway: for mean estimation with predictions, **DoublePPI is a better default than PPI++**, and if you fear a weak predictor or a tiny sample, guard it.

## What's next

The thesis focuses on mean estimation, but PPI works for many other problems, from medians to regressions. Extending these ideas there, analysing confidence-interval coverage, and a properly Bayesian take on "how much should I trust my predictor?" are the natural next steps. If you're working on related questions, I'd love to hear from you.
