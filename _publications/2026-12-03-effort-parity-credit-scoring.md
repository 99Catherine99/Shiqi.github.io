---
title: "Effort Parity in Algorithmic Credit Scoring: Revealing and Mitigating Masked Inequality"
collection: publications
category: job_market_paper
permalink: /publication/effort-parity-credit-scoring/
date: 2026-12-03
authors: "Shiqi Fang"
status: "Major R&R at Management Science (Reject and Resubmit, UTD24)"

excerpt: "This paper develops an effort-centric fairness framework for credit scoring to reveal masked inequality in future credit access. Using mortgage data, it shows that effort-parity regularisation can substantially reduce disparities while making predictive and risk-return trade-offs explicit."

paperurl: "https://arxiv.org/pdf/2607.28847"
arxivurl: "https://arxiv.org/abs/2607.28847"

figure1: "/images/publications/effort-parity-fig1.png"
figure1_caption: "Fig. 1. Trade-off between predictive performance and effort disparity reduction under feature-independent effort parity. The panels show how regularisation strength affects effort disparity reduction and changes in predictive performance."

figure2: "/images/publications/effort-parity-fig2.png"
figure2_caption: "Fig. 2. Trade-off between predictive performance, profit, and effort disparity reduction under causal effort parity. The panels illustrate fairness improvements and associated changes in model performance across regularisation strengths."

figure3: "/images/publications/effort-parity-fig3.png"
figure3_caption: "Fig. 3. Case study of a rejected mortgage applicant and alternative improvement plans. The table illustrates the feature changes required to reach approval under different actionable pathways."
---

**Author:** {{ page.authors }}

**Status:** *{{ page.status }}*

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

Algorithmic credit scoring must satisfy fairness and explanation requirements, yet prevailing predictive-parity criteria assess only outcomes at the decision point. They can therefore overlook whether rejected applicants face unequal burdens in reaching future approval, a phenomenon we call masked inequality.

We develop an effort-centric framework that measures an applicant's effort as the minimum weighted cost of feasible changes required to cross the approval boundary. The framework distinguishes feature-independent actions from additive structural shifts that propagate through a causal model and defines parity by comparing average minimum effort across protected groups. We derive tractable local expressions for general differentiable classifiers and exact expressions for logistic regression, embed them in an in-processing fairness objective, and bound changes in portfolio credit risk. The same optimisation yields actionable pathways to approval.

Using mortgage data with continuous and discrete features, we find that rejected female applicants require greater effort even when standard predictive-parity criteria are satisfied. Feature-independent regularisation reduces the effort gap by more than 50% with modest predictive changes. Causal regularisation yields reductions above 90% at the tested positive penalty weights, but with larger predictive and risk-return trade-offs. Expected and unexpected losses remain broadly stable under feature-independent regularisation and increase under causal regularisation; RAROC declines but remains positive.

These results show that effort parity complements predictive fairness by revealing and mitigating hidden barriers to future credit access while making the associated operational trade-offs explicit.

## Results

The following figures illustrate the fairness improvements and predictive trade-offs achieved by effort-parity regularisation. Figures 1–2 compare the effects of feature-independent and causal regularisation on effort disparities and model performance. Figure 3 presents a rejected mortgage applicant and alternative pathways to approval.

<div style="
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  gap: 20px;
  margin: 25px 0 35px;
">

  <!-- Figure 1 -->
  {% if page.figure1 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure1 | relative_url }}"
      alt="Feature-independent effort parity trade-off"
      style="
        display: block;
        width: 100%;
        height: auto;
        margin: 0 auto;
        border-radius: 4px;
      ">

    <p style="
      font-size: 0.8em;
      color: #666;
      line-height: 1.5;
      margin-top: 8px;
    ">
      {{ page.figure1_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 2 -->
  {% if page.figure2 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure2 | relative_url }}"
      alt="Causal effort parity trade-off"
      style="
        display: block;
        width: 100%;
        height: auto;
        margin: 0 auto;
        border-radius: 4px;
      ">

    <p style="
      font-size: 0.8em;
      color: #666;
      line-height: 1.5;
      margin-top: 8px;
    ">
      {{ page.figure2_caption | escape }}
    </p>

  </div>
  {% endif %}

  <!-- Figure 3 -->
  {% if page.figure3 %}
  <div style="
    flex: 0 1 300px;
    max-width: 300px;
    min-width: 220px;
    text-align: center;
  ">

    <img
      src="{{ page.figure3 | relative_url }}"
      alt="Rejected mortgage applicant and improvement plans"
      style="
        display: block;
        width: 100%;
        height: auto;
        margin: 0 auto;
        border-radius: 4px;
      ">

    <p style="
      font-size: 0.8em;
      color: #666;
      line-height: 1.5;
      margin-top: 8px;
    ">
      {{ page.figure3_caption | escape }}
    </p>

  </div>
  {% endif %}

</div>
