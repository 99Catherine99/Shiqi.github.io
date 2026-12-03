---
title: "Dynamic Disparity Monitoring under Limited Information: Theory and Evidence from Mortgage Risk"
collection: publications
category: job_market_paper
permalink: /publication/dynamic-disparity-monitoring/
date: 2026-12-03
authors: "Shiqi Fang"
status: "Under review at Production and Operations Management (UTD24)"
excerpt: "This paper develops a dynamic partial identification framework to monitor disparities in mortgage credit outcomes when protected attributes are unavailable. Using Freddie Mac and HMDA data, it shows that conventional proxy-based estimates can mask substantial identification uncertainty, highlighting the importance of monitoring disparities across outcomes and over the loan lifecycle."
figure: "/images/publications/disparity-monitoring.png"
figure_caption: "Sharp Fréchet bounds on White–Non-White disparities across six mortgage outcomes over the loan lifecycle. Solid bars show identified intervals; dashed lines indicate 95% confidence intervals for their endpoints."
pdf_public: false
pdf_path: "/files/dynamic-disparity-monitoring.pdf"
pdf_label: "Download PDF"
---

**Author:** {{ page.authors }}

**Status:** *{{ page.status }}*

{% if page.pdf_public == true and page.pdf_path %}
<p>
  <a href="{{ page.pdf_path | relative_url }}"
     target="_blank"
     rel="noopener noreferrer">
    {{ page.pdf_label | default: "Download PDF" | escape }}
  </a>
</p>
{% endif %}

## Abstract

Regulatory agencies and lending institutions monitor credit risk models for disparities across protected groups and decide whether to initiate investigations or internal model reviews. In mortgage lending, such monitoring faces two challenges. Predicted risk evolves over the loan lifecycle, so disparities assessed at a single decision point can miss those that emerge, grow, or reverse after origination. Moreover, protected attributes are typically absent from loan-performance data, and current proxy-based point estimates mask the uncertainty that arises since proxies cannot reveal group membership.

With limited protected information, we develop a dynamic partial identification framework that derives sharp bounds on disparities in credit outcomes over the loan lifecycle, to monitor dynamic disparity. We further characterise the determinants of identification uncertainty, which allow regulatory agencies and lending institutions to anticipate, before monitoring, where proxy-based conclusions will be informative, and which determinants can be changed to reduce the uncertainty.

Using Freddie Mac and Home Mortgage Disclosure Act records, we find that, under both binary and multi-group comparisons, the disparity cannot be determined for any credit outcome, whereas current practice would report a precise point estimate of definite sign. Identification uncertainty substantially exceeds estimation uncertainty and is largest for the smallest minority groups. It also differs across outcomes and over time. Monitoring therefore needs to be assessed across outcomes and horizons.

Our framework could monitor dynamic disparity reliably, and indicate when proxy-based monitoring can support investigation or model review.

## Research Framework

The following figure illustrates the proposed framework for dynamic disparity monitoring.

{% if page.figure %}
<div style="text-align: center; margin: 25px 0;">

  <img
    src="{{ page.figure | relative_url }}"
    alt="Dynamic disparity monitoring framework"
    style="
      display: block;
      width: 100%;
      max-width: 500px;
      height: auto;
      margin: 0 auto;
      border-radius: 4px;
    ">

  {% if page.figure_caption %}
  <p style="font-size: 0.85em; color: #666; margin-top: 8px;">
    {{ page.figure_caption | escape }}
  </p>
  {% endif %}

</div>
{% endif %}
