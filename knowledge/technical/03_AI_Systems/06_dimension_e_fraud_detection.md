---
title: "Network Fraud Detection"
sidebarTitle: "Fraud Detection AI"
---

# Dimension E: Network-Level Fraud Detection

> **Product authority:**
> - `.knowledge/product/07_Compliance_and_Consent/05_ai_decision_limits.md`
> - `.knowledge/product/00_Foundation/02_surface_model.md`
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

Network-level fraud detection surfaces patterns no single organisation can see, across the
witnessed record set. It reads payment and identity events; it supports the human
fraud-resolution decision (it never sets a confirmed fraud flag itself); and it makes the
Workspace and Admin surfaces safer. See `09_ai_governance` for the human-in-the-loop
boundary.

## The post-payment fraud check
After every payment confirmation, a worker job runs a background fraud check (the payment is
already recorded; this never blocks the user). It performs, in order:

1. **Duplicate reference** — if another payment in the same organisation already used this
   reference, raise a tier-1 dispute flag with the duplicate as evidence and stop.
2. **Evidence similarity** — when external payment evidence was attached, compare it against
   prior evidence for visual/structural duplication.
3. **Network velocity & clustering** — check for unusual transaction velocity, geographic
   clustering, and cross-party patterns across organisations.

Any hit creates a fraud flag for human review (tiered: dispute → verified → severe). AI
surfaces; a human resolves. Flag types, tiers, and the review workflow are described in
`06_Data_Model/07_ai_metadata_entities` and `07_System_Architecture/04_admin_backend`.

---

# Dimension F: Federated Computation Engine
activation condition: future capability. Partner models run on Leja data; raw data never leaves. A
security audit is required before any code is written; endpoint design waits for its dependency contract
loop that activates it.

---

# Dimension G: Service Participation Trust Matcher
activation condition: future capability. Compatibility-first matching for service, space, and stay
participation. See `07_System_Architecture/03_resident_backend` for the matching approach.
