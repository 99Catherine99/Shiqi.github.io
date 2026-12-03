---
title: "A Multivariate Graph Framework for Joint PD–LGD Modelling"
collection: publications
category: working_papers
permalink: /publication/multivariate-graph-pd-lgd/
date: 2026-12-03
authors: "Shiqi Fang, Jake Ansell and Zexun Chen"
status: "Working Paper"
excerpt: "This paper develops a multivariate graph-structured framework to jointly model mortgage default, loss incidence, and loss severity while capturing spatial, temporal, and cross-outcome dependence. Empirical results show that the three outcomes benefit from different dependence structures, particularly when direct covariate information is limited."
figure: "/images/publications/multivariate-graph-framework.png"
figure_caption: "Fig. 1. Multivariate graph-structured modelling framework. Panels (a)–(d) show the baseline, joint temporal, joint spatial, and additive spatial–temporal models; panel (e) extends the framework with spatio-temporal interactions."
pdf_public: false
pdf_path: "/files/multivariate-graph-pd-lgd.pdf"
pdf_label: "Download PDF"
---

**Author:** {{ page.authors }}

**Status:** *{{ page.status }}*

{% if page.pdf_public == true and page.pdf_path %}
<p>
  <a href="{{ page.pdf_path | relative_url }}" target="_blank" rel="noopener noreferrer">
    {{ page.pdf_label | default: "Download PDF" | escape }}
  </a>
</p>
{% endif %}

## Abstract

Credit risk models increasingly account for spatial and temporal effects. Credit risk, however, comprises multiple related outcomes, including default and the loss realised after default. It remains unclear whether these outcomes exhibit distinct spatial and temporal effects, whether these effects are dependent across outcomes, and whether additional variation arises from spatio-temporal interactions. Modelling the outcomes separately can therefore leave common variation unexplained and prevent information from being shared across spatial and temporal neighbours and related credit outcomes.

We develop a general Multivariate Graph-Structured Framework and a family of joint models to address these issues. The framework assigns outcome-specific effects to spatial and temporal domains. Graphs govern dependence across neighbours spatially and temporally, while domain-specific cross-outcome precision matrices govern dependence among different credit outcomes. The framework nests a baseline model without spatial or temporal effects, models with spatial or temporal effects alone, a model with additive spatial and temporal effects, and models with alternative spatio-temporal interactions.

We apply our framework to mortgage credit risk by jointly modelling PD, loss incidence, and loss severity using a real-world mortgage dataset. The results show that PD benefits mainly from temporal effects, loss incidence from combined spatial and temporal effects, and loss severity primarily from spatial effects. Spatio-temporal interactions provide additional gains only for selected outcomes. These credit outcomes are related spatially. Out-of-time evaluations further show that the predictive value of spatial and temporal effects becomes more pronounced as covariates are reduced, highlighting the value of borrowing information across neighbouring units and related credit outcomes when direct information is limited.

## Model Framework

The figure compares the baseline model with specifications that introduce joint temporal dependence, joint spatial dependence, and their additive and interactive extensions across credit outcomes.

{% if page.figure %}
<div style="text-align: center; margin: 24px 0 35px;">
  <img src="{{ page.figure | relative_url }}"
       alt="Multivariate graph-structured modelling framework"
       style="display: block; width: 100%; max-width: 530px; height: auto; margin: 0 auto; border-radius: 4px;">
  {% if page.figure_caption %}
  <p style="font-size: 0.85em; color: #666; line-height: 1.5; margin-top: 8px;">
    {{ page.figure_caption | escape }}
  </p>
  {% endif %}
</div>
{% endif %}
