---
title: "Witnessing at Scale"
sidebarTitle: "Witnessing at Scale"
---

# Dimension B: AI as the Witnessing Model's Scale Engine

**Design status:** Target assistance for qualified evidence workflows. The [audited witness helper](../00_Foundation/03_implementation_status.md) currently persists and anchors nothing. This design does not establish an operating witnessing pipeline or require Resident participation.

> **Product authority:**
> - [05 ai decision limits](../../product/07_Compliance_and_Consent/05_ai_decision_limits.md)
> - [02 surface model](../../product/00_Foundation/02_surface_model.md)
> - [Witnessing model](../../product/00_Foundation/03_witnessing_model.md)
> - [Service delivery](../../product/03_Workspace/07_service_delivery.md)
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.

---

## What It Does

The intended benefit is to reduce repetitive preparation and review work while preserving the confirmation required for each claim. Scale and cost improvements must be measured after a complete supported workflow exists.

The witnessing model requires the authorised human or verified-provider confirmation appropriate to the claim. AI preparation cannot substitute for that authority. Operational logging remains useful while a corroborating confirmation is absent; a missing approval, signature or contractual acceptance still blocks the action that requires it.

Preparation retains exact claim and terms version, source or intermediary, responder assurance, covered scope and correction state. A completion report is not an inspection, acceptance, payment confirmation or permission to publish. Imported evidence, silence, repeated responses and a model conclusion cannot manufacture a qualified witness. The supported manual workflow remains useful if AI is unavailable.

AI's role: carry the weight everywhere human judgment is not load-bearing,
so human attention is concentrated exactly where it matters.

---

## The Division of Labor

**AI HANDLES:**
- Document pre-screening: flags anomalies before human review
- Consistency checking: cross-references claimed information against
  uploaded evidence and existing records
- Submission triage: routes according to evaluated risk, evidence conflicts,
  confidence, and consequence; no fixed review percentage is assumed
- Regional pattern evaluation: account for legitimate document variation and
  measure false positives across the supported regions
- Fraud pattern surfacing: separately gated network-level proposals under
  [Dimension E](06_dimension_e_fraud_detection.md), with permitted inputs and human review
- Maintenance request categorization: routes to correct service category

**HUMAN HANDLES:**
- Consequential attestations: fraud flags, dispute resolutions,
  formal record challenges
- Edge cases: anything AI flags as outside its confidence threshold
- Appeals: any party disputing an AI-assisted decision
- Policy interpretation: novel situations not covered by existing rules

---

## The Non-Negotiable Governance Rule

The boundary between what AI handles and what humans handle must be
formally defined and never drifted. The moment AI starts making
consequential decisions because it appears cheaper to automate them, the
witnessing model's integrity begins to degrade.

This boundary is a product governance requirement, not an engineering
preference. Speed and cost do not override it.

---

## How It Generates Value

Measure preparation time, review effort, correction rate, false positives, appeal outcomes, and cost per qualified record. Reduced workload is a hypothesis to test, not permission to remove consequential human or provider confirmation. A professional can keep an attributed operational record while a required confirmation remains pending or disputed.
