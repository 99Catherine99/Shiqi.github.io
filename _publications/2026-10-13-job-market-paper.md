---
title: "Discrete-Time Survival Modelling with Dynamic Industrial Graphs for Mortgage Credit Risk"
collection: publications
category: job_market_paper
permalink: /publication/job-market-paper/
excerpt: "A Bayesian discrete-time survival model with dynamic industrial graphs for mortgage default risk."
date: 2026-10-13
authors: "Shiqi Fang"
status: "Under review at the European Journal of Operational Research (EJOR, ABS 4)"
paperurl: "https://arxiv.org/pdf/2610.18795"
citation: 'Fang, Shiqi (2026). "Discrete-Time Survival Modelling with Dynamic Industrial Graphs for Mortgage Credit Risk." arXiv:2610.18795.'
---

**Author:** Shiqi Fang

**Status:** *Under review at the European Journal of Operational Research (EJOR, ABS 4)*

[View Paper on arXiv](https://arxiv.org/abs/2610.18795) | [Download PDF](https://arxiv.org/pdf/2610.18795)

## Abstract

Mortgage credit risk may exhibit dependence across economically connected areas, even when they are geographically distant. Existing models typically represent cross-area dependence through fixed geographical neighbourhoods, potentially overlooking economic connections that evolve over time.

This paper develops a Bayesian discrete-time survival model with dynamic industrial graphs to capture evolving cross-area dependence in mortgage default risk. Industrial similarity is used to define economic proximity, and the graphs are reconstructed annually as regional industrial compositions change.

The proposed model combines a proper conditional autoregressive process with first-order autoregressive dynamics and is estimated using Integrated Nested Laplace Approximation (INLA). Using U.S. mortgage loan-level data, the dynamic model achieves better model fit and out-of-sample default discrimination than static industrial graph specifications.

## Model Framework

The following figures illustrate how static and dynamic industrial graphs represent cross-area dependence in mortgage default risk, followed by the overall modelling framework.

<div style="display: flex; gap: 16px; justify-content: center; align-items: flex-start; flex-wrap: wrap; margin-top: 20px;">

  <div style="flex: 1 1 220px; max-width: 340px; text-align: center;">
    <img
      src="{{ '/images/publications/fig1.png' | relative_url }}"
      alt="Static industrial graph"
      style="width: 100%; height: auto; border: 1px solid #ddd; border-radius: 4px;">
    <p style="font-size: 0.8em; color: #666; margin-top: 8px; line-height: 1.4;">
      <strong>Fig. 1.</strong> Static industrial graph across annual layers and its weighted adjacency matrix.
    </p>
  </div>

  <div style="flex: 1 1 220px; max-width: 340px; text-align: center;">
    <img
      src="{{ '/images/publications/fig2.png' | relative_url }}"
      alt="Dynamic industrial graph"
      style="width: 100%; height: auto; border: 1px solid #ddd; border-radius: 4px;">
    <p style="font-size: 0.8em; color: #666; margin-top: 8px; line-height: 1.4;">
      <strong>Fig. 2.</strong> Dynamic industrial graph across annual layers and its weighted adjacency matrix.
    </p>
  </div>

</div>

<div style="margin-top: 25px; text-align: center;">
  <img
    src="{{ '/images/publications/fig3.png' | relative_url }}"
    alt="Framework of the proposed model"
    style="display: block; width: 100%; max-width: 500px; height: auto; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px;">
  <p style="font-size: 0.8em; color: #666; margin-top: 8px; line-height: 1.4;">
    <strong>Fig. 3.</strong> Framework of the proposed dynamic industrial graph survival model.
  </p>
</div>
