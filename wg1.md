---
title: WG1 - Quality Assessment and Quality Control
---

## WG1: Quality Assessment and Quality Control

How can researchers know whether neuroimaging data are of sufficient quality to use—and make those assessments more consistent, transparent and reproducible? INDoS Working Group 1 is addressing this challenge by bringing together expertise and existing initiatives to improve quality assessment (QA) and quality control (QC) practices across neuroimaging. The goal is to work toward shared standards and guidelines that make it easier to evaluate data quality, reduce duplication of effort, improve reproducibility, and support the reliable reuse of neuroimaging data—including in advanced applications such as AI.

Questions? See the [contact page](/contact) or write to the WG1 mailing list.

### Coordination

<div class="person-cards">
{% assign leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG1 leader'" %}
{% assign co_leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG1 co-leader'" %}
{% assign coordinators = leaders | concat: co_leaders | sort: "coordination_order" %}
{% for person in coordinators %}
  {% include person person=person coordination="no" institution="no" %}
{% endfor %}
</div>

## Task forces

### TF1: Existing practices in neuroimaging

_Led by Karel Mauricio Lopez Vilaret._

Mapping and examining existing QA/QC approaches, standards, tools and initiatives across neuroimaging to identify common practices, gaps and opportunities for greater alignment.

### TF2: Practices in other domains

Looking beyond neuroimaging to understand how other research and data-intensive fields approach quality assessment and control—and what neuroscience can learn from them.

### TF3: EEG quality assessment

Bringing together expertise in EEG to examine approaches for assessing data quality and work toward clearer and more consistent QA/QC practices.

### TF4: MEG quality assessment

Examining existing approaches to MEG data quality and identifying opportunities for shared practices and guidance.

### TF5: MRI quality assessment

Bringing together existing knowledge, tools and initiatives around MRI quality assessment to support more transparent and interoperable QA/QC practices.