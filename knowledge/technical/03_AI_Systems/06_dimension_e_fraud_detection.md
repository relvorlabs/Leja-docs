---
title: "Network Fraud Detection"
sidebarTitle: "Fraud Detection AI"
---

# Dimension E: Network-Level Fraud Detection

**Design status:** Future evidence-dependent detection beyond the first professional workflow. Basic source validation, duplicate protection, access control, and review remain required for every delivered capability. This file does not establish an operating fraud worker or cross-organisation data access; see the [source audit](../00_Foundation/03_implementation_status.md).

> **Product authority:**
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [Fraud and dispute rules](../../product/02_Trust_and_Safety/04_fraud_and_disputes.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

The proposed network-level capability may surface patterns across appropriately permitted records. It would read qualified payment and identity events to support human review in Workspace and Admin. It must never set a confirmed fraud finding itself. See [AI Governance](09_ai_governance.md) for the human-review boundary.

## The post-payment fraud check

An approved implementation may schedule a check after payment confirmation through the outbox. A background check is not payment confirmation, and a worker outage must not silently rewrite financial state. A proposed check considers:

1. **Duplicate reference** — if another payment in the same organisation already used this
   reference, create a possible-duplicate review item with the source evidence; do not declare fraud automatically.
2. **Evidence similarity** — when external payment evidence was attached, compare it against
   prior evidence for visual/structural duplication.
3. **Network velocity & clustering** — check for unusual transaction velocity, geographic
   clustering, and cross-party patterns across organisations.

Any finding remains an anomaly or review candidate until the authorised process resolves it. Preserve benign explanations, evidence, uncertainty, notice, correction, and appeal. Review state is defined in [Evidence Entities](../01_Domain_Model/05_evidence_and_trust_entities.md) and [Admin Architecture](../02_System_Architecture/04_admin_application.md).

Cross-organisation analysis requires its own lawful purpose, minimised input, access policy, evaluation, and release approval. Being connected to Leja does not authorise unrestricted graph inspection. No detection job requires a Resident account or treats absence of enrolment as suspicious.

Detection must not reconstruct retired consumer Fingerprint dimensions, requester or guest reputation, a hidden blacklist or an adverse label from silence. Current-case review preserves the exact source and claim version, actor assurance, uncertainty and correction. Neither a model alert nor a contested allegation becomes a verified professional or public outcome.

## Broader scoped review candidates

When the underlying domains and permissions are ready, reviewed tasks may also examine conflicting ownership or mandate claims, duplicate Unit or Listing patterns, repeated Agreement/Booking/occupancy conflicts, document similarity, and payment or deposit anomalies. Each candidate must retain source records, actors, precise physical scope, authority context, evidence, confidence, and plausible benign explanations. Repeated disputes alone cannot establish wrongdoing.

---

## Related deferred capability

[Federated computation](07_dimension_f_federated_computation.md) owns its institutional requirements and activation decision.

---

## Related service capability

[Service matching](08_dimension_g_service_matcher.md) supports the Workspace service lifecycle when approved. Its basic filters and optional evidence-dependent recommendations do not depend on a Resident backend.
