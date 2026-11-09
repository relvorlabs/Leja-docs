# Leja Product Knowledge Index

## Purpose

This is the entry point for understanding Leja as a product.

Product knowledge explains what Leja is, who it serves, what people experience, what value it creates, what it currently promises, and which directions are active, provisional, or deferred.

A consumer, operator, partner, independent developer, or investor should be able to read this layer without understanding how Leja is engineered.

## Authority direction

Product intent governs implementation.

Technical choices may change without changing what Leja means. Product documents therefore do not depend on frameworks, providers, databases, protocols, model vendors, deployment topology, or internal code structure.

When implementation cannot satisfy an active product promise, implementation is incomplete. It does not redefine the promise.

## Product status language

- **LOCKED**: part of Leja's product meaning or a required domain rule.
- **ACTIVE**: current product policy or scope.
- **PROVISIONAL**: intended direction requiring more evidence, design, legal review, or market validation.
- **DEFERRED**: outside the current product commitment.

Unless a document explicitly says a capability is live, it describes approved or intended behaviour. Verify implementation before making a present-tense claim.

The current scope is professional work in Workspace with Presence as its market-facing projection. Resident is deferred. Retained Resident references preserve future design context; they are not current build instructions, release gates, navigation requirements, or commercial offers. See the [Workspace-first decision](05_product_decision_register.md#workspace-first-scope) and [release priorities](07_product_priorities_and_release.md).

## Authority map

1. `01_product_constitution.md` owns Leja's identity, audiences, promises, and core product invariants.
2. `06_property_domain_constitution.md` owns Property, Unit, rights, Offer, Listing, occupancy, and presentation meaning.
3. `02_surface_model.md` owns Workspace, its Presence projection, participant contexts, shared capabilities, and the boundary around a possible future Resident surface.
4. `03_witnessing_model.md` owns the user-facing meaning of witnessed, durable, and correctable records.
5. `../02_Trust_and_Safety/` owns trust, consent, evidence visibility, disputes, and safety.
6. Persona and capability folders own detailed experience inside their scope.
7. `07_product_priorities_and_release.md` owns rolling product priority and release outcomes.
8. `05_product_decision_register.md` owns current cross-product decisions and their review conditions.

A detailed document may expand its owner. It may not create a conflicting version of the same truth.

## Product map

- `00_Foundation/`: product constitution, surfaces, witnessing, strategy, decisions, property truth, and release priorities
- `01_Identity/`: Personal RIN, BRN, Property PIN, and attribution
- `02_Trust_and_Safety/`: evidence, consent, privacy, Trust Graph views, fraud, disputes, and resolution
- `03_Workspace/`: solo professionals, staff, firms, principals, operations, intelligence, and Presence
- `04_Resident/`: deferred reference designs for future individual participation, discovery, stays, personal intelligence, and optional paid tools; current professional service delivery belongs to Workspace
- `05_Hospitality/`: formal hospitality operators using the shared Property and Unit model
- `06_Revenue_and_Pricing/`: how Leja charges without selling trust or essential rights
- `07_Compliance_and_Consent/`: user rights, payment responsibility, regulated activities, and human review
- `08_Communication/`: contextual messaging, notices, reviews, and shared evidence
- `09_Trust_Fingerprint/`: purpose-limited, evidence-backed trust presentation

Product numbering does not continue into technical numbering.

## Reading paths

### Understand Leja

Read `01_product_constitution.md`, `04_strategic_thesis.md`, and `02_surface_model.md`.

### Understand Workspace

Read `../03_Workspace/01_workspace_overview.md`, then the exact persona or capability record.

### Understand the deferred Resident boundary

Read [Resident overview](../04_Resident/01_resident_overview.md) only when assessing future individual access or preserving shared-record meaning. Do not use it to add Resident work to the current release. Property service providers use the [professional capabilities](../03_Workspace/02_professional_capabilities.md) in Workspace.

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
