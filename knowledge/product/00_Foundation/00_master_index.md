# Leja Product Knowledge Index

## Purpose

This is the entry point for understanding Leja as a product.

Product knowledge explains what Leja is, who it serves, what people experience, what value it creates, what it currently promises, and which directions are active, provisional, deferred, or retired.

A professional, affected participant, partner, independent developer, funder, or investor should be able to read this layer without understanding how Leja is engineered.

## Authority direction

Product intent governs implementation.

Technical choices may change without changing what Leja means. Product documents therefore do not depend on frameworks, providers, databases, protocols, model vendors, deployment topology, or internal code structure.

When implementation cannot satisfy an active product promise, implementation is incomplete. It does not redefine the promise.

## Product status language

- **LOCKED**: part of Leja's product meaning or a required domain rule.
- **ACTIVE**: current product policy or scope.
- **PROVISIONAL**: intended direction requiring more evidence, design, legal review, or market validation.
- **DEFERRED**: outside the current product commitment.
- **RETIRED**: removed from the product and acquisition scope, with no assumed relaunch or automatic return condition. Retained paths explain the retirement or preserve explicitly historical context.

Unless a document explicitly says a capability is live, it describes approved or intended behaviour. Verify implementation before making a present-tense claim.

The customer model is professional/B2B. Workspace supports authorised property work; Presence is its approved market-facing representation and follow-up within one Leja product. Resident is retired as a separate product and acquisition market, with no assumed relaunch. Real clients, occupants, applicants, guests, payers, owners, and providers remain relevant participants with rights. See the [professional scope decision](05_product_decision_register.md#workspace-first-scope) and [release priorities](07_product_priorities_and_release.md).

## Authority map

1. `01_product_constitution.md` owns Leja's identity, audiences, promises, and core product invariants.
2. `06_property_domain_constitution.md` owns Property, Unit, rights, Offer, Listing, occupancy, and presentation meaning.
3. `02_surface_model.md` owns Workspace, its Presence projection, external participation, shared capabilities, and the retired Resident boundary.
4. `03_witnessing_model.md` owns the user-facing meaning of witnessed, durable, and correctable records.
5. `../02_Trust_and_Safety/` owns trust, consent, evidence visibility, disputes, and safety.
6. Persona and capability folders own detailed experience inside their scope.
7. `07_product_priorities_and_release.md` owns rolling product priority and release outcomes.
8. `05_product_decision_register.md` owns current cross-product decisions and their review conditions.
9. `../06_Revenue_and_Pricing/05_funding_strategy.md` owns the development funding case and the distinction between proposed work, evidence, and achieved results.

A detailed document may expand its owner. It may not create a conflicting version of the same truth.

## Product map

- `00_Foundation/`: product constitution, surfaces, witnessing, strategy, decisions, property truth, and release priorities
- `01_Identity/`: Personal RIN, BRN, Property PIN, and attribution
- `02_Trust_and_Safety/`: evidence, consent, privacy, Trust Graph views, fraud, disputes, and resolution
- `03_Workspace/`: solo professionals, staff, firms, principals, operations, intelligence, and Presence
- `04_Resident/`: retired consumer-product references and status notices; current professional service delivery belongs to Workspace and participant rights remain governed by active trust and consent policy
- `05_Hospitality/`: formal hospitality operators using the shared Property and Unit model
- `06_Revenue_and_Pricing/`: how Leja charges without selling trust or essential rights
- `07_Compliance_and_Consent/`: user rights, payment responsibility, regulated activities, and human review
- `08_Communication/`: contextual messaging, notices, reviews, and shared evidence
- `09_Trust_Fingerprint/`: retirement boundary for the consumer Trust Fingerprint; professional evidence presentation remains governed by Trust and Safety and Presence

Product numbering does not continue into technical numbering.

## Reading paths

### Understand Leja

Read `01_product_constitution.md`, `04_strategic_thesis.md`, and `02_surface_model.md`.

### Understand Workspace

Read `../03_Workspace/01_workspace_overview.md`, then the exact persona or capability record. [Service Delivery in Workspace](../03_Workspace/07_service_delivery.md) owns the detailed lifecycle for a service business doing the work or a professional coordinating an existing provider.

### Understand the retired Resident boundary

Read [Resident overview](../04_Resident/01_resident_overview.md) to understand what was retired and which participant protections remain. Retired references do not create a consumer roadmap. Property service providers use [Service Delivery in Workspace](../03_Workspace/07_service_delivery.md); the retired path is not a parallel provider specification.

### Understand commercial and funding claims

Read the [business model](../06_Revenue_and_Pricing/01_business_model.md) and [funding strategy](../06_Revenue_and_Pricing/05_funding_strategy.md). A product decision, technical demonstration, customer outcome, payment, and funding award establish different things.

### Understand partner or independent developer access

Read `../06_Revenue_and_Pricing/04_partner_and_developer_access.md`.

### Understand product and domain rules

Read `06_property_domain_constitution.md`, then the relevant Identity or Trust and Safety record.

### Understand cross-product decisions

Read `05_product_decision_register.md`.

## Conflict rule

Every important claim has one owner. Other documents link to that owner instead of copying the claim.

When two product documents appear to disagree, use the claim owner identified here and update or remove the duplicate wording.

Git and pull-request history preserve prior wording. Obsolete doctrine does not remain in active product knowledge.

Older technical designs or code paths do not override the current product scope. Product retirement is not evidence that application routes, stored records, deployment, or access controls have already been changed; those require their own implementation audit and delivery work.
