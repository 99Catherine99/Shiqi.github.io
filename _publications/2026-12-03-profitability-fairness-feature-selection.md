---
title: "Profitability and Fairness in Credit Scoring: A Multi-Objective Feature-Selection Framework"
collection: publications
category: job_market_paper
permalink: /publication/profitability-fairness-feature-selection/
date: 2026-12-03
authors: "Shiqi Fang and Ke Bi"
status: "Under review at Journal of the Operational Research Society (JORS, ABS 3)"
excerpt: "This paper proposes a nested multi-objective feature-selection framework that jointly optimises lending profitability and fairness by searching over feature subsets and decision thresholds. Experiments across three credit-scoring datasets show that the framework identifies diverse competitive solutions along the profitability–fairness Pareto frontier."
figure: "/images/publications/profitability-fairness-feature-selection.png"
figure_caption: "Fig. 1. Profitability–fairness trade-offs on the GMSC dataset (seed 0). Rows compare unconditional and conditional lending fairness; columns show fairness–TEP, fairness–feature count, and TEP–feature count projections."
pdf_public: false
pdf_path: "/files/profitability-fairness-feature-selection.pdf"
pdf_label: "Download PDF"
---

**Authors:** {{ page.authors }}

**Status:** *{{ page.status }}*

{% if page.pdf_public == true and page.pdf_path %}
<p style="margin: 12px 0 20px;">
  <a href="{{ page.pdf_path | relative_url }}" target="_blank" rel="noopener noreferrer">{{ page.pdf_label | default: "Download PDF" | escape }}</a>
</p>
{% endif %}

## Abstract

Machine learning is increasingly used in consumer credit scoring to improve risk discrimination and lending profitability, but it raises regulatory concerns about algorithmic fairness. Existing bias-mitigation methods typically embed fairness as a constraint or penalty in the learning objective on fixed feature sets, which yields a single optimal solution at a pre-specified fairness level and leaves lenders unable to compare alternative lending strategies. They also treat decision thresholds as pre-specified or independently calibrated, despite their influence on both profitability and fairness.

This study proposes a nested multi-objective feature selection framework that jointly considers lending profitability and fairness. At the inner level, each candidate feature subset is evaluated across a range of thresholds to identify its non-dominated profitability-fairness frontier. At the outer level, the entire inner frontier is incorporated into an evolutionary search over feature subsets to approximate the global Pareto frontier.

Comprehensive empirical evaluations across three credit-scoring datasets, eight benchmark methods, and two measures of lending-decision disparities show that the proposed framework identifies a diverse set of competitive solutions, many of which remain non-dominated against competing methods. The resulting frontier enables lenders to flexibly select feature subset-threshold combinations that balance profitability and fairness according to their preferences and regulatory requirements.

## Results

The figure compares the profitability–fairness performance of alternative feature-selection methods under two fairness objectives. The paired projections illustrate how lending profit, disparity, and the number of selected features interact across candidate solutions.

{% if page.figure %}
<div style="text-align: center; margin: 24px 0 35px;">
  <img src="{{ page.figure | relative_url }}" alt="Profitability, fairness and feature-selection trade-offs" style="display: block; width: 100%; max-width: 650px; height: auto; margin: 0 auto; border-radius: 4px;">
  {% if page.figure_caption %}
  <p style="font-size: 0.85em; color: #666; line-height: 1.5; margin-top: 8px;">{{ page.figure_caption | escape }}</p>
  {% endif %}
</div>
{% endif %}
