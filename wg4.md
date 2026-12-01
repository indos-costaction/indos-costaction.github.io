---
title: WG4 - Ethics, Practices, and Regulations
---

## WG4: Ethics, Practices, and Regulations

How can we share human neuroimaging data as openly as possible while protecting participants and meeting our ethical and legal responsibilities?

Data sharing is essential for reproducible and collaborative neuroscience—but human neuroimaging data raise important questions around privacy, consent, reidentification, data protection and regulatory compliance.

INDoS Working Group 4 brings together expertise from neuroscience and beyond to address these challenges and support responsible and sustainable data sharing.

The WG aims to develop practical guidance, tools and training that help researchers navigate ethical and legal frameworks while maximizing the scientific and societal value of shared data.

Questions? See the [contact page](/contact) or write to the WG4 mailing list.

### Coordination

<div class="person-cards">
{% assign leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG4 leader'" %}
{% assign co_leaders = site.data.members | where_exp: "member", "member.coordination contains 'WG4 co-leader'" %}
{% assign coordinators = leaders | concat: co_leaders | sort: "coordination_order" %}
{% for person in coordinators %}
  {% include person person=person coordination="no" institution="no" %}
{% endfor %}
</div>

## Task forces

### TF1: Anonymity and reidentification

_Led by Alexandros Karakasidis._

Exploring the challenges of protecting participant identity in shared neuroimaging data, including the potential for reidentification and approaches for mitigating these risks.

### TF2: Ethics open-science and data sharing

_Led by Jochem Rieger._

Examining how principles of openness and transparency can be balanced with participants' rights, researcher responsibilities and the ethical challenges associated with sharing human data.

### TF3: Clinical and non-clinical aspects

_Led by Stefanie Thust._

Considering how the ethical and practical requirements surrounding data sharing may differ between clinical and non-clinical research contexts.

### TF4: Legal aspects

_Led by Claude Bajada._

Examining the legal and regulatory frameworks affecting neuroimaging data sharing, including data protection requirements such as the GDPR, and working toward practical guidance for researchers.
