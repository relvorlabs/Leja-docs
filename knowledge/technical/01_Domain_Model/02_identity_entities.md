---
title: "Identity Entities"
sidebarTitle: "Identity Entities"
---

# Identity Entities

**Model status:** Target domain contract with an existing shared-identity seam. The [pinned implementation audit](../00_Foundation/03_implementation_status.md) identifies what is actually persisted and which relationship models are still absent.

> **Product authority:**
> - [01 product constitution](../../product/00_Foundation/01_product_constitution.md)
> - [06 property domain constitution](../../product/00_Foundation/06_property_domain_constitution.md)
>
> This record implements identity and relationship persistence without redefining product meaning.

## Personal RIN

Personal RIN identifies one natural person across Leja contexts. Authentication accounts, roles, memberships, and participant profiles reference it but do not replace it.

Duplicate resolution, correction, restriction, and retention preserve provenance and follow the applicable product and legal rules.

In the current application the RIN is stored on `ResidentIdentity`, which is linked to `User`; Workspace activation and the additive `Resident` activation row refer to that same identity. Those are existing model names, not an instruction to require the deferred audience. This documentation change does not rename tables or migrate identities.

A later individual role must reuse the verified identity without a second person record. It receives no automatic firm permissions, mandates, assignments, credentials, or private memory. Current professional work must not require Resident activation. Contacts and external participants may exist before an authenticated identity claim; linking them later requires verified identity, purpose, authority, provenance, duplicate handling, and reviewed correction/rollback behavior. A name or phone match alone is not enough.

## Organisation BRN

Organisation BRN identifies a participating organisation. It records organisation details, registration references, operating regions, assurance, policy, and lifecycle state.

An organisation participates through memberships, mandates, assignments, approvals, and attributed actions. It does not own a person's Personal RIN.

## Membership

Membership links a Personal RIN to an Organisation BRN for an effective period and role context. Ending membership removes current access while preserving valid attribution and handover evidence.

A professional has one active staff firm at a time according to the product operating-mode rule.

## Property PIN

Property PIN identifies the root physical Property or site. It remains stable across changes in ownership, management, representation, occupancy, Offer, Listing, and presentation.

Ownership, management, representation, occupancy, and publication are separate scoped records rather than permanent fields on Property.

## Unit PIN

Unit PIN identifies independently operable inventory within a Property. Examples include an apartment, whole-house Unit, independently bookable hotel room or suite, shop, office, warehouse bay, student room, event hall, or separately transacted parking space.

Ordinary internal rooms and shared areas retain Room, Area, or Facility identity unless independently operated.

## Ownership Interest

Ownership Interest links a Personal RIN or BRN to a Property or Unit scope. It records claim type, share, evidence, assurance, effective period, status, and corrections.

## Management Mandate

Management Mandate grants defined operating authority over a Property, Building, Unit set, or service scope. It records principal, operator, granted services, approval limits, effective period, evidence, and lifecycle state.

## Representation Mandate

Representation Mandate grants defined authority to create or negotiate Offers, publish Listings, conduct viewings, receive applications, or facilitate another approved transaction for a named scope.

## Staff Assignment

Staff Assignment links an active Membership to work inside the organisation's valid mandate. It cannot expand the organisation's authority.

## Property Attestation

Property Attestation records a qualified statement that a Property or Unit exists or matches a claimed description. It records source, actor, scope, evidence, assurance, challenge, and correction state.

## Invariants

- Authentication account is not Personal RIN.
- Organisation BRN does not own staff identities.
- Property PIN is not Listing or Portfolio.
- Unit PIN is not a presentation card or ordinary room label.
- Ownership, management, representation, membership, and assignment remain different relationships.
- A multi-unit Property has no single child-occupancy state.
- Current access and historical attribution are separate concerns.
