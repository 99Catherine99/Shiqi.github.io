---
title: "Bias Mitigation under Data Imbalance in Credit Scoring"
collection: publications
category: job_market_paper
permalink: /publication/bias-mitigation/
date: 2026-12-03
authors: "Shiqi Fang and Ke Bi"
status: "Under review at European Journal of Operational Research (EJOR, ABS 4)"

excerpt: "This paper examines how class and protected-group imbalance affect the performance of bias-mitigation methods in credit scoring. Using three credit datasets, it evaluates eight mitigation methods and finds that increasing imbalance often undermines fairness improvements, sampling stability, and method-ranking consistency."

# Figure displayed on the Publications page
figure: "/images/publications/bias-mitigation-experimental-framework.png"
figure_caption: "Fig. 1. Experimental framework. The experimental design controls class and membership imbalance across datasets, followed by model development and evaluation of bias-mitigation methods."

# Results figures displayed on the paper detail page
figure1: "/images/publications/bias-mitigation-fig1.png"
figure1_caption: "Fig. 2. Disparity under bias-mitigation methods and the unconstrained baseline. Compares group disparities across class and membership imbalance ratios for ULP, CLP, and PLP."

figure2: "/images/publications/bias-mitigation-fig2.png"
figure2_caption: "Fig. 3. Disparity under different mitigation methods. Examines how disparities vary by method, fairness criterion, and imbalance level."

figure3: "/images/publications/bias-mitigation-effectiveness.png"
figure3_caption: "Fig. 4. Effectiveness of bias-mitigation methods across imbalance levels. Reports mean and worst-level effectiveness to assess whether mitigation remains effective as imbalance increases."

figure4: "/images/publications/bias-mitigation-shortfall.png"
figure4_caption: "Fig. 5. Fairness shortfall across imbalance levels. Summarises mean and maximum shortfall to identify methods that struggle to maintain fairness under severe imbalance."

figure5: "/images/publications/bias-mitigation-ranking-stability.png"
figure5_caption: "Fig. 6. Method-ranking stability across imbalance levels. Reports normalised mean rank and ranking stability measures to evaluate the consistency of method performance."

figure6: "/images/publications/bias-mitigation-fairness-stability.png"
figure6_caption: "Fig. 7. Fairness stability and imbalance sensitivity. Compares stability and sensitivity metrics across methods and imbalance dimensions."

figure7: "/images/publications/bias-mitigation-fairness-profit.png"
figure7_caption: "Fig. 8. Fairness–profit trade-offs across imbalance ratios. Each panel represents a fairness criterion and imbalance dimension, and each point represents a method outcome in one sample."

# PDF visibility settings
pdf_public: false
pdf_path: "/files/bias-mitigation.pdf"
pdf_label: "Download PDF"
---

**Authors:** {{ page.authors }}

**Status:** *{{ page.status }}*

{% if page.pdf_public == true and page.pdf_path %}
<p style="margin: 12px 0 20px;">
  <a href="{{ page.pdf_path | relative_url }}"
     target="_blank"
     rel="noopener noreferrer">
    {{ page.pdf_label | default: "Download PDF" | escape }}
  </a>
</p>
{% endif %}

## Abstract

Credit scoring is classified as high-risk under the European Union Artificial Intelligence Act, requiring lenders to ensure that their models remain unbiased. To meet these requirements, lenders increasingly rely on bias-mitigation methods. Most such methods were developed on benchmark datasets in which outcomes and protected groups are well represented, whereas in the credit context defaults are rare, protected groups are severely underrepresented, and the degree of data imbalance can vary across credit-scoring datasets. This raises the question of whether methods that perform well at one imbalance level continue to perform well at another, even after retraining.

The impact of imbalance on fairness and bias mitigation remains largely unexamined in the literature. We therefore develop a framework in which we experimentally control class and membership imbalance to evaluate eight mitigation methods along with an unconstrained baseline targeting three fairness criteria. We introduce multidimensional evaluation metrics to quantify mitigation effectiveness, fairness shortfall, sampling stability, imbalance sensitivity, and method-ranking stability, alongside the fairness–profit trade-offs of each method under different imbalance levels.

Using three credit datasets, our results show that, as imbalance intensifies, most mitigation methods become less effective, more sensitive to imbalance, and less stable across samples, with strong heterogeneity across methods. Mitigation is thus not an intrinsic property of methods but a data-dependent one; methods therefore need to be evaluated against the data environment of credit scoring.

## Experimental Framework

The experimental framework illustrates how class and protected-group membership imbalance are systematically varied across credit datasets, followed by model development and the evaluation of bias-mitigation methods.

{% if page.figure %}
<div style="text-align: center; margin: 24px 0 35px;">

  <img
    src="{{ page.figure | relative_url }}"
    alt="Experimental framework for bias mitigation under data imbalance"
    style="
      display: block;
      width: 100%;
      max-width: 480px;
      height: auto;
      margin: 0 auto;
      border-radius: 4px;
    ">

  {% if page.figure_caption %}
  <p style="
    font-size: 0.85em;
    color: #666;
    margin-top: 8px;
    line-height: 1.5;
  ">
    {{ page.figure_caption | escape }}
  </p>
  {% endif %}

</div>
{% endif %}

## Results

The empirical analysis examines how class and protected-group membership imbalance affect disparities and the reliability of bias-mitigation methods. Figures 2–3 compare disparities across methods and imbalance ratios. Figures 4–5 assess mitigation effectiveness and fairness shortfall, while Figures 6–7 examine ranking stability and sensitivity to imbalance. Figure 8 presents fairness–profit trade-offs.

<div style="
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  gap: 20px;
  margin: 25px 0 35px;
">

  <!-- Figure 2 -->
  {% if page.figure1 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure1 | relative_url }}"
      alt="Disparity under mitigation methods and baseline"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure1_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 3 -->
  {% if page.figure2 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure2 | relative_url }}"
      alt="Disparity under different mitigation methods"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure2_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 4 -->
  {% if page.figure3 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure3 | relative_url }}"
      alt="Effectiveness of bias-mitigation methods"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure3_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 5 -->
  {% if page.figure4 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure4 | relative_url }}"
      alt="Fairness shortfall across imbalance levels"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure4_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 6 -->
  {% if page.figure5 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure5 | relative_url }}"
      alt="Normalised mean rank and ranking stability"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure5_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 7 -->
  {% if page.figure6 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure6 | relative_url }}"
      alt="Fairness stability and sensitivity"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure6_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 8 -->
  {% if page.figure7 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure7 | relative_url }}"
      alt="Fairness-profit trade-offs"
      style="width: 100%; height: auto; border-radius: 4px;">

    <p style="font-size: 0.8em; color: #666; line-height: 1.5; margin-top: 8px;">
      {{ page.figure7_caption | escape }}
    </p>

  </div>
  {% endif %}

</div>
