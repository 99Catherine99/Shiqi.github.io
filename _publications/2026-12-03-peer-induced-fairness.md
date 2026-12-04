---
title: "Peer-induced Fairness: A Causal Approach for Algorithmic Fairness Auditing"
collection: publications
category: job_market_paper
permalink: /publication/peer-induced-fairness/
date: 2026-12-03
authors: "Shiqi Fang, Zexun Chen, and Jake Ansell"
excerpt: "This paper develops a causal fairness-auditing framework, peer-induced fairness, to distinguish algorithmic discrimination from insufficient capability. Using peer comparisons and counterfactual reasoning, it provides a flexible and model-agnostic tool for fairness self-audits and external audits."

paperurl: "https://arxiv.org/pdf/2408.02558"
arxivurl: "https://arxiv.org/abs/2408.02558"

figure: "/images/publications/peer-induced-fairness-fig1.png"
figure_caption: "Fig. 1. Comparative analysis of loan approval likelihood across algorithmic treatment categories and peer groups. Rows correspond to extremely discriminated (ED), fairly treated (FT), and extremely privileged (EP) micro-firms; columns compare micro-firms with peers at group and individual levels."

pdf_public: true
pdf_path: "https://arxiv.org/pdf/2408.02558"
pdf_label: "Download PDF"
---

**Authors:** {{ page.authors }}

<p style="margin: 12px 0 20px;">
  <a href="{{ page.arxivurl }}"
     target="_blank"
     rel="noopener noreferrer">
    View on arXiv
  </a>

  &nbsp; | &nbsp;

  <a href="{{ page.paperurl }}"
     target="_blank"
     rel="noopener noreferrer">
    Download PDF
  </a>
</p>

## Abstract

As artificial intelligence and automation increasingly permeate decision-making systems, ensuring algorithmic fairness has become critical. This paper addresses a fundamental question often overlooked: how to audit algorithmic fairness scientifically. It is crucial to discern whether adverse decisions stem from algorithmic discrimination or merely from the subjects’ insufficient capabilities.

To tackle this, we develop an algorithmic fairness auditing framework, “peer-induced fairness”, that leverages counterfactual fairness and advanced causal inference techniques, such as the Single World Intervention Graph. Our approach transcends the typical trade-off between quantitative fairness measures and accuracy by aiming to assess algorithmic fairness at the individual level through peer comparisons and hypothesis testing, particularly in contexts like credit approval.

This framework effectively addresses data scarcity and imbalance—frequent data quality challenges in traditional models, and is a uniquely model-agnostic and flexible self-audit tool for stakeholders and an external audit tool for regulators, in a plug-and-play fashion. Additionally, it offers explainable feedback for those who receive unfavourable decisions due to insufficient capabilities.

We validate our framework in a practical context, highlighting the degree of algorithmic bias that arises, with 41.51% and 56.40% of subjects being either discriminated against or privileged respectively. It could also serve as a transparent, and adaptable tool suitable for diverse applications.

## Results

The figure below illustrates peer-induced fairness auditing outcomes across different algorithmic treatment categories. It compares micro-firms’ approval likelihoods with those of their peers at both group and individual levels.

{% if page.figure %}
<div style="text-align: center; margin: 24px 0 35px;">

  <img
    src="{{ page.figure | relative_url }}"
    alt="Peer-induced fairness auditing results"
    style="
      display: block;
      width: 100%;
      max-width: 560px;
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
