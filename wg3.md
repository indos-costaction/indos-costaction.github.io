---
title: WG3 - Automated Preprocessing Pipelines
---

## WG3: Automated Preprocessing Pipelines

How can we make neuroscience preprocessing workflows more transparent, reproducible and easier for researchers to navigate? INDoS Working Group 3 is bringing together expertise across neuroimaging modalities to examine existing preprocessing tools and workflows, understand current practices around preprocessing and provenance, and develop practical training resources.

Questions? See the [contact page](/contact) or write to the WG3 mailing list.

### Coordination

<div class="person-cards">
{% assign leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG3 leader'" %}
{% assign co_leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG3 co-leader'" %}
{% assign coordinators = leaders | concat: co_leaders | sort: "coordination_order" %}
{% for person in coordinators %}
  {% include person person=person coordination="no" institution="no" %}
{% endfor %}
</div>

## Task forces

### TF1: Inventory of tools and workflows

_Led by Friedrich Carrle._

Developing an expert-informed inventory of preprocessing tools and workflows across neuroimaging modalities. The task force is considering how tools can be meaningfully organized—for example, by modality, processing stage or type of artifact correction—and what researchers need to know to select and use them effectively. The aim is to go beyond simply listing available software by adding expert descriptions and practical information that can help researchers navigate the preprocessing landscape.

### TF2: Literature review on preprocessing and provenance

Reviewing the scientific literature to understand how preprocessing methods and provenance are currently described and reported across neuroscience. The task force is developing the scope and methodology for a structured review, including common questions across modalities as well as modality-specific analyses. The work is expected to include preregistration and independent review of the literature Expertise across MRI, fMRI, EEG and other modalities is particularly valuable as the review teams develop.

### TF3: Training materials

_Led by Başak Esin Köktürk Güzel._

Developing practical training resources linked to the INDoS Training Workshop, with an initial focus on MRI and EEG preprocessing. The task force is exploring different levels of training, existing resources that can be reused or adapted, and how standardized and reproducible pipelines can be incorporated into neuroscience training.

## Activities

### Federated Journal Club

The **Federated Journal Club** is a trainee-oriented reading activity, transversal
across WG3's Task Forces, in which participants collaboratively read and critically
annotate the neuroimaging-preprocessing literature across nine imaging modalities plus
a cross-modality methods category. It is **open to everyone** — no INDoS membership
required — and especially welcomes trainees and early-career researchers.

Everything you need to take part — eligibility, how to claim and review papers, a
guide on how to read a paper, and the live leaderboard — lives on the dedicated
**[Federated Journal Club site](https://www.indos-costaction.eu/journal-club/)**.

👉 **[Join the Journal Club →](https://www.indos-costaction.eu/journal-club/participate.html)**
