# Leja Product Surface Model

## Status: LOCKED shared-record boundary; ACTIVE Workspace-first scope

## Why surfaces exist

Surfaces organise the experience around what a person is trying to do. They do not create separate versions of the same person, Property, Unit, Offer, Listing, Agreement, Booking, Payment, communication, or history.

Leja is one product. Its current professional experience combines:

- **Workspace**, where independent professionals, firms, owners, hospitality operators, and service professionals organise authorised work;
- **Presence**, the approved market-facing projection of that work, used for visibility, credible claims, enquiries, and professional follow-up.

Presence is part of Leja's professional workflow. It does not require a second product signup, a separate identity, or Resident participation. Private work can create useful operational value before anyone confirms it or sees it in Presence; publication and evidence labels still have their own approval and confirmation rules.

**Resident is deferred.** It is not a current product choice, release dependency, onboarding destination, or requirement for counterparties. The retained reference design does not instruct teams to build it now. See [Product Priorities](07_product_priorities_and_release.md) and the [Decision Register](05_product_decision_register.md).

Admin remains an internal support, review, compliance, recovery, and platform-operations context. Public pages, Marketplace, Presence, and approved partner access are projections or access channels, not competing sources of truth.

## Shared-record rule

Leja records each relationship or transaction once in its owning domain. Workspace, Presence, and authorised external-participant access show only the information appropriate to their job, rights, purpose, and visibility.

Examples:

- a professional records an enquiry or Application from an external channel and keeps its applicant, source, responsible person, next action, and outcome together;
- Workspace prepares an Agreement and records authorised review or signature evidence through the approved channel; an unsigned draft remains a draft;
- staff records a reported maintenance issue and coordinates a service job, even when the requester has no Leja account;
- a professional logs a payment report and reconciles its evidence without requiring the payer to activate Resident or Leja to hold the funds;
- an approved Presence publication references its source opportunity, capability, or qualified outcome; the resulting enquiry returns to the same professional pipeline;
- a participant may confirm or challenge the precise record through an approved scoped process without gaining access to unrelated records.

The presentation may differ. The meaning and source record must not.

A non-member contact is not automatically a Personal RIN, an authenticated user, or a Resident profile. Declining to enrol or confirm does not erase the professional's operational record, convert it into witnessed truth, or make the other person untrustworthy. Essential correction, dispute, privacy, and support routes must remain available without compulsory Resident enrolment.

## Workspace

Workspace is where authorised property-side participants operate.

### Solo professional

A solo professional manages their own mandates, leads, Offers, Listings, Applications, Agreements, Bookings, collections, maintenance, communication, workflows, performance, Presence, and proof of work.

### Staff professional

A staff professional performs the same core work inside one firm's authority and their own assignment. Firm oversight adds policy, approval, supervision, reporting, and continuity. It must not hide the staff member's own assigned pipeline, funds, outcomes, or proof of work.

### Firm owner or supervisor

A firm owner or authorised supervisor manages the organisation's identity, staff, policies, approvals, assignments, authorised portfolio, and aggregate performance. Leaders may also carry out ordinary professional work inside valid authority.

### Principal or owner

A principal or owner may self-manage, delegate selected services, approve actions, monitor outcomes, and retain visibility within their relationship and consent boundaries.

### Hospitality operator

A hotel, guesthouse, or serviced-apartment operator uses the same Property and Unit truth as the rest of Leja, with Booking, stay, cleaning, maintenance, guest, payment, and hospitality-team experiences added.

## Service professional

A provider organises enquiries, quotes, scope, schedule, work evidence, payment records, follow-up, and repeat jobs through Workspace. Presence communicates their approved capabilities and qualified work. Requesters may remain external participants. Operational service delivery and market visibility use the [same service lifecycle](../03_Workspace/07_service_delivery.md).

## Resident: deferred reference audience

The future individual audience may allow residents, applicants, guests, buyers, and other legitimate participants to understand and act on their own records. That possibility preserves the shared-record boundary; it does not create a current dependency or a separate data domain.

One person keeps one Personal RIN across professional and individual contexts. If Resident is reconsidered, its access must be granted for the specific individual relationship and purpose. Firm authority, confidential work, internal notes, credentials, and firm memory do not transfer automatically into that context.

The [Resident reference](../04_Resident/01_resident_overview.md) is retained for continuity. Current service delivery belongs to Workspace and Presence, not to a deferred Resident track. Preserving identity and provenance does not require building Resident routes, screens, sessions, or activation into the current professional release.

This is release policy, not a statement that the application contains no Resident code. The [pinned implementation audit](../../technical/00_Foundation/03_implementation_status.md) records existing activation and frontend paths and the application work required to isolate them.

## Workspace page classes

Every Workspace page must be classified before it becomes navigation.

### Source page

Owns a product record and its lifecycle. Examples include Clients & Mandates, Agreements, Maintenance, Collections, and Team & Access.

### Workflow page

Coordinates several source records to complete an outcome. Examples include Action Center, Workflows, Pipeline, Listing Studio, Reconciliation, and Bookings & Stays.

### Projection page

Presents authorised records for a purpose without becoming their owner. Examples include Overview, Portfolio summaries, Presence, reports, Marketplace, and Activity & Proof.

### Contextual section

Shows related records inside a precise scope. A Property page may show Agreements, money, maintenance, people, and Listings without owning those records.

The governing rule is:

> Do not duplicate record ownership, but allow useful contextual entrances into the same authorised record.

## Navigation rule

Workspace navigation is recognisable across participants but assembled from current operating mode, firm membership, role, assignment, approval authority, enabled capability, and plan entitlement.

A specialised staff member must not see unrelated financial, applicant, Property-edit, or publication capabilities merely because they are staff. Equally, staff must not lose the professional tools required for their assigned work.

## Shared capability families

The following capability families support professional work and scoped external participation. Their shared records can serve a future individual projection without duplicating domain ownership:

- identity and verification;
- property and authority records;
- payments and obligations;
- trust and evidence;
- communication and reviews;
- hospitality operations;
- intelligence and assistance;
- workflows and human approvals;
- partner and independent developer access.

## External partners and independent developers

An independent developer, institution, or business may consume approved Leja capabilities as an external product user. They are not part of Leja's engineering team and do not receive internal system access.

Their experience may include testing access, production access, verification, reports, consented checks, or integrations. The product promise remains scoped access, clear purpose, explainable outputs, and respect for consent.

## Assignment rules

1. Every capability serves a named participant and valuable outcome.
2. Workspace, Presence, and any later approved audience projection may present the same underlying truth differently without changing its meaning.
3. A role does not become a new product merely because it has dedicated tools.
4. A sidebar page does not automatically become a new source record.
5. A shared capability does not become a separate physical inventory or identity system.
6. Product names such as Marketplace, Portfolio, Stay, Presence, and Room Showcase describe experiences or views, not new sources of truth.
7. Visibility follows relationship, authority, purpose, and consent.
8. Human approval remains visible wherever an action may materially affect another participant or source record.
9. No current professional capability may require a Resident account, session, activation, or reciprocal enrolment.
10. An event feed supports continuity and integration; it does not replace the domain owners of identity, authority, property, finance, service work, or evidence.
