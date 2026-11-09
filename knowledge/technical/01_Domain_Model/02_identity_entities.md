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

In the audited application the RIN is stored on `ResidentIdentity`, which is linked to `User`; Workspace activation and the additive `Resident` activation row refer to that same identity. Those are existing model names, not active consumer product requirements. Resident is retired with no assumed relaunch. This documentation change does not rename tables, disable code or migrate identities.

One person retains the same identity across legitimate current roles without a second person record. Identity continuity grants no automatic firm permissions, mandates, assignments, credentials or private memory. Professional work must not require Resident activation.

## External participant references

A person or organisation acting as client, provider, principal, occupant or other counterparty can be represented by a scoped contact or participation reference before a verified identity association. Retain who supplied the information, the asserted role, purpose, relationship and available evidence. Neither contact entry nor an external response manufactures a Personal RIN, BRN, account, consent or property authority.

Any supported external decision verifies the responder and their authority proportionately to the exact action and source version. An authenticated professional, authorised internal actor, scoped service principal and external responder have different entry contracts; do not impose a professional session on every participant. A name, phone match or possession of a link alone is not enough.

If a contact is later associated with a verified identity, preserve the prior reference, evidence source and correction history. Linking requires purpose, authority, duplicate handling and reviewed correction/rollback behaviour. Information, privacy, correction, challenge and support rights remain available without a consumer signup or paid plan. [Service Delivery](../../product/03_Workspace/07_service_delivery.md) owns the concrete external-client and external-provider cases.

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

Ownership Interest records a dated relationship between a person or organisation and a Property or Unit scope. It references a verified Personal RIN or BRN where established; otherwise it retains an attributed, scoped external-party reference with its actual assurance. It records claim type, share, source, evidence, effective period, status and corrections. Recording the relationship or adding an identifier does not prove title or grant operating authority. Any verified identity association follows the provenance, duplicate-resolution and reviewable correction/rollback rules above.

## Management Mandate

Management Mandate grants defined operating authority over a Property, Building, Unit set, or service scope. It records principal, operator, granted services, approval limits, effective period, evidence, and lifecycle state.

Principals in management or representation mandates may use the same scoped external person/organisation references. The source instruction, granting authority and any required approval or signature must still be established for the action. Entering a principal's contact or linking their identity does not make an unverified instruction a valid mandate.

## Representation Mandate

Representation Mandate grants defined authority to create or negotiate Offers, publish Listings, conduct viewings, receive applications, or facilitate another approved transaction for a named scope.

## Staff Assignment

Staff Assignment links a current firm Membership to defined work within the organisation's valid authority and the assignment's exact scope. Delegated work remains inside the active mandate. Staff access to protected work requires both current membership and current assignment; neither expands the organisation's authority. See the [contextual authority filter](../../product/02_Trust_and_Safety/02_contextual_trust_views.md#mandate-and-assignment-filter) for the applicable operating context.

## Property Attestation

Property Attestation records a qualified statement that a Property or Unit exists or matches a claimed description. It records source, actor, scope, evidence, assurance, challenge, and correction state.

## Invariants

- Authentication account is not Personal RIN.
- An external participant reference is not automatically a verified identity, account or consent grant.
- Organisation BRN does not own staff identities.
- Property PIN is not Listing or Portfolio.
- Unit PIN is not a presentation card or ordinary room label.
- Ownership, management, representation, membership, and assignment remain different relationships.
- A multi-unit Property has no single child-occupancy state.
- Current access and historical attribution are separate concerns.
