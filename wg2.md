---
title: WG2 - Metadata
---

## WG2: Metadata

How can we make neuroscience data easier to describe, share, understand and reuse? INDoS Working Group 2 is addressing this challenge through five task forces focused on improving the use of **[BIDS](https://bids.neuroimaging.io) (Brain Imaging Data Structure)** and the metadata surrounding neuroscience datasets.

Questions? See the [contact page](/contact) or write to the WG2 mailing list.

### Coordination

<div class="person-cards">
{% assign leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG2 leader'" %}
{% assign co_leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG2 co-leader'" %}
{% assign coordinators = leaders | concat: co_leaders | sort: "coordination_order" %}
{% for person in coordinators %}
  {% include person person=person coordination="no" institution="no" %}
{% endfor %}
</div>

## Task forces

### TF1: BIDS outreach and augmentation

Identifying, consolidating and curating known metadata issues and useful community resources to help strengthen the use of BIDS.

### TF2: Creation of guidelines on how to best make use of BIDS

Developing practical guidance to help researchers make effective and consistent use of BIDS.

### TF3: Tool alignment - primarily tools that support creation of BIDS-compliant datasets or that work with BIDS-compliant datasets

_Led by Karel Mauricio Lopez Vilaret._

Exploring alignment between tools that support the creation of BIDS-compliant datasets and tools that work with BIDS data, including ongoing work around BIDS Manager.

### TF4: Demonstrator datasets

Developing example datasets that can demonstrate good practice and support adoption.

### TF5: Training materials

Developing modular training resources covering both modality-general and modality-specific aspects of BIDS and metadata.
