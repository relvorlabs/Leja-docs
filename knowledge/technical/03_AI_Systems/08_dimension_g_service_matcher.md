---
title: "Service Matching"
sidebarTitle: "Service Matching"
---

# Dimension G: Service Participation Trust Matcher

> **Product authority:**
> - `.knowledge/product/07_Compliance_and_Consent/05_ai_decision_limits.md`
> - `.knowledge/product/00_Foundation/02_surface_model.md`
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.
Full specification is in `04_dimension_c_resident_advocate.md` (Dimension G section)
and the implementation is in `07_System_Architecture/03_resident_backend.md`
(`findCompatibleProviders()` function).

Core principle: Trust tier compatibility + behavioral compatibility +
property context + repeat hire history. Not just proximity and price.

Inclusion rule: Bronze-tier users receive appropriate matches at every tier.
The algorithm does not optimize exclusively for top-tier transactions.
