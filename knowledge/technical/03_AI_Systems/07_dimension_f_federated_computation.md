# Dimension F: Federated Computation Engine

> **Product authority:**
> - `.knowledge/product/07_Compliance_and_Consent/05_ai_decision_limits.md`
> - `.knowledge/product/00_Foundation/02_surface_model.md`
>
> This technical record implements those product truths. Product meaning, user rights, audiences, and priority remain owned by product knowledge.
---

## Summary

Banks submit proprietary risk model parameters to Leja's endpoint.
Leja AI runs the model against anonymized three-track Trust Graph data.
Bank receives only the output score. Raw data never leaves Leja.

Full technical specification is written at institutional capability design time.
Prerequisites before any capability contract activates this institutional capability activation condition:
- Independent security audit of the computation endpoint
- NDPA legal review of the specific consent language
- NDPC registration active
- Minimum 10,000 verified RINs with 12+ months of data
- At least one institutional partner in agreement

---

# Dimension G: Service Participation Trust Matcher
## dependent capability

Full specification in `03_resident_backend.md` — `findCompatibleProviders()` function.

Core principle: Trust tier compatibility, behavioral compatibility, property
context, and repeat hire history — not just proximity and price.

Inclusion rule: Bronze-tier users get appropriate matches, not exclusion.
